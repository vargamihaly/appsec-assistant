# AppSec Assistant

A security assistant built with .NET 10: a chatbot that answers application-security questions from OWASP material and checks whether a .NET project's NuGet packages have known vulnerabilities.

The goal is to build it to production quality, and then attack and defend it. Every module has two parts: build it, then break it.

> **Next step:** Week 1 – an `IChatClient` that runs on both Ollama and GitHub Models (only the DI registration changes).

## Structure

| Path | What it is |
| --- | --- |
| `src/AppSecAssistant.Api` | ASP.NET Core minimal API (chat, tools, RAG) |
| `src/AppSecAssistant.Web` | React + TypeScript chat UI (Vite) |
| `tests/AppSecAssistant.Tests` | xUnit tests, later also the evals |
| `samples/VulnerableSample` | **Intentionally vulnerable** project with old NuGet packages. Not part of the solution, never deployed. |
| `samples/ground-truth` | Its `dotnet package list --vulnerable` output (text and JSON), used as expected results for `check_package` and the evals |

Security alerts on `samples/VulnerableSample` are expected: those package versions are the test data.

## Running locally

Requirements: .NET 10 SDK, Node.js 22+, and [Ollama](https://ollama.com) with `qwen3:4b` and `nomic-embed-text`.

```bash
# API at http://localhost:5289
dotnet run --project src/AppSecAssistant.Api --launch-profile http

# Web UI at http://localhost:5173 (proxies /api to the API)
cd src/AppSecAssistant.Web
npm install
npm run dev

# Tests
dotnet test
```

## Roadmap

| Week | Topic |
| --- | --- |
| 0 | Setup |
| 1 | LLM basics (`IChatClient`, local and cloud models) |
| 2–3 | Chatbot with tool calling (`check_package` via OSV.dev) + direct prompt injection |
| 4–5 | RAG with per-team access filtering + indirect prompt injection |
| 6–7 | Evals in CI and tracing |
| 8 | MCP server |
| 9 | AI code review in GitHub Actions, hardened |
| 10–11 | AI red teaming (OWASP LLM and Agentic Top 10) |
| 12–13 | Threat model, red team report, write-up |

## Sources and licences

The knowledge base uses the [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries) and other OWASP material, licensed under Creative Commons (CC BY-SA 4.0). The "Team Alpha" and "Team Beta" internal documents are fictional.
