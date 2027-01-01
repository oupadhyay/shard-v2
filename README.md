# Shard AI Assistant

> **Status: concluded.** Active development ended in October 2026. Shard was an
> exploration of how an ambient desktop assistant could work, and it is not a
> finished product. It gets no more features, dependency updates or security
> fixes, and some dependencies have known vulnerabilities. Read it as a
> reference, and review the dependencies before you run it.
>
> Good places to start: [`docs/TRUST_CONTRACT.md`](./docs/TRUST_CONTRACT.md) for
> how self-changes are approved, [`docs/SPLIT_OWNERSHIP.md`](./docs/SPLIT_OWNERSHIP.md)
> for the repository split, and [`docs/TODO.md`](./docs/TODO.md) for what was left open.

Shard is a high-performance, privacy-focused AI assistant built with **Tauri 2**, **Rust**, and **TypeScript**. It runs as a native desktop app with a transparent, glassy overlay UI — summoned instantly via a global shortcut — and leverages multiple LLM providers with autonomous tool calling, persistent memory, and on-demand persona loading.

## ✨ Key Features

- **Multi-Provider Chat** — Gemma 4 31B, Gemini 3 Flash, 3.1 Flash Lite, GPT-OSS 120B (OpenRouter / Groq). Automatic fallback across providers.
- **Autonomous Tools** — Weather, Wikipedia, Stocks, ArXiv (HTML parsing), Web Search (Brave), URL reader. Results are cached with per-tool TTLs.
- **Multimodal Intelligence** — Screenshot-to-chat via `Ctrl+Space`. Gemini models use the native Files API; non-vision models route through a Vision LLM pipeline (Gemma 4 26B MoE, Nemotron Nano 12B VL).
- **Deep Research Mode** — Multi-step synthesis from ArXiv, Wikipedia, and web sources for complex queries.
- **Personas Engine** — Load / unload specialized personas and instruction sets on-demand via `load_persona` / `unload_persona` tools. Personas are `.md` files with optional YAML frontmatter for `required_tools`.
- **Persistent Sessions** — SQLite-backed session management with LLM-generated titles, summaries, and full message history. Switch between conversations via the Sessions modal.
- **5-Tier Memory** — Core facts → Topic summaries → Atomic insights → Session transcripts → Interaction JSONL, all backed by SQLite with sqlite-vec embeddings and FTS5 keyword search.
- **Background Jobs** — Automated 6-hour cycles for memory summarization, cleanup, insight extraction, and up-leveling — powered by free-tier background LLMs.
- **Auto-Retry** — Automatic retry on empty responses and KaTeX rendering errors, with context-aware hints injected for the model.
- **Privacy First** — API keys stored in the OS keychain (macOS Keychain / Windows Credential Manager / Linux Secret Service). No middleman servers.

## 🏗️ Architecture Overview

| Layer        | Stack                                            | Key Files                                                                |
|--------------|--------------------------------------------------|--------------------------------------------------------------------------|
| **Frontend** | TypeScript + Vite + Vanilla CSS                  | `src/main.ts`, `src/state.ts`, `src/ui/`, `src/styles.css`               |
| **Backend**  | Rust + Tauri 2 + SQLite + sqlite-vec             | `src-tauri/src/` (20+ modules)                                           |
| **IPC**      | Tauri commands + event emitter                   | `#[tauri::command]` ↔ `invoke<T>()`                                      |
| **Data**     | `~/Library/Application Support/dev.ojasw.shard/` | `memories.sqlite`, `tool_cache.json`, `personas/`, `last_run.json`         |

The backend consumes three standalone crates at pinned GitHub revisions:

- [`shard-tool-api`](https://github.com/oupadhyay/shard-tool-api): neutral tool contracts.
- [`shard-external-tools`](https://github.com/oupadhyay/shard-external-tools): portable external tools and YouTube acquisition/rendering.
- [`shard-provider`](https://github.com/oupadhyay/shard-provider): Gemini transports and OpenAI-compatible vision transport.

The Git cutover is complete; no in-tree crate copies remain. Shard retains
UI, persistence, hooks/cache, model selection, retry/fallback and workflow
policy. Both transport/tool crates depend on the same tool-api revision, never
on each other.

See [`docs/SPLIT_OWNERSHIP.md`](./docs/SPLIT_OWNERSHIP.md) for the ownership map,
initial revisions and retained compatibility modules, and [`AGENTS.md`](./AGENTS.md)
for build guidance and the native GUI regression matrix. Host workspace tests
do not run the standalone Git dependencies' unit tests.

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18 and **npm**
- **Rust** (stable) with `cargo`
- **Tauri 2 CLI**: `cargo install tauri-cli --version "^2"`

### Development

```bash
npm install
npm run tauri dev        # Launch with hot-reload (Vite on :1420)
```

### Testing

```bash
# Frontend (vitest + jsdom)
npm test

# Backend (Rust unit tests)
cd src-tauri && cargo test

# Benchmarks (Criterion)
cd src-tauri && cargo bench
```

### Production Build

```bash
npm run build:macos      # macOS .dmg
```

## 📝 Configuration

Shard is configured entirely through the in-app Settings modal:

| Setting              | Description                                                       |
|----------------------|-------------------------------------------------------------------|
| **API Keys**         | Gemini, OpenRouter, Brave, Groq (stored in OS keychain)           |
| **Chat Model**       | Select from available chat models per provider                    |
| **Background Model** | LLM used for automated memory jobs (Gemini / Groq / OpenRouter)   |
| **Vision Model**     | LLM used for image understanding on non-vision chat models        |
| **System Prompt**    | Custom personality / instruction override                         |
| **Enable Tools**     | Toggle autonomous tool calling                                    |
| **Research Mode**    | Multi-step deep research with web synthesis                       |

## 📚 Documentation

| Document                                           | Purpose                                                              |
|----------------------------------------------------|----------------------------------------------------------------------|
| [`AGENTS.md`](./AGENTS.md)                         | Ownership rules, build commands and native GUI regression matrix |
| [`docs/SPLIT_OWNERSHIP.md`](./docs/SPLIT_OWNERSHIP.md) | Completed repository split, revision updates and compatibility boundaries |
| [`docs/TODO.md`](./docs/TODO.md)                   | Roadmap and planned features                                         |

## 📄 License

Copyright (C) 2025-2026 Ojasw Upadhyay. Shard is licensed under the
[GNU General Public License v3.0](./LICENSE). The three split-out crates
use the same license, including the revisions pinned here.

Bundled third-party files keep their own licenses, including the Inter font
([SIL Open Font License](./src/fonts/Inter/LICENSE.txt)).

---

Built by Ojasw with ❤️ using [Tauri](https://tauri.app/).
