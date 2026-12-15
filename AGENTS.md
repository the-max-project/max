# AGENTS.md

Workspace guide for the **MAX** multi-service AI assistant super-repository (`/home/robert/projects/max`).

This repository is a Git super-repo orchestrating four Git submodules under `services/` alongside root-level Docker Compose, proxy, MQTT config, and functional test files. PyCharm/IntelliJ (`.idea/modules.xml`, `.idea/vcs.xml`) treats the super-repo and each submodule as separate modules and VCS roots, with **different Python virtual environments** for the root project vs. `services/max-assistant`.

---

## 1. Repository & Sub-Repository Structure

All four sub-repositories under `services/` are **Git submodules** (tracked as mode `160000` gitlinks in the super-repo index, with `.git` gitfiles pointing to `../../.git/modules/services/<name>`). None are independent nested Git repositories.

| Path | Git Structure | Remote (`origin`) | Default / Active Branch Notes | Purpose |
| --- | --- | --- | --- | --- |
| `.` (super-repo root) | Root Git repo | `git@github.com:the-max-project/max.git` | `main` (feature branches may be checked out) | Top-level orchestration: Docker Compose (`docker-compose*.yaml`), `Makefile`, scripts, docs, root functional tests (`tests/function/`), NGINX/Vite frontend (`proxy/`), and Mosquitto config (`services/mosquitto/`). |
| `services/max-assistant` | Git submodule (`../../.git/modules/services/max-assistant`) | `git@github.com:the-max-project/max-assistant.git` | Feature branches / `main` | Core AI assistant ("brain"): FastAPI, Uvicorn, LangChain, LangGraph, Neo4j, Ollama/OpenAI LLM providers, MQTT (`aiomqtt`), Wyoming TTS client, and Google API integrations. Source in `src/max_assistant/`, tests in `tests/unit/` and `tests/function/`. |
| `services/max-stt` | Git submodule (`../../.git/modules/services/max-stt`) | `git@github.com:the-max-project/max-stt.git` | `master` | Real-time Speech-to-Text (STT) WebSocket service using `faster-whisper`, FastAPI, Uvicorn, and NumPy (CUDA GPU with CPU fallback; macOS native helper in `scripts/run_native_macos.sh`). Source in `src/`. |
| `services/max-tts` | Git submodule (`../../.git/modules/services/max-tts`) | `git@github.com:the-max-project/max-tts` | `main` | Text-to-Speech (TTS) service wrapping `rhasspy/wyoming-piper` (Wyoming protocol on TCP port 10200), plus `main.py` test client and `run-tests.sh`. |
| `services/ollama` | Git submodule (`../../.git/modules/services/ollama`) | `git@github.com:the-max-project/ollama.git` | `main` | Containerized Ollama LLM server (`Dockerfile`, `docker-compose.yaml`) packaging official Ollama binaries as non-root user `ollama` (UID 1000) on port 11434. No Python source code. |

### Non-Submodule Directories Tracked in the Super-Repo

- `proxy/` — NGINX reverse proxy and Vite/Node.js static SPA frontend (tracked directly in the super-repo, not a submodule).
- `services/mosquitto/` — Eclipse Mosquitto MQTT broker configuration for smart-home/CEP integration (located in the super-repo, not a submodule).
- `tests/` — Root-level end-to-end WebSocket/audio functional tests (`tests/function/`).

### `.gitmodules` Caveats

- `.gitmodules` currently contains a stale entry `[submodule "services/services/max-tts"]` (`path = services/services/max-tts`) that is **not** a tracked gitlink in the index; the real submodule is `services/max-tts`.
- `.gitmodules` and `.git/config` still reference legacy `git@github.com:rbegg/...` URLs, while each initialized submodule's `origin` remote points to `git@github.com:the-max-project/...`. Avoid running `git submodule sync` unless you intend to reconcile those URLs.

---

## 2. Python Interpreters & Virtual Environments

Per `.idea/misc.xml`, `.idea/modules.xml`, and module `*.iml` files, this workspace uses **two distinct host `.venv` directories** (both CPython 3.14.4 created with `virtualenv`):

| Module | Directory | PyCharm `.iml` | Configured Interpreter (`.venv`) | Dependency Manifest(s) | Notes |
| --- | --- | --- | --- | --- | --- |
| `max` (root) | `.` | `.idea/max.iml` | `./.venv/bin/python` (`/home/robert/projects/max/.venv/bin/python`) | `requirements.txt` | Project default SDK (`.idea/misc.xml`). Has `websockets`, `pyyaml`, `librosa`, `numpy`, `pytest` for root `tests/function/` and scripts. |
| `max-assistant` | `services/max-assistant` | `.idea/max-assistant.iml` | `services/max-assistant/.venv/bin/python` (`/home/robert/projects/max/services/max-assistant/.venv/bin/python`) | `requirements.txt` (runtime + test deps), `pyproject.toml` (build/pytest config) | **Dedicated `.venv`**, separate from root. Contains `fastapi`, `langchain_*`, `langgraph`, `neo4j`, `ollama`, `openai`, `aiomqtt`, `pydantic`, `wyoming`, `freezegun`, `pytest`, `coverage`, etc. Source root is `src/` (`pythonpath = ["src"]`). |
| `max-stt` | `services/max-stt` | `services/max-stt/.idea/max-stt.iml` | Inherits project SDK (`./.venv/bin/python`) | `services/max-stt/requirements.txt` | **No local `.venv`**. Runtime deps (`faster-whisper`, `fastapi`, `uvicorn[standard]`, `numpy`) are installed in its Docker container (`make stt`, Python 3.11), not in the host root `.venv`. |
| `max-tts` | `services/max-tts` | `services/max-tts/.idea/max-tts.iml` | Inherits project SDK (`./.venv/bin/python`) | `services/max-tts/requirements.txt` (`wyoming`) | **No local `.venv`**. Runs containerized via `rhasspy/wyoming-piper` (`make tts`). Note: `wyoming` is installed in `services/max-assistant/.venv`, not in root `.venv`. |
| `ollama` | `services/ollama` | `services/ollama/.idea/ollama.iml` | Inherits project SDK (`./.venv/bin/python`) | None | Docker-only module (`Dockerfile` / `docker-compose.yaml`); no Python code. |

### Mandatory Rules for Running Python, Pytest, and Package Commands

1. **Never rely on bare `python`, `python3`, `pytest`, or `pip` from `$PATH`.** Always invoke the exact `.venv/bin/python` for the module you are working in.
2. **Super-repo root (`.` and `tests/`):**
   ```bash
   # Run Python
   ./.venv/bin/python <script.py>

   # Run root functional tests
   ./.venv/bin/python -m pytest tests/

   # Install / inspect packages for root
   ./.venv/bin/python -m pip list
   ./.venv/bin/python -m pip install -r requirements.txt
   ```
3. **`services/max-assistant`:**
   Run commands with `services/max-assistant` as the working directory (so `pyproject.toml`, `pythonpath = ["src"]`, and relative config files resolve properly) and use `services/max-assistant/.venv/bin/python`:
   ```bash
   cd services/max-assistant

   # Run Python
   ./.venv/bin/python <script.py>

   # Run unit or functional tests (uses pyproject.toml testpaths/pythonpath)
   ./.venv/bin/python -m pytest tests/unit
   ./.venv/bin/python -m pytest tests/function

   # Install / inspect packages
   ./.venv/bin/python -m pip list
   ./.venv/bin/python -m pip install -r requirements.txt
   ```
   Or from the super-repo root without changing directories permanently:
   ```bash
   (cd services/max-assistant && ./.venv/bin/python -m pytest tests/unit)
   ```
4. **CRITICAL WARNING about `uv run` in `services/max-assistant`:**
   - Although `services/max-assistant/pyproject.toml` and `uv.lock` exist, `pyproject.toml` currently lists **only** `pytest>=9.1.1` in `[project].dependencies`, while all runtime dependencies live in `services/max-assistant/requirements.txt` and are installed in `services/max-assistant/.venv`.
   - **Do NOT run plain `uv run ...` inside `services/max-assistant/`**, as `uv` will sync `.venv` against `pyproject.toml`/`uv.lock` and uninstall `requirements.txt` packages (`fastapi`, `langgraph`, `neo4j`, etc.).
   - Prefer `./.venv/bin/python` directly. If you use `uv`, always pass `--no-sync` (or use `uv pip` targeting that interpreter):
     ```bash
     cd services/max-assistant
     uv run --no-sync --python ./.venv/bin/python pytest tests/unit
     uv pip install --python ./.venv/bin/python -r requirements.txt
     ```
5. **`services/max-stt` and `services/max-tts`:**
   - Neither has its own host `.venv`. Use `./.venv/bin/python` for basic host-side Python checks, and use Docker Compose / `Makefile` targets (`make stt`, `make tts`, `make dev-build`) to build and test service runtime behavior with container dependencies.

---

## 3. Git Rules for the Super-Repo & Submodules

Every directory in `.idea/vcs.xml` (`.`, `services/max-assistant`, `services/max-stt`, `services/max-tts`, `services/ollama`) is its own Git repository boundary.

1. **Always run Git commands inside the specific sub-repo you are modifying** (via `cd services/<sub-repo>` or `git -C services/<sub-repo> ...`):
   ```bash
   git -C services/max-assistant status
   git -C services/max-assistant diff
   git -C services/max-assistant log -n 5 --oneline
   ```
   Running `git status`, `git diff`, `git add`, `git commit`, or `git push` only at the super-repo root **will not** show file-level diffs inside submodules and **will not** stage, commit, or push changes made inside them.

2. **Check the active branch inside each sub-repo before editing or committing:**
   - Submodules can be on different branches (or in a detached `HEAD` state) independently of the super-repo.
   - Note that default branch names differ across submodules (`services/max-stt` uses `master`; `services/max-tts`, `services/ollama`, and `max` use `main`; feature branches like `feature/#51-cloud-llm` may be active in both `.` and `services/max-assistant`).
   ```bash
   git -C services/<sub-repo> branch --show-current
   ```

3. **Follow the two-step commit & push order when submodule code changes:**
   - **Step 1 (inside the submodule):** Stage, commit, and (when requested) push inside `services/<sub-repo>` first:
     ```bash
     git -C services/max-assistant add <files>
     git -C services/max-assistant commit -m "<message>"
     git -C services/max-assistant push
     ```
   - **Step 2 (at the super-repo root, only when updating the pinned submodule revision):** After committing inside the submodule, the super-repo will show `modified: services/<sub-repo> (new commits)`. Stage and commit that gitlink pointer update explicitly at the super-repo root **only after** the submodule commit is created (and push the submodule before pushing the super-repo so the referenced SHA exists on the remote):
     ```bash
     git add services/max-assistant
     git commit -m "Update max-assistant submodule pointer"
     ```

4. **Check status across the whole workspace explicitly:**
   ```bash
   # Super-repo status + submodule pointer overview
   git status
   git submodule status

   # Per-submodule working tree status
   git submodule foreach 'git status -sb'
   ```

5. **Avoid blind `git add -A` / `git add .` at the super-repo root:**
   - Staging everything at root can accidentally include unintended submodule pointer updates alongside super-repo changes (`Makefile`, `docker-compose*.yaml`, `proxy/`, `services/mosquitto/`, `tests/`). Stage specific paths instead.

6. **Super-repo-only paths:**
   - Changes in root files, `proxy/`, `services/mosquitto/`, `scripts/`, `doc/`, and `tests/` belong directly to the super-repo and should be managed with Git at `/home/robert/projects/max`.
