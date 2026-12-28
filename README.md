<div align="center">

<img src="https://raw.githubusercontent.com/manzzaano/leo-code/main/docs/assets/banner.png" alt="leo-mcp tells your coding agent what an edit could break. Example: extract_from_file has four callers, each with file and line, and one of them has no test." width="100%">

# leo-mcp

**An MCP server that gives your coding agent the real call graph of your repo:**
**where a symbol is, who calls it and what breaks if you change it, with `file:line` in every answer.**

[![PyPI](https://img.shields.io/pypi/v/leo-mcp?label=PyPI&color=7c3aed)](https://pypi.org/project/leo-mcp/)
[![npm](https://img.shields.io/npm/v/leo-mcp?label=npm&color=7c3aed)](https://www.npmjs.com/package/leo-mcp)
[![Python 3.11 to 3.14](https://img.shields.io/badge/python-3.11%20to%203.14-7c3aed)](https://github.com/manzzaano/leo-code/blob/main/pyproject.toml)
[![Tests](https://github.com/manzzaano/leo-code/actions/workflows/test.yml/badge.svg)](https://github.com/manzzaano/leo-code/actions/workflows/test.yml)
[![Audit](https://github.com/manzzaano/leo-code/actions/workflows/audit.yml/badge.svg)](https://github.com/manzzaano/leo-code/actions/workflows/audit.yml)

No LLM, no API key: it parses your repo on your machine. Works with Claude Code, Cursor, Codex and opencode.

<table>
<tr>
<td align="center" width="240"><b>0 missed callers</b><br/><sub>in the 2,594 django and sympy calls<br/>that the jedi type engine could check</sub></td>
<td align="center" width="240"><b>81% to 98% fewer tokens</b><br/><sub>per <code>get_context</code> lookup, vs. opening<br/>the main file or every file involved</sub></td>
<td align="center" width="240"><b>Under 6 ms</b><br/><sub>slowest graph query<br/>with 345,000 symbols indexed</sub></td>
</tr>
</table>

[Quickstart](https://github.com/manzzaano/leo-code#quickstart) · [What it answers](https://github.com/manzzaano/leo-code#what-your-agent-gets) · [How accurate it is](https://github.com/manzzaano/leo-code#how-accurate-it-is) · [Limits](https://github.com/manzzaano/leo-code#languages-and-what-it-doesnt-do) · [Español](https://github.com/manzzaano/leo-code#en-español)

</div>

---

Without a map, a coding agent greps for a name, opens whole files and guesses what depends on what. With leo-mcp it asks:

```
> graph op=who_calls symbol=extract_from_file
[who_calls] extract_from_file — 9 call site(s) in 8 caller(s), with proof:
  · _extract_ts_js (function) @ leo_code/core/orggraph.py:28 → calls at :41
  · _fresh (function) @ leo_code/guard_hook.py:234 → calls at :244
  · _from_map (function) @ leo_code/guard_hook.py:319 → calls at :326
  · Indexer._process_one (method) @ leo_code/rag/indexer/watcher.py:62 → calls at :69
  ...
```

## Quickstart

```bash
uv tool install leo-mcp    # installs the leo-mcp command
leo-mcp init --user        # Claude Code: every repo, hooks included, nothing written in them
leo-mcp doctor             # checks the setup and prints the config for other clients
```

- **Cursor, Codex, opencode:** `leo-mcp init --client cursor|codex|opencode` inside your project.
- **Just the server, no hooks:** `claude mcp add leo-mcp -- leo-mcp`.
- **Without installing anything:** `claude mcp add leo-mcp -- npx -y leo-mcp`. On native Windows `npx` is a batch file and needs a shell: `claude mcp add leo-mcp -- cmd /c npx -y leo-mcp`.
- **Without uv:** `pip install leo-mcp` with Python 3.11 or later. [uv](https://docs.astral.sh/uv/) fetches Python for you.

Or in one line, which installs uv if needed and runs `leo-mcp init --user` when Claude Code is there:

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/manzzaano/leo-code/main/install.sh | sh
# Windows
powershell -ExecutionPolicy ByPass -c "irm https://raw.githubusercontent.com/manzzaano/leo-code/main/install.ps1 | iex"
```

leo-mcp is in beta. Later on, `leo-mcp update` is all you need ([details](https://github.com/manzzaano/leo-code#updating)).

## What your agent gets

Two tools, plus server instructions that tell the agent when to use them.

**`graph`** answers from the parsed call graph. The same question always gives the same answer, each result cited `file:line`:

| op | answers |
|---|---|
| `where` | where a symbol is defined (up to 30 definitions listed, the rest counted per file) |
| `who_calls` | its direct callers, with the line of each call |
| `impact` | everything that transitively depends on it: what breaks if you change it. Your code first, tests after; 25 in detail, the rest counted per file |
| `trace` | the call path from A to B, including frontend `fetch('/api/x')` → backend route |
| `guard` | `impact` plus which affected symbols have **no test** |

**`get_context`** takes a question in plain language and returns the symbols that answer it, with their bodies, compressed. Every response says what it saved:

```
> get_context "how is the index kept up to date after an edit"
[leo-mcp · 1,330 tokens of AST context from 4 files of ~38,704 (-97%) · 2,790 symbols. ...]
```

It works best when the question names something in the code. A purely conceptual question ("how does template rendering work") can miss.

## It warns you before your agent breaks something

`leo-mcp init` (and `init --user`) also installs a `PreToolUse` hook in Claude Code. Before the agent edits a
symbol, leo looks up who calls it. If one of its **direct callers** has **no test**, it says
so — to the agent, with each caller as `file:line`, so that it checks them, and to you, in one
line:

```
leo: ensure_structural → 2 direct caller(s) with no test (200+ dependents)
```

The rest of the time it says nothing, by design: a warning that fires on every edit is a
warning you turn off. Callers that *are* covered by a test raise nothing, untested code
further up the chain only counts toward the total, and editing a test file raises nothing.
On leo-mcp's own code it speaks for about 1 symbol in 5 (121 of 565, measured in November 2026).

It costs about 0.3 s per edit on a 1,800-symbol index. It never builds an index (no index yet →
silence), it goes quiet above a 2 MB index (about 13,000 symbols) or past 2 s instead of adding
seconds to every edit, it re-reads the file you are editing if it changed after the index was
written, and it
**never blocks an edit**: it has no way to. It emits no permission decision and always exits
0, and both invariants have tests.

So that "no index yet" doesn't mean a silent first session, `init --user` adds a second hook:
on `SessionStart` in a git repo it starts `leo-mcp index` in the background and returns at
once, printing nothing. Turn it off with `LEO_INDEX_HOOK=0`.

**Its silence is not a guarantee.** Same static graph as the rest of the product: a dependency
through a WebSocket, a queue, a subprocess or a name built from strings is not in it, so the
list can be incomplete. It is a net, not a proof — the decision stays yours.

## How accurate it is

Two different questions, checked in CI against tools that are not leo-mcp. The numbers are from the run on `main` of 21 December 2026.

**Does it see every call that is written in the code?** Yes. `benchmark/audit_formal.py` re-derives every edge with Python's `ast`, and `benchmark/ts_oracle.py` with the TypeScript compiler:

| Check | Scale | Result |
|---|---|---|
| Python calls vs. `ast` | this repo, django, sympy and scipy: 504,099 edges | 0 false, 0 missed |
| TypeScript/JavaScript calls vs. `tsc` | TypeScript compiler repo: 67,017 edges | 0 false, 0 missed (371 files skipped: tree-sitter can't read their syntax) |

**Does it know which function each call goes to?** Not always, and it says so. In Python, `x.save()` may go to any `save` when the type of `x` can't be known. leo-mcp then lists every candidate instead of picking one. Measured against [jedi](https://github.com/davidhalter/jedi) on 5,000 calls per repo, over the ones jedi can resolve:

| Repo | Real destination missed | Gives exactly the real destination |
|---|---|---|
| django | 0 of 1,025 | 74.4% |
| sympy | 0 of 1,569 | 79.8% |

In the rest the real one is there, next to others with the same name. For very common names that can be a long list. `symbol="Class.method"` or `path/file.py:name` narrows it.

**And the rest of the audit:**

| Check | Scale | Result |
|---|---|---|
| `guard` coverage vs. `coverage.py` | 433 functions run by the tests | none wrongly reported as untested |
| `impact` vs. real mutation testing | `compress` and `classify_task`, mutated | all 66 failing tests were in the predicted set |
| Latency | 345,668 symbols | slowest query 5.6 ms, slowest guard review 11 ms |
| Memory | django, 72,139 symbols | 387 MB peak, cold or warm |

## Languages, and what it doesn't do

- **Full AST:** Python (`ast`) and TypeScript/TSX/JavaScript (tree-sitter), including functions declared as variables or object properties (`const Page = () => …`, `const load = useCallback(() => …)`, `api = { jobs: () => get("/api/jobs") }`) and Python class attributes (`min_match_score: int = 60`).
- **Approximate** (regex-level): Go, Java, Rust, C/C++, C#, Ruby, PHP, Kotlin, Swift and others.
- **Skipped:** dependencies, build output (`node_modules`, `.next`, `dist`, `target`…), minified bundles, files over 512 KB, and anything in `.gitignore` when the repo uses git.
- **Not in the graph:** it is a static graph. Calls through WebSockets, subprocesses, queues, reflection or string-built dispatch are not edges, and using a type (a dataclass in an annotation) is not a call. Values that merely come out of a call (`const rows = items.filter(…)`) are not symbols.
- **Your files stay put.** The index lives in your user cache (`%LOCALAPPDATA%\leo-mcp` or `~/.cache/leo-mcp`), never inside your repo. It is kept up to date incrementally: a filesystem watcher re-parses only what actually changed, so a call that finds nothing new costs nothing (on a 20,000-file tree, re-scanning it cost 1.5-2.0 s per call).

## Measured with real agents

These runs used earlier versions. The shorter answers of 0.5.7 have not been re-measured with agents yet.

**opencode, 15 tasks × 3 runs, full token accounting including subagents** (2026-07-14):

| Metric | Threshold | Result |
|---|---|---|
| Answer quality (LLM judge) | with MCP ≥ without | ✅ +0.18 (5.00 vs 4.82) |
| Duration | ≤ +10% | ✅ −14.2% |
| End-to-end tokens | ≤ +10% median per task | ✅ +1.9% median · **−30.1% pooled** |

The honest claim: savings are per lookup and show up on heavy tasks (pooled −30%). On a typical task the token cost is neutral. What an agent without it can't get is a structurally correct answer. An early "−40% end-to-end" goal was dropped after six configurations measured worse or neutral.

<details>
<summary><b>Field test on another project, with Claude Code and opencode</b></summary>

**Field test on a project that isn't this one** (2026-09-15, NEXUS: FastAPI + Next.js/TSX, not a git repo, with 49 MB of saved web pages inside):

| | Result |
|---|---|
| Install from scratch (`uvx`, cold cache) | 6 s, 114 MB, no torch |
| Indexed | 476 symbols (Python 450 · TypeScript 25); 59 of 60 minified bundles skipped |
| Index time | cold 1.0 s · reload from cache 0.05 s (CLI) |
| `graph` latency | < 10 ms |
| `get_context` vs reading the files it covers | −82% and −90% on the two sample questions |
| Files written inside the project | 0 (directory listing diffed before/after) |

Then real agents answered 8 questions about NEXUS whose answers are known, each with and without leo-mcp (read-only, n=1 per question):

| | Claude Code + Sonnet | opencode + DeepSeek V4 Flash |
|---|---|---|
| Tokens, median per task | **−21%** | −4% |
| Tokens, pooled | **−26%** | **−19%** |
| Duration | +0.4% | −2.2% |
| Questions where the agent used leo-mcp | 8/8 | 6/8 |
| Correct answers (without → with) | 7/8 → 7/8 | 7/8 → 7/8 |

Savings came from structural questions (impact of changing a type −59%, "what happens when I press Start" −69%). Simple lookups cost the same or more. With n=1 per question, treat per-task numbers as noisy.

The field test found and fixed several bugs a user would have hit: TS/TSX was never indexed through MCP, two first-use hangs on Windows (a `git` call and a native import, both blocked by the stdio pipe), a Python `d.get()` counted as a caller of a TypeScript `get()`, `who_calls` cited the caller's definition line instead of the call line, and asking about an HTTP endpoint returned its signature without the body.

</details>

## Updating

```bash
leo-mcp update
```

One command, however leo-mcp was installed (uv tool, pipx, pip, a venv without pip). It updates in place and works with sessions open. It prints exactly what to do when it can't, for example with an npx/uvx setup. Re-running the one-line installer does the same: it notices leo-mcp is there and calls `leo-mcp update`. (`uv tool install leo-mcp` on its own only says it's already installed.) So "update", "upgrade" or "reinstall" all end in the same place, whoever asks and however they ask. The MCP server tells your agent so.

- **You don't need to watch for releases.** leo-mcp checks PyPI at most once a day, in the background. When there is a newer version, the first answer of each session ends with a line telling the agent to tell you, with the command to run. Only the package name is sent; `LEO_UPDATE_CHECK=0` turns the check off. `leo-mcp update --check` asks right away.
- **Sessions already open keep the old version until you restart them.** A running process can't swap its own code. New sessions use the new version at once.
- **Nothing else to do.** The client config and the hooks point to the same command and the same Python, so they keep working. Old indexes are cleaned up by themselves: other formats right away, unused ones after 60 days, those of folders that no longer exist on the next sweep.
- **On Windows, don't use `uv tool install --force` or `uv tool upgrade` with sessions open.** They rebuild the whole environment while its `python.exe` is in use, fail halfway and leave leo-mcp broken until you reinstall. `leo-mcp update` avoids that. With pip or pipx, Windows can't replace a `leo-mcp.exe` that is running. `leo-mcp update` checks first and, if it's in use, changes nothing and tells you to close those sessions and run it again. With a pip install the command is `python -m leo_code.cli update`, using the Python leo-mcp is installed in; the agent gets the exact line.

## Uninstalling

```bash
leo-mcp init --remove --user   # if you used init --user
leo-mcp init --remove          # in each repo where you ran init
uv tool uninstall leo-mcp      # or: pip uninstall leo-mcp
```

Remove the configuration first: once the package is gone, the hooks left in `settings.json` would fail on every edit. `--remove` only takes out leo-mcp's own hooks and MCP entry and leaves everything else in those files as it was. The index cache (path shown by `leo-mcp doctor`) can then be deleted by hand.

## CLI

```bash
leo-mcp index            # index the current repo and show what leo-mcp sees
leo-mcp doctor           # check the install, print the config snippet
leo-mcp init             # add leo-mcp to this project's .mcp.json + the pre-edit guard hook
leo-mcp init --no-hook   # ...without the hook
leo-mcp init --user      # Claude Code for all your repos: user-scope server + both hooks, nothing in the repo
leo-mcp init --remove    # undo init in this repo (add --user for the user-wide setup)
leo-mcp update           # update to the latest version, however it was installed
```

## Configuration

None needed. To change a default, set an environment variable:

<details>
<summary><b>All the variables</b></summary>

| Env var | Default | Effect |
|---|---|---|
| `LEO_REPO` | client's working dir | repo to index when a tool call gives no `repo_path` |
| `LEO_SEMANTIC` | off | `1` turns on semantic recall in `get_context`; needs the `semantic` extra (`uv tool install "leo-mcp[semantic]"`, sentence-transformers, ~2 GB with torch, ~400 MB more per session). Off even when the extra is installed. `graph` doesn't need it |
| `LEO_IDLE_EXIT_S` | `600` | the index lives in a child process that exits after this many seconds without tool calls, so an idle session gives its memory back (~65 MB left); the next call restarts it from the on-disk index. `0` keeps it |
| `LEO_CALL_TIMEOUT_S` | `900` | a tool call that takes longer stops its worker (the next call starts a fresh one) |
| `LEO_WORKER` | `shared` | `shared`: one process per repo serves every session that queries it, and exits after `LEO_IDLE_EXIT_S` idle or when its last session closes; sessions with different `LEO_*` settings (`LEO_SEMANTIC`, `LEO_MAX_FILE_KB`...) get separate processes. `session`: a child per session. `0`: everything in the server process (memory is kept until the session ends) |
| `LEO_MAX_WALK_FILES` | `50000` | a folder that is not a git repo and has more files than this is not indexed (pass `repo_path` with the project inside it). Nested git repos are never walked into |
| `LEO_SESSION_HINT` | `1` | the SessionStart hook tells the agent how to load and use leo-mcp in a git repo; `0` silences it |
| `LEO_LOG_LEVEL` | `INFO` | the log in `<cache>/logs/leo-code.log`: start-up, indexing with memory, worker start/stop with memory freed, every guard-hook check |
| `LEO_CACHE_DIR` | user cache | where indexes and logs go |
| `LEO_MAX_FILE_KB` | `512` | skip source files larger than this |
| `LEO_WATCH` | `1` | filesystem watcher; `0` falls back to re-scanning the tree (network mounts that drop events) |
| `LEO_GUARD_HOOK` | `1` | the warning before an edit; `0` silences it without touching your settings |
| `LEO_UPDATE_CHECK` | on | `0` stops the daily check for a new version on PyPI (only the package name is sent) |
| `LEO_MCP_FROM` | `leo-mcp==<version>` | source `uvx` uses when the leo-mcp command isn't installed (local wheel, git URL) |

</details>

## How it works

```
source ─► AST (Python ast, tree-sitter) ─► capsules: functions/classes with calls, file:line
        ─► per-repo index in the user cache, updated incrementally
        ─► graph: where / who_calls / impact / trace / guard     (no model involved)
        ─► get_context: exact + BM25 + structural scorer (+ semantic, optional) → RRF → compressed
```

Frontend/backend boundary: a `fetch('/api/users')` is stitched to the `@app.get('/api/users')` that serves it (`core/boundary.py`), so `trace` follows data across services. Edges never cross languages by name alone: a Python `d.get()` is not a caller of a TypeScript `get()`.

```
leo_code/
├── cli.py              # leo-mcp serve | index | doctor | init | update
├── engine.py           # per-repo persistent index + hybrid retrieval + compression
├── core/               # parsers, graphquery (the graph), guardian, boundary
├── rag/                # indexer, compressor, bm25, scorer, optional vector store
└── server/mcp_server.py
npm/                    # npm launcher: runs the Python package via uv
```

## Development

```bash
git clone https://github.com/manzzaano/leo-code.git && cd leo-code
pip install -e ".[dev]"
pytest -q                               # includes an end-to-end test of the stdio server
node --test npm/bin/leo-mcp.test.js     # npm launcher
python benchmark/mcp_client_bench.py    # real MCP client, token-reduction gate
```

Bugs and questions: [issues](https://github.com/manzzaano/leo-code/issues). License: [MIT](https://github.com/manzzaano/leo-code/blob/main/LICENSE).

---

## En español

`leo-mcp` es un servidor MCP que le da a tu agente de código (Claude Code, opencode, Cursor, Codex) el grafo de llamadas real de tu repo. Con él responde dónde se define algo, quién lo llama, qué se rompe si lo cambias y el camino de A a B, citando siempre `archivo:línea`. Sin LLM y sin API key.

Está en beta, publicado en PyPI y npm:

```bash
uv tool install leo-mcp
leo-mcp doctor
claude mcp add leo-mcp -- leo-mcp
```

Para actualizar, siempre `leo-mcp update`, sea cual sea la instalación y aunque haya sesiones abiertas. leo-mcp avisa solo cuando sale una versión nueva: el agente te lo dice. Las sesiones ya abiertas siguen con la versión anterior hasta que las reinicias. Nada más: ni la configuración ni los índices necesitan que hagas nada.

Requisitos: [uv](https://docs.astral.sh/uv/), o Python ≥ 3.11 con `pip install leo-mcp`. El índice vive en la caché de usuario, nunca dentro de tu proyecto. Los números y la metodología están arriba, con los comandos para reproducirlos. El caso de estudio completo está en [ismaelmanzano.com/sistemas/leo-mcp](https://ismaelmanzano.com/sistemas/leo-mcp).
