# Web search in smolagents

Give a smolagents agent web search with links and excerpts it can cite. The tool uses the hosted Parallel MCP server with no Parallel account or API key.

## Run a search

From the root of the Cookbook, run the following with [uv](https://docs.astral.sh/uv/) and Python 3.11 or newer.

```sh
cd python-recipes/parallel-smolagents-search
uv run --locked tool.py \
  "Find the release announcement and official documentation for Python 3.13." \
  "Python 3.13 release announcement" \
  "Python 3.13 interactive interpreter"
```

The result includes clickable source URLs and excerpts. You can run this check without a model. Anonymous search is [rate-limited](https://docs.parallel.ai/integrations/mcp/quickstart#authentication).

## Add it to an agent

Pass the tool to a smolagents `ToolCallingAgent` with your own model. To use the example below, set `HF_MODEL_ID` to a model that supports tool calls through Hugging Face Inference Providers, set `HF_TOKEN` for inference, and run the code with `uv run --locked python` from this directory.

```python
import os

from smolagents import InferenceClientModel, ToolCallingAgent

from tool import ParallelSearchTool

model = InferenceClientModel(model_id=os.environ["HF_MODEL_ID"])
agent = ToolCallingAgent(tools=[ParallelSearchTool()], model=model)
answer = agent.run(
    "What changed in the Python 3.13 interactive interpreter? "
    "Search the web and cite the official release notes and documentation."
)
print(answer)
```

`ParallelSearchTool` opens a Streamable HTTP session for each call and exposes only Parallel's `web_search`. The objective tells search what to find. The query lines supply short keywords for retrieval. The tool keeps the source URLs and excerpts together in its Markdown output.

## Read a page after search

If an excerpt leaves a question open, use `web_fetch` to read the source. The built-in `MCPClient` can load both tools without a Parallel key. From this directory, run the example with `uv run --locked --with 'smolagents[mcp]==1.26.2' python`. It uses the recipe’s MCP 1.x dependency.

```python
from smolagents import MCPClient

server = {
    "url": "https://mcp.parallel.ai/mcp?tools=web_search,web_fetch",
    "transport": "streamable-http",
}
with MCPClient(server, structured_output=True) as tools:
    by_name = {tool.name: tool for tool in tools}
    queries = ["PEP 723 inline script metadata", "Python script dependency metadata"]
    hits = by_name["web_search"](
        objective="Find the Python proposal for inline script metadata.",
        search_queries=queries,
    )
    if hits["results"]:
        page = by_name["web_fetch"](
            urls=[hits["results"][0]["url"]],
            search_queries=queries,
            session_id=hits["session_id"],
            objective="Which delimiters mark the start and end of the metadata?",
        )
        print(page["results"] or page["errors"])
```

To let an agent choose when to fetch, pass `tools` to `ToolCallingAgent` and run it inside the `with` block so the connection stays open.

## Verify locally

```sh
uv run --locked python -m unittest discover -s tests -v
```

The tests run offline and cover the agent-to-tool call, MCP responses, and loading the tool through smolagents' Hub loader.

## Publish as a Hub tool

For a reviewed release, use a Gradio Space under the maintaining Hugging Face organization. The smolagents loader reads `tool.py` directly, so stage the same source alongside the Space app.

```sh
SPACE_DIR="$(mktemp -d)"
cp tool.py LICENSE "$SPACE_DIR/"
uv run --locked python - "$SPACE_DIR" <<'PY'
import sys
import tomllib
from pathlib import Path

space = Path(sys.argv[1])
dependencies = tomllib.loads(Path("pyproject.toml").read_text())["project"]["dependencies"]
# FastAPI 0.165 uses the logging API from OpenTelemetry 1.45.
dependencies.append("opentelemetry-api<1.46")
(space / "requirements.txt").write_text("\n".join(dependencies) + "\n")
PY
cat > "$SPACE_DIR/app.py" <<'PY'
import gradio as gr

from tool import ParallelSearchTool

tool = ParallelSearchTool()


def search(objective, queries):
    return tool(objective=objective, queries=queries)


gr.Interface(
    fn=search,
    inputs=[
        gr.Textbox(label="Search objective"),
        gr.Textbox(label="Keyword queries", lines=3, info="Enter one query per line."),
    ],
    outputs=gr.Markdown(label="Sources"),
    title="Parallel web search",
    description=tool.description,
    api_name=tool.name,
).launch()
PY
cat > "$SPACE_DIR/README.md" <<'MD'
---
title: Parallel Web Search
sdk: gradio
sdk_version: "6.20.0"
python_version: "3.12"
app_file: app.py
license: mit
---

Search the web with Parallel and get links and excerpts. See the [smolagents recipe](https://github.com/parallel-web/parallel-cookbook/tree/main/python-recipes/parallel-smolagents-search) for setup and agent examples.
MD
```

Add the staged files to the Space and verify a search with two keyword lines in the running app. For use in another project, install the recipe dependencies from `pyproject.toml`, review the Space's `tool.py`, then load the reviewed commit using `load_tool(space_id, revision=commit_sha, trust_remote_code=True)`. This executes the Space's tool code locally.

## License

[MIT](LICENSE)
