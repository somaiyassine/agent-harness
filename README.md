# Agent Harness from Scratch

Build a working AI agent in plain Python, one step at a time. It runs on **local models** through [Ollama](https://ollama.com), and it uses **tools**, **MCP servers** and **long-term memory**.

No agent framework. Every part of the agent loop is code you can read in a single file.

```
you: what time is it in Tokyo, and save a note about it in my workspace
  [tool] get_current_time({'timezone': 'Asia/Tokyo'})
  [tool] write_file({'filename': 'tokyo.md', 'content': '...'})

assistant: It's 14:32 in Tokyo. I saved it to tokyo.md.
```

## Why

Tools like Claude Code and Cursor look complicated, but the core of an agent is short: **a loop that calls the model, runs the tools the model asks for, and feeds the results back**. This repo builds that loop from nothing, adding one idea per file so you can see exactly what each one changes.

## The steps

| File | What it adds | Main idea |
|------|--------------|-----------|
| [`v0.py`](v0.py) | A plain chatbot | One OpenAI-compatible client pointed at a local model |
| [`v1.py`](v1.py) | Tools (`list_files`, `read_file`) | Tools are Python functions plus a JSON schema the model can read |
| [`v2.py`](v2.py) | **The agent loop** | `while True`: call the model → run its tool calls → repeat until it answers |
| [`v3.py`](v3.py) | MCP servers | Launch external tool servers and add their tools to the same list |
| [`v4.py`](v4.py) | Memory | A markdown file loaded into the system prompt, plus a `save_memory` tool |
| [`harness.py`](harness.py) | **Everything together** | MCP + memory + a model registry you can switch between, plus slash commands |

Read the files in order. Each one is under 150 lines and only changes what the step before it needs.

## The full harness

`harness.py` has three parts:

1. **MCP**: it starts every server listed in [`mcp_servers.json`](mcp_servers.json) (the same format Claude Code uses) and merges their tools with the local ones.
2. **Memory**: facts about you are saved to `memory.md` and loaded into the system prompt at the start of every session.
3. **Model registry**: every model is just an OpenAI-compatible endpoint, so local Ollama models, LM Studio, vLLM or a cloud API all work through the same code. You can switch models during a conversation without losing it.

### Commands

| Command | What it does |
|---------|--------------|
| `/models` | List the configured models (the active one is marked with `*`) |
| `/model <name>` | Switch to another model and keep the conversation |
| `/tools` | List every tool, local or from MCP |
| `/memory` | Show what the agent remembers about you |
| `/quit` | Exit |

## Getting started

### Requirements

- Python 3.13+
- [uv](https://docs.astral.sh/uv/)
- [Ollama](https://ollama.com), running locally

### Setup

```bash
git clone https://github.com/<your-username>/agent-harness-from-scratch.git
cd agent-harness-from-scratch

# pull the models used by default
ollama pull qwen3:4b-instruct
ollama pull llama3.2

# install dependencies
uv sync

# the agent's sandbox folder (its file tools only work inside it)
mkdir workspace
```

### Run

```bash
uv run harness.py     # the full harness
uv run v2.py          # or any single step
```

The MCP servers (`mcp-server-time`, `mcp-server-fetch`) are started with `uvx`, so they download automatically the first time you run them.

## Configuration

**Add a model:** add an entry to `MODELS` in `harness.py`. Anything that speaks the OpenAI chat completions API works:

```python
"cloud": ModelConfig(
    base_url="https://api.openai.com/v1",
    api_key=os.environ["OPENAI_API_KEY"],
    model="gpt-4o-mini",
),
```

**Add an MCP server:** add it to `mcp_servers.json`:

```json
{
  "mcpServers": {
    "time":  { "command": "uvx", "args": ["mcp-server-time"] },
    "fetch": { "command": "uvx", "args": ["mcp-server-fetch"] }
  }
}
```

**Model choice:** small local models (4B and below) can call tools, but they make mistakes. If the agent misuses tools or stops early, try a larger model.

## Project layout

```
.
├── v0.py … v4.py       # the step-by-step build
├── harness.py          # the finished harness
├── mcp_servers.json    # MCP servers to launch
├── memory.md           # long-term memory (created by the agent, not committed)
├── workspace/          # the agent's file sandbox (not committed)
└── pyproject.toml
```

## Ideas for next steps

- Stream tokens as they are generated
- Ask for confirmation before `write_file` and other risky tools
- Summarize old messages when the context window fills up
- Run tool calls in parallel

## License

MIT
