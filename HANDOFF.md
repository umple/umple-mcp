# umple-mcp: handoff notes

For whoever continues this project. Written in December 2026 by Saad Moumine (GitHub: Samoumine), uOttawa capstone team T08 "Umple AI from requirements", supervised by Prof. Tim Lethbridge.

Issue: [umple/umple#2275](https://github.com/umple/umple/issues/2275). Read the whole issue first: the discussion there explains most of the decisions below.

---

## 1. Where things stand

| | Status |
|---|---|
| Project setup (TypeScript, MCP SDK, license, README) | Done, on `main` |
| `umple_validate` tool + one-shot runner + 34 tests | Done, merged in PR #1 (Dec 2 2026) |
| CI (tests on GitHub for every PR) | Not started |
| Server mode (keep one umplesync running) | Not started, fully researched (section 6) |
| `umple_generate` and `umple_list_targets` | Not started |
| Setup guides for Claude Code, Cursor, VS Code | Not started (only a Claude Code example in the README) |
| Evaluation: Skills vs MCP vs both | Not started |
| User manual page "Umple MCP Server" (AI section of the Umple manual) | Written; PR in umple/umple (Dec 2026) |

In one sentence: **the foundation and the first tool work and are tested; everything else is planned and researched but not built.**

### Where things are written down
| Document | For whom | What's in it |
|---|---|---|
| This file (`HANDOFF.md`) | The next developer | The full story: decisions, facts, next steps |
| `README.md` | Anyone using or building the server | Install, run, test |
| `AGENTS.md` | AI coding tools (and you) | The short rules for working in this repo |
| [Umple MCP Server](https://manual.umple.org/?UmpleMCPServer.html) in the Umple user manual (source: `build/reference/5003UmpleMCPServer.txt` in umple/umple) | Users | What the server does, how to set it up, troubleshooting. **Update it when you add a tool.** |
| [umple/umple#2275](https://github.com/umple/umple/issues/2275) | Everyone | The discussion and decisions, and the prof's answers |

---

## 2. What this project is

An **MCP server** lets AI tools (Claude Code, Cursor, VS Code Copilot…) call outside programs as "tools". This server gives them Umple: the AI sends `.ump` files, and gets back the compiler's errors, so it can fix its own Umple code and try again.

An MCP server can offer 3 kinds of things:
- **Tools**: actions the AI calls (this project, so far)
- **Resources**: information the AI reads (e.g. manual pages)
- **Prompts**: ready-made instructions the user picks

The agreed plan (on the issue) is tools first; resources and prompts are decided after the evaluation.

**How it relates to Umple Skills** ([umple/umple-skills](https://github.com/umple/umple-skills), issue umple/umple#2302): Skills teach the AI how to write Umple; MCP gives it tools to check and generate. They are meant to work together. The issue thread (Jan–Feb 2026) has the full debate.

**This repo holds only the MCP server**, not Umple. It uses `umplesync.jar`, built from [umple/umple](https://github.com/umple/umple), the same way [umple/umple-lsp](https://github.com/umple/umple-lsp) and the VS Code extension do.

---

## 3. How it works today

One `umple_validate` call:

```
AI tool ──(MCP over stdio)──▶ src/index.ts (server)
                               └─▶ src/tools/validate.ts   checks the input
                                    └─▶ src/workspace.ts    writes the files to a new temp folder
                                         └─▶ src/umplesync.ts   java -jar umplesync.jar -generate Nothing <main>
                                         ◀── stderr (error JSON)
                                    └─▶ src/umpleErrors.ts  reads the JSON safely, cleans it
                               ◀── answer: text + structured data   (temp folder always deleted)
```

| File | Job |
|---|---|
| `src/index.ts` | Creates the server, registers the tools, connects over stdio |
| `src/tools/validate.ts` | Input rules, tool description, output shape, the handler |
| `src/umplesync.ts` | `UmpleRunner` interface + `OneShotRunner` (one Java process per call, 30 s timeout) |
| `src/workspace.ts` | Temp folder: create, write files, always delete |
| `src/umpleErrors.ts` | Finds and parses the error JSON, maps file names back, removes temp paths |
| `test/*.test.mjs` | 34 tests (`node --test`) |
| `test/smoke.mjs` | Starts the server like an AI tool would and calls `umple_validate` once |

**Input:** `files` (1–50 items `{ name, content }`, relative `.ump` paths, folders allowed, 1 MB total) and an optional `main` (default: the first file).

**Output:** text for the AI, plus `structuredContent`: `{ valid, errorCount, warningCount, problems: [{ kind, code, severity, file, line, message, url }] }`.

**Important rule:** errors in the model are a **normal answer**, not a tool failure, so the AI fixes the model and calls again. `isError: true` is only used when the tool itself fails (jar or Java missing, timeout, invalid input, unreadable output).

---

## 4. Getting started

### Requirements
- **Node.js 22 or later** (the code runs on 20+, but MCP Inspector needs 22.19+; we used Node 24)
- **Java 17** (the version Umple recommends)
- **`umplesync.jar`**: download the latest one from https://try.umple.org/scripts/umplesync.jar (the same version as UmpleOnline; the VS Code extension uses this URL too), or build Umple yourself (below). Building is only needed if you also change Umple itself.
- On Windows: use **WSL** (Ubuntu). Umple's build is much easier on Linux.

### Or build Umple to get the jar (only if you also work on Umple itself)
Follow the Umple wiki's [Development Setup](https://github.com/umple/umple/wiki/DevelopmentSetUp). In short: clone `umple/umple` to `~/work/umple`, link `~/umple` to it, add `~/umple/dev-tools` to your PATH, then run `fbumple` (first build) and `bumple` (full build with tests). The jar ends up at `~/umple/dist/umplesync.jar`.

**Don't trust "BUILD SUCCESSFUL" alone.** Check for failures:
```bash
bumple 2>&1 | tee ~/bumple.log
grep -i "fail" ~/bumple.log | tail -20                                             # should print nothing
grep -cE 'failures="[1-9]' ~/umple/dist/qa/cruise.umple/TESTS-TestSuites.xml       # should print 0
```

### Run this project
```bash
git clone https://github.com/umple/umple-mcp.git
cd umple-mcp
export UMPLESYNC_JAR="$HOME/umple/dist/umplesync.jar"
npm ci
npm test          # must say "skipped 0": otherwise the Java tests did not run
npm run smoke     # lists the tools and validates a broken model
npm run inspect   # opens MCP Inspector in the browser to call the tool by hand
```

### Use it from an AI tool (Claude Code example)
```bash
npm run build
claude mcp add umple-mcp -s user -e UMPLESYNC_JAR="$HOME/umple/dist/umplesync.jar" -- "$(which node)" "$PWD/build/index.js"
claude mcp list   # should show umple-mcp as connected
```
Then ask Claude to write a small Umple model with a mistake, check it with `umple_validate`, fix it, and check again. You should see two tool calls: the first finds the error, the second says valid.

---

## 5. Things we learned the hard way

### About umplesync (checked with the real jar, umplesync 1.38.0, Java 17)
- `java -jar umplesync.jar -generate Nothing <file>` checks a model without generating anything.
- The error JSON goes to **stderr**. **Warnings alone also produce it.**
- **The exit code is always 0, even with errors.** Never use it to decide if a model is valid.
- The JSON looks like `{ "results" : [ { "errorCode", "severity", "url", "line", "filename", "message" } ] }`. **All values are strings.**
- Severity: 1–2 = error, 3+ = warning (same rule as Umple's own `ErrorMessage`).
- **`filename` is only the base name** (`b.ump` for `lib/b.ump`). We map it back to the path the AI sent.
- **An empty file counts as valid.** We reject empty files ourselves.
- **A missing main file, or a `use` of a file that wasn't sent, is only warning 1510.** We check `main` ourselves, and the tool description tells the AI to send every `use`d file.
- **The JSON can be invalid:** `sanitizeForJson` in `UmpleParser/src/ParseUtilities_Code.ump` only escapes `\` and `"`. A message with a new line (e.g. internal error 9000 with a stack trace) breaks it. We parse defensively; the real fix belongs in umple/umple (section 9).
- For code targets like Java, stdout is `null` and **the generated files are written next to the input `.ump`**. Matters for `umple_generate`.
- One one-shot call takes **about 0.35 s**. This is the baseline to compare server mode against.

### About MCP and the setup
- **Never write to stdout in the server** (no `console.log`): stdout carries the MCP messages. Use `console.error`.
- **MCP clients only pass a few environment variables** (HOME, PATH, USER…) to the server they start. `UMPLESYNC_JAR` must be passed explicitly (`-e` in `claude mcp add`, in the Inspector, and in the tests).
- **Use the v2 SDK** (`@modelcontextprotocol/server` and `@modelcontextprotocol/client`). Many tutorials use the old v1 package `@modelcontextprotocol/sdk`, which has different imports.
- **Keep dependencies patched.** In Oct 2026 the SDK (2.0–2.2) and zod (< 4.6.6) had high-severity advisories. Run `npm audit --omit=dev` on every PR.

### About the dev environment (WSL)
- AI coding tools run commands in a **non-interactive** shell. Ubuntu's `~/.bashrc` stops early for those, so variables set at the bottom (like `UMPLESYNC_JAR`, or nvm's Node) are missing. Load them at the **top** of `~/.bashrc`, and restart the tool afterwards.
- Umple's full build needs the command `python`: `sudo apt install python-is-python3`.
- The Umple build downloads `build/txl/` (thousands of files git sees as new). Hide it locally: `echo "build/txl/" >> .git/info/exclude`. Don't delete it, the build needs it.

---

## 6. What's next, in order

Each step is one PR. The specs below come from the decisions on the issue.

### Step A: CI (do this first)
GitHub Actions on every push and PR, on Ubuntu and Windows: Java 17, Node 22+, download the latest `umplesync.jar` from https://try.umple.org/scripts/umplesync.jar (the URL used in `src/utils/umpleSync.ts` of [umple/umple.vscode](https://github.com/umple/umple.vscode)), `npm ci`, `npm test` (fail if the Java tests are skipped), `npm run smoke`, `npm audit --omit=dev`. Then ask the prof to require CI on `main`.

### Step B: server mode
**Why:** the prof wants an option to keep one umplesync running, because starting Java for every call costs much more than the call itself (about 0.35 s each; 100 calls ≈ 35 s). jatingartan pointed out that the LSP tried this and dropped it ([umple/umple-lsp@a833e22](https://github.com/umple/umple-lsp/commit/a833e22)). **The prof's decision: build both modes behind a setting.**

Design:
- Add `ServerRunner` next to `OneShotRunner`, behind the existing `UmpleRunner` interface. The tools don't change.
- Choose with `UMPLE_MCP_MODE=oneshot|server`. Measure both, post the numbers on the issue, and let the prof pick the default.

Facts (read in the Umple source; **the reference client to copy is `serverRun()` in `umpleonline/scripts/compiler_config.php`**):
- Start: `java -jar umplesync.jar -server <port>`, with its working folder set to a **private temp folder** (it writes `versionRunning.txt` and `commandcount.txt` there).
- Protocol: plain text over TCP. Connect to `127.0.0.1:<port>`, write one command (same words as the command line), read until the server closes the connection. **One connection per command.**
- Commands: `-ping` (replies `Server is up`), `-quit` (clean exit), `-generate <Target> <file> [-s <sub>]…`.
- **Never send a command with only 1 argument** other than `-ping`/`-quit`: it calls `System.exit(1)` and kills the server.
- Errors come back as `ERROR!!<json>!!ERROR` followed by the normal answer.
- The server reads a command with one `read()` of at most 131072 characters: always pass code in files.
- It runs one command at a time (`synchronized`, static fields). Queue the calls on our side too.
- **Port:** start at 5559 (never 5555 = UmpleOnline, or 5556 = Umple tests). If the port is taken, the jar prints `ERROR - Could not listen for clients!` and exits; try the next one. Only use a server whose process **you started and is still running** and that answers `-ping`; otherwise you might `-quit` someone else's.
- **Avoid the LSP's mistake:** it started umplesync with `detached: true` and `unref()` on the fixed port 5555, which made orphaned JVMs and stuck connections. **Never use `detached` or `unref`.**
- **Fallback:** if the server can't start or a call fails, run that call in one-shot mode and restart the server in the background (UmpleOnline does the same).
- **Shutdown:** on stdin close, SIGINT or SIGTERM, send `-quit`, wait briefly, then kill the child. A SIGKILL can't be caught; document it.
- Tests: same results as one-shot, no `umplesync` process left after stopping (`pgrep -af umplesync`), two servers get two ports, busy 5559 moves to the next port, killing the server by hand falls back to one-shot.

### Step C: `umple_generate` and `umple_list_targets`
- **One tool for code and diagrams** (the prof: diagrams are just targets). Gv… diagram targets can return SVG with **`@viz-js/viz`** (MIT, WebAssembly Graphviz, ~13 ms per small diagram), so users don't need Graphviz.
- Read the generated files back from the temp folder for code targets (stdout is `null`).
- **No false success:** umplesync reports success for unknown targets and for Python without TXL. Check the target is known and that output was really produced; otherwise `isError`.
- Expose a curated list of targets (about 6 code languages and a few diagram types), not all ~35 generators.

### Step D: setup guides (covers umple/umple#2276)
Install guide for Claude Code, Cursor and VS Code, tested by following only the README in a clean folder. Decide how users get `umplesync.jar` (probably downloaded, like the VS Code extension). Possibly publish to npm so it installs with `npx`.

### Step E: evaluation
Compare 3 setups with the umple-skills evals: Skills only, MCP only, Skills + MCP (success rate, number of retries). **First, the eval checks must change:** in Oct 2026 they checked that the UmpleOnline API was called (22 "The API was called…" checks, 28 "response does not contain umple-message-error"), so an MCP-only run fails even when its answer is right. They should check the result instead (the final Umple compiles, the output has what was asked). The evals live in umple-skills: coordinate with its maintainers. Post the results on the issue and decide with the prof about resources and prompts.

---

## 7. Open questions for the prof (asked on the issue, Oct 2026)

Check the issue for answers before starting the related step.
1. **Compiler PR first?** jatingartan suggested a small umple/umple PR so the CLI outputs JSON with the errors and the generated files and fails when nothing is generated. It would make the MCP server thinner (helps step C).
2. **JSON escaping bug** (section 5): could be fixed in that same compiler PR.
3. **Security:** server mode listens on **all network addresses** (`new ServerSocket(port, backlog)` in `AbstractServer.ump`) with no password, and commands read and write files. On a laptop on public Wi-Fi, another computer could connect. Listening on 127.0.0.1 only would fix it. Matters before server mode becomes the default.

---

## 8. How we work

- **Branches:** from an up-to-date `main`, named `issue#2275_<short-description>`. Quote it in the shell (`"issue#2275_ci"`). **Never reuse a branch after its PR is merged.**
- **Commits:** `type(scope): summary` (like umple/umple), with "Part of umple/umple#2275" in the body. Only the final PR says "Fixes umple/umple#2275" (it closes the issue). Always write `umple/umple#2275`: a plain `#2275` links to this repo's own issues.
- **Tests in the same PR as the code.** Tests needing Java are skipped when `UMPLESYNC_JAR` isn't set; that's fine locally, but **a PR is only tested if they ran**.
- **Every PR has a "How I tested" section.** We tested every step twice, independently: automated tests plus a fresh reviewer (a new AI session with no memory of writing the code), and by hand (clean clone, MCP Inspector, a real AI tool fixing a broken model).
- **Probe before you build.** Before step 2a we ran the real jar on 9 small models; it showed 4 behaviours the source code didn't make obvious (section 5). Do the same before server mode and before `umple_generate`.
- **Stay in scope.** Bugs found along the way go to the prof's Kanban, not into your PR.
- **Stuck more than 30 minutes:** ask the prof on Teams, with the model you used, what you traced and what you tried.
- `AGENTS.md` (read by AI coding tools via `CLAUDE.md`) has the short version of these rules. Keep it up to date.
- **When a PR adds or changes a tool,** update the README, this file's status table, and the manual page in umple/umple (`build/reference/5003UmpleMCPServer.txt`).
- The branch `issue#2275_validate-tool` was merged in PR #1; if it still exists, delete it rather than reuse it.

---

## 9. People and links

- **Prof. Tim Lethbridge** (TimLethbridge): supervisor, reviews and merges PRs.
- **jatingartan**: Umple contributor; gave the one-shot vs server, viz-js, compiler-PR and evals feedback on the issue.
- **Johan Ning** (DraftTin): Umple LSP; the server calls umplesync the same way, so code may be shared.
- **Rayan Saadani Hassani** (ShmRayan) and the **umple-skills** maintainers (issue umple/umple#2302): coordinate on the evaluation, since the evals live in umple-skills.
- Capstone team T08 (2026): Saad Moumine (Samoumine, this MCP server), Ghita Sebban, Ilyas Ait Ali (Ilyas-Ait-Ali, requirement types and EARS), Rayan Saadani Hassani (ShmRayan, Skills).
- Related issues: umple/umple#2302 (Skills), umple/umple#2276 (Umple in AI tools like Cursor), umple/umple#2235 (AI in Umple), umple/umple#1985 (LSP).
- MCP docs: https://modelcontextprotocol.io. Anthropic's free course "Introduction to Model Context Protocol" is the fastest way to learn it.
