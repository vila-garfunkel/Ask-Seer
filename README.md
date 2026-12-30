# AskSeer

**AskSeer** is a local-first AI assistant platform: chat with your own models, wire in tools through MCP, build visual workflows, and let remote workers execute tasks on your behalf — all running on infrastructure you control.

This repository is the **product page** for the AskSeer project family. The application code lives in the sibling repositories listed below.

## What AskSeer does

- **Chat with local or cloud models** — talk to Ollama models on your own machine, or connect any OpenAI-compatible provider. Conversations, history, and preferences stay under your control.
- **Tools via MCP** — extend the assistant with Model Context Protocol servers: built-in local tools (calculator, web fetch, image fetch), stdio servers bridged through the desktop shell, and remote Streamable HTTP servers.
- **Visual workflows** — compose multi-step AI workflows on a node-based canvas, run them, and inspect each step.
- **Watchers — remote worker chat** — send instructions that are executed on a remote machine (a sandboxed Docker worker). The orchestrator keeps the full transcript, so you can revisit the page later and see exactly what happened.
- **Agent audit & tool governance** — a judge-style audit gate reviews tool calls, and a loop detector stops runaway tool cycles before they burn tokens.
- **Cross-platform** — one codebase ships as a web app, a mobile app (Capacitor), and a desktop app (Electron) with sandboxed filesystem tools.

## Architecture at a glance

```mermaid
graph LR
    FE[FE-AskSeer<br/>the face] -->|HTTP: chat + history| DS[BE-Dark-Seer<br/>the brain + memory]
    DS -->|chat completions + tool schemas| LLM[LLM provider<br/>OpenAI-compat / Ollama]
    DS -->|read / write| DB[(SQLite chat store)]
    DS -->|HTTP + bearer| RS[BE-Run-Seer<br/>the hands — worker executor]
```

- **FE-AskSeer** is the face: the user client.
- **BE-Dark-Seer** is the brain + memory: the orchestrator and LLM agent loop.
- **BE-Run-Seer** is the hands: a sandboxed executor that runs tool calls on remote machines.

## Repositories

| Repo | Role | Stack | Status |
| --- | --- | --- | --- |
| [FE-AskSeer](https://github.com/vila-garfunkel) | The face — user client | Angular 22, standalone components, signals, Capacitor, Electron | Active |
| BE-Dark-Seer | The brain + memory — orchestrator | Python FastAPI + FastMCP | Active |
| BE-Run-Seer | The hands — worker executor | Python FastAPI | Planned |
| BE-SalesInventory-Seer | Sales & inventory microservice | Python FastAPI + FastMCP, SQLite | Planned |

## Principles

- **Local-first** — models, data, and chat history run on hardware you own.
- **Bring your own tools** — anything expressible as an MCP server plugs in.
- **Safety by design** — sandboxed workers, audited tool calls, and loop detection are built in, not bolted on.

## Status

AskSeer is in active alpha development. The frontend and orchestrator backend are running; the worker executor and sales/inventory service are in design.