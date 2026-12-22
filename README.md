<p align="center">
  <img src="./TheBanner.svg" alt="Sergio Pujol — AI Engineer" width="100%"/>
</p>

Engineer transitioning into AI — building LLM pipelines, RAG systems, and algorithm-heavy tools with Python and C. Currently completing 42 Barcelona's Common Core.

Open to roles in AI Engineering and Python Development.

<p align="center">
  <a href="https://www.linkedin.com/in/sergiopserrano/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:sergiopujol.98@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" />
  </a>
</p>

---

## ⭐ Featured Project

<p align="center">
  <a href="https://github.com/SPujol98/lazyhunt">
    <img src="https://raw.githubusercontent.com/SPujol98/lazyhunt/main/assets/readme/hero.svg" alt="LazyHunt: the job hunt that does the scrolling" width="100%"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/SPujol98/lazyhunt/releases"><img src="https://img.shields.io/github/v/release/SPujol98/lazyhunt?style=flat&color=F4A940" alt="Latest release"/></a>
  <a href="https://github.com/SPujol98/lazyhunt/actions/workflows/ci.yml"><img src="https://github.com/SPujol98/lazyhunt/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
  <img src="https://img.shields.io/badge/license-Apache--2.0-4E8A55?style=flat" alt="Apache-2.0"/>
</p>

**[LazyHunt](https://github.com/SPujol98/lazyhunt)** — Self-Hosted AI Job-Search Assistant · *open source, designed and maintained end to end*

I built it to automate my own job search and released it as open source. A browser extension watches the job portals you choose from your own logged-in tab, a local bot scores every new offer against a profile of verified facts, and Telegram delivers the verdict, a tailored CV and a cover letter. It never invents experience.

- **LLM judge with deterministic gates** — every offer gets a 0-100 score and a verdict citing the candidate's own claims; location, language, eligibility and hard requirements are checked by code, not left to the model
- **Grounded generation** — CVs and cover letters (also as PDF) are assembled only from a curated claims database, and every letter passes a deterministic quality gate before it is shown
- **Built for any profile** — user-defined role families, per-family filters and thresholds, and an English or Spanish interface, all from plain configuration files
- **Provider-agnostic and local-first** — runs on your own Claude Code or Codex CLI, an Anthropic API key or any OpenAI-compatible endpoint; offers live in SQLite and the extension talks to the bot over a loopback-only, secret-protected bridge
- **Production hygiene** — 4,300+ tests, `mypy --strict`, CI with CodeQL and gitleaks, schema migrations verified against realistic data, and a curated public export that scans for personal data before anything is published

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![LLMs](https://img.shields.io/badge/LLMs-4B0082?style=flat)
![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?style=flat&logo=telegram&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome_Extension_MV3-4285F4?style=flat&logo=googlechrome&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)
![mypy-strict](https://img.shields.io/badge/mypy-strict-2B5B84?style=flat)

---

## 📂 Selected Projects

**[Agent Smith](https://github.com/SPujol98/agent-smith)** — Code-First Agentic Framework · *team project, 42 Barcelona*

An autonomous agent that reasons, writes Python, runs it inside a secure sandbox and iterates on the result until it solves the task, built for programming problems (MBPP) and real software-engineering issues (SWE-bench). Built without any agent orchestration library: instead of JSON tool calls, the model answers with Python code in a Thought → Code → Observation loop.

- **Secure sandbox (my part)** — every block of LLM-generated code is validated by AST before it runs, then executed behind filesystem, builtins, network and timeout guards, configured from a JSON policy
- **MCP tooling (my part)** — Model Context Protocol servers for MBPP and SWE-bench that expose the agent's tools, plus the client side that injects them into the sandbox as plain Python functions
- **Interactive REPL** — the same sandbox and tools available from the command line, to try agent code by hand
- **Results** — passes all three official evaluations (MBPP 5/5, SWE-bench 3/3, sandbox 14/14), with a benchmark report comparing 8 models across 3 providers plus 4 ablations
- Built with two teammates; the orchestrator and benchmark agents are shared work

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat)
![LLMs](https://img.shields.io/badge/LLM_Agents-4B0082?style=flat)
![Sandbox](https://img.shields.io/badge/AST_Sandbox-2B5B84?style=flat)

---

**[RAG against the machine](https://github.com/SPujol98/rag-against-the-machine)** — Repository-Scale Hybrid Retrieval

Answers natural-language questions about the vLLM codebase (1900+ files), fully local — no training, no external APIs. 83% recall@5 on docs, 69% on code.

- **BM25 from scratch** — Robertson-style scoring over a hand-built inverted index, no `bm25s` or `rank-bm25`
- **Identifier-aware tokenization** — camelCase/snake_case decomposition on top of stemming; moved code recall@5 from 48% to 65% on its own
- **Hybrid ranking** — BM25 and `all-MiniLM-L6-v2` cosine scores min-max normalized and blended at `alpha=0.85`, tuned empirically against the eval sets
- **Recall@k evaluation suite** — a 200-question benchmark that drove every retrieval decision, plus a CLI and a FastAPI layer over the same pipeline

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat&logo=huggingface&logoColor=black)
![BM25](https://img.shields.io/badge/BM25-000000?style=flat)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

---

**[Call Me Maybe](https://github.com/SPujol98/call-me-maybe)** — LLM Constrained Decoding

A constrained decoding pipeline that forces a 0.6B LLM to generate 100% valid JSON function calls by intercepting token selection at every step. No retries, no post-processing — invalid output is structurally impossible by construction.

- **FSM in lockstep with generation** — a finite-state machine tracks the JSON structure token by token and masks every illegal token to `-inf` before sampling; validity is enforced at the sampler, not repaired afterwards
- **Single-token fast path** — when exactly one token is legal, the forward pass is skipped entirely, cutting model calls by ~60-75% on structural tokens
- **BPE-aware string handling** — precomputed token sets handle multi-character tokens (a single token encoding `."` breaks naive character matching), eliminating quote-hallucination failures

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat&logo=huggingface&logoColor=black)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

---

**[Pac-Man 42](https://github.com/SPujol98/pac-man)** — Arcade Game Engine & Ghost AI · *team project, 42 Barcelona*

The 1980 arcade classic rebuilt in Python/Pygame: procedurally generated mazes, four ghosts with distinct hunting personalities, persistent highscores, and a neon/CRT restyle. The whole simulation runs as plain Python with zero rendering dependencies, kept honest by a strict MVC split.

- **Hybrid grid/pixel movement** — entities decide on a discrete grid but render interpolated in continuous space, with buffered input and clamped delta time for frame-rate-independent, tunnel-proof physics
- **Ghost AI as an OCP hierarchy** — an abstract `Ghost` FSM (chase/scatter/frightened/eaten) on a shared wave timer, with Blinky, Pinky, Inky, and Clyde each defining their personality in one overridden method
- **Zero-crash engineering** — a self-healing Pydantic config (invalid keys are clamped, never fatal) and anti-tampering highscore persistence that survives hand-edited or corrupted files without a single traceback
- **Parallel two-person architecture** — model and view built simultaneously against a fixed entity contract, so the simulation and the UI/menus/data layers never touched each other's code

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-00B140?style=flat&logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)
![mypy-strict](https://img.shields.io/badge/mypy-strict-2B5B84?style=flat)

---

**[The Answer Protocol](https://github.com/SPujol98/The-Answer-Protocol)** — Multiplayer Text-Adventure Server · *team project, 42 Barcelona*

A small multiplayer text adventure (MUD style) in C++20: an authoritative TCP server speaking a line-based protocol (RFC 42TAP), a terminal client and a graphical client. Players explore rooms, pick up items, fight, complete quests and chat in real time.

- **Graphical client (my part)** — Dear ImGui / GLFW client that polls the socket without blocking on every frame, matches each `OK`/`ERR` reply to its command through a FIFO (protocol replies carry no IDs), and turns server events into coalesced `LOOK`/`INVENTORY`/`STATUS` refreshes
- **Build and integration testing (my part)** — CMake/Makefile build with clang-format linting, plus multiplayer integration testing
- **Server design** — one reader and one writer thread per client, bounded outbound queues so a slow client never stalls broadcasts, a single mutex for atomic game actions, and graceful shutdown on SIGINT/SIGTERM

![C++](https://img.shields.io/badge/C++20-00599C?style=flat&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white)
![ImGui](https://img.shields.io/badge/Dear_ImGui-2B5B84?style=flat)
![TCP](https://img.shields.io/badge/TCP_Sockets-000000?style=flat)

---

**[Fly-in](https://github.com/SPujol98/fly-in)** — Multi-Drone Routing Simulator

Routes a fleet of drones through a constrained graph using a modified Dijkstra that handles zone capacities, restricted airspace, and priority lanes simultaneously. Visualized live with Pygame.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-00B140?style=flat&logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)

---

**[Codexion](https://github.com/SPujol98/codexion)** — Concurrency Simulation

A programmer's take on the Dining Philosophers problem in C. Deadlock-free by design through global lock ordering, starvation-free through a per-resource min-heap with FIFO and EDF scheduling policies.

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![POSIX](https://img.shields.io/badge/POSIX_Threads-FCC624?style=flat&logo=linux&logoColor=black)
![Valgrind](https://img.shields.io/badge/Valgrind_Helgrind-303284?style=flat)

---

**[A-Maze-ing](https://github.com/SPujol98/a-maze-ing)** — Maze Generator & Solver · *team project, 42 Barcelona*

Generates configurable mazes via recursive backtracking, solves them with BFS, and renders everything in an interactive terminal UI with live color themes. Core logic packaged as a reusable Python library — stdlib only, zero runtime dependencies.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Zero-deps](https://img.shields.io/badge/stdlib_only-3776AB?style=flat)

---

**[Inception](https://github.com/SPujol98/inception)** — Docker Web Infrastructure

NGINX, WordPress and MariaDB built from scratch with Docker Compose inside an Alpine VM: custom Dockerfiles, a TLS-only entrypoint, credentials kept out of the repo in a git-ignored `.env`, and an idempotent WP-CLI bootstrap. Only port 443 leaves the network.

![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat&logo=nginx&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat&logo=wordpress&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)

---

## ⚙️ Tech Stack

<div align="center">

<h3>Languages</h3>

<img src="https://iconic-api.onrender.com/dark/python" width="58" alt="Python" title="Python" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/c" width="58" alt="C" title="C" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/postgresql" width="58" alt="SQL" title="SQL" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/bash" width="58" alt="Bash" title="Bash" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/js" width="58" alt="JavaScript" title="JavaScript" />

<h3>AI / ML</h3>

<img src="https://img.shields.io/badge/LLMs-FFD21E?style=flat&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/RAG-4B0082?style=flat" />
<img src="https://img.shields.io/badge/BM25-000000?style=flat" />
<br/>
<img src="https://img.shields.io/badge/Constrained_Decoding-4B0082?style=flat" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white" />
<img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" />
<br/>
<img src="https://img.shields.io/badge/AI_Agents-4B0082?style=flat" />
<img src="https://img.shields.io/badge/MCP-000000?style=flat" />
<img src="https://img.shields.io/badge/LLM--as--a--Judge-4B0082?style=flat" />

<h3>Tools</h3>

<img src="https://iconic-api.onrender.com/dark/git" width="58" alt="Git" title="Git" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/linux" width="58" alt="Linux" title="Linux" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/docker" width="58" alt="Docker" title="Docker" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/pytest" width="58" alt="Pytest" title="Pytest" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/vim" width="58" alt="Vim" title="Vim" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/github-actions" width="58" alt="GitHub Actions" title="GitHub Actions" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/chrome" width="58" alt="Chrome Extensions" title="Chrome Extensions (MV3)" />
&nbsp;&nbsp;
<img src="https://iconic-api.onrender.com/dark/vscode" width="58" alt="VS Code" title="VS Code" />
<br/><br/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" />
<img src="https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat&logo=telegram&logoColor=white" />
<img src="https://img.shields.io/badge/uv-DE5FE9?style=flat&logo=uv&logoColor=white" />

</div>
