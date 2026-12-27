<div align="center">
  <img src="assets/logo.svg" alt="ClaudeR Logo" width="180"/>
  <h1>ClaudeR - The Modern Researcher's Toolkit</h1>
  <p>
    <b>Connect a live R or Python session, in RStudio or Positron, to Claude Code, Codex, or any MCP-based LLM agent. For interactive analysis, multi-agent orchestration, and automated manuscript auditing.</b>
  </p>
  <p>
    <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
    <a href="https://github.com/IMNMV/ClaudeR/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
    <a href="https://github.com/IMNMV/ClaudeR/stargazers"><img src="https://img.shields.io/github/stars/IMNMV/ClaudeR?style=social" alt="GitHub stars"></a>
    <br/>
    <a href="https://github.com/IMNMV/ClaudeR/actions/workflows/ci.yml"><img src="https://github.com/IMNMV/ClaudeR/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
    <a href="https://github.com/IMNMV/ClaudeR/commits/main"><img src="https://img.shields.io/github/last-commit/IMNMV/ClaudeR/main" alt="GitHub last commit"></a>
    <a href="https://pypi.org/project/clauder-mcp/"><img src="https://img.shields.io/pypi/v/clauder-mcp" alt="PyPI version"></a>
    <img src="https://img.shields.io/badge/R-%3E%3D4.0-blue?logo=r" alt="R version">
    <img src="https://img.shields.io/badge/Python-%3E%3D3.9-blue?logo=python&logoColor=white" alt="Python version">
    <a href="https://glama.ai/mcp/servers/IMNMV/ClaudeR"><img src="https://glama.ai/mcp/servers/IMNMV/ClaudeR/badges/score.svg" alt="ClaudeR MCP server"></a>
  </p>
</div>


**ClaudeR** connects MCP-configured LLM agents, like Claude Code or Codex, to the R session you are already working in. The agent runs code where your cleaned data and fitted models actually are, sees the plots it draws, reads the objects in your environment, and can edit the file open in your editor. A companion Python package does the same for a live Python session, and both work in RStudio and [Positron](https://positron.posit.co).

Several agents can share one session and divide the work between them, or you can run separate sessions side by side so each agent works on its own dataset without touching the others.

It covers much of what a paid research AI tool does, with the work happening in your own session and a record of every line an agent ran.

## Quick Start

```r
# Install
if (!require("devtools")) install.packages("devtools")
devtools::install_github("IMNMV/ClaudeR")

# Set up your AI tool
library(ClaudeR)
install_clauder()          # For Claude Desktop / Cursor
install_cli(tools = "claude")  # For Claude Code CLI

# Start the server in RStudio
claudeAddin()

# Or from any R console, with no window (terminal R, a cluster, Rscript)
start_server()
```

> **AI agents:** See [llms-install.md](llms-install.md) for automated setup instructions.

## Demo

| Single agent via Claude Desktop App | Multi-agent: Codex + Claude Code via CLI | GPT 5.4 Codex: Data analysis + Quarto report |
|:---:|:---:|:---:|
| [![Single Agent Demo](https://img.youtube.com/vi/KSKcuxRSZDY/0.jpg)](https://youtu.be/KSKcuxRSZDY) | [![Multi-Agent Demo](https://img.youtube.com/vi/5ZMyfR6ZvYU/0.jpg)](https://youtu.be/5ZMyfR6ZvYU) | [![Codex Quarto Demo](https://img.youtube.com/vi/TE-U8DPlShY/0.jpg)](https://youtu.be/TE-U8DPlShY) |

<details>
<summary><b>Recent Updates</b> (click to expand)</summary>

- **A stated "p < .001" is now always checked (R 0.16.9).** From an outside review. The number sweep counted a threshold such as "p < .001" as fine if any number anywhere in the output was smaller, so a negative coefficient, a 0 or an intercept's tiny p-value let a wrong p-value through: in the reported case the paper said p < .001 and the real p was .42. Now negative numbers never satisfy "p <", numbers above 1 never satisfy "p > .05", and every threshold is listed as `threshold_check`, which Reviewer Zero must confirm by recomputing the test it belongs to before the audit can finish.
- **Plot capture leaves the Plots pane alone (R 0.16.8).** From a user report ([#31](https://github.com/IMNMV/ClaudeR/issues/31)). With "Send plots to the agent automatically" turned off, ClaudeR still copied every plot and only then decided not to send it. Now it makes no copy and just tells the agent a plot was drawn, so it can ask with `execute_r_with_plot`. In RStudio a copy taken the instant a plot was printed could catch the Plots pane half-drawn and fail with "no applicable method for 'depth'". The report pinned this on timing: a short wait before the copy stopped every failure. ClaudeR now gives the pane half a second before copying, and tries once more if a copy still fails. Since R 0.16.5 a failed copy also closes the device it opened, so devices no longer pile up over a session.
- **Agents keep their name when the bridge restarts, and no tool waits past the app's time limit (R 0.16.7 / clauder-mcp 0.16.7).** From a field report. Apps give up on a tool call after about a minute (the Claude desktop app at about 60 seconds) and then restart the bridge. A fresh bridge used to start under a random name, so an agent waiting with 10-minute `wait_for_message` calls lost its name, and messages addressed to it went unread. Now the name set with `set_agent_name` is remembered for the app that runs the bridge, and a restarted bridge takes it back and says so. `wait_for_message` and `get_async_result` wait at most 50 seconds per call. Call again to keep waiting, or use `wake_on_message` to be woken whenever the message comes.
- **Agents are woken when a message arrives (clauder-mcp 0.16.6).** From a user request. An idle agent used to learn about a new message only by setting its own timer and checking. MCP gives a tool server no way to wake a model, but Claude Code and Antigravity both wake the agent when a command it left running in the background finishes. The new `wake_on_message` tool hands the agent such a command. It sits quietly until a message for that agent lands on the board, then finishes, and the agent's app wakes it to read the message. It marks nothing as read, so a message is never lost. It quits by itself if the app that started it closes. Agents don't need telling: the short introduction the bridge gives every agent on its first tool call says to keep one running whenever it waits on another agent, and so does the multi-agent protocol.
- **Fresh start gives agents an empty message board (R 0.16.6).** From a user report. The message board belongs to the session name, not to the R session, so a reused name such as "default" kept every message ever sent under it, and each new agent read all of them on its first check. Ticking **Fresh start on restart**, or `start_server(fresh_start = TRUE)`, now moves the old messages and every agent's read position to an `archive` folder inside `~/.clauder_coord/<session name>`, so agents start on an empty board. Nothing is deleted. It will not touch the board of a name another live R session is using.
- **ClaudeR without RStudio (R 0.16.6).** `start_server()` starts the server from any R console, so terminal R, a tmux pane, an ssh login on a cluster and `Rscript` all work. At a prompt it returns at once and agents are served while R is idle. Under `Rscript` it serves until interrupted. The editor tools are left out there, since there is no editor, and when R has no screen, plots go to a hidden image device so the agent still sees them. It works inside RStudio and Positron too, where it leaves the console free. `stop_server()` stops it. See [Terminal R and Clusters](#terminal-r-and-clusters).
- **Labelling calls run without Claude Code's own system prompt (clauder-mcp 0.16.5).** Claude Code gives the model a long block of built-in instructions before anything you type: that it is a command-line coding assistant, how to use Bash and the file tools, how to format replies for a terminal, how to handle git, when to ask permission, and so on. A labelling call has no tools, files or terminal for any of that to apply to, and it can colour the answers, so `run_annotation_job` now blanks it: each Claude call gets an empty system prompt, or just your `instructions`. `keep_claude_code_prompt = true` keeps it, for matching runs made before this version. A Claude Code without the `--system-prompt` option keeps it either way, and the first line of the raw replies file records which happened. `no_api_key` now removes every `ANTHROPIC_*` variable, not just the key and token, so a custom base URL can't route the call to a metered key either.
- **The first agent message reaches the log, and plot capture tidies up after itself (R 0.16.5).** Found during a two-agent demo. When the coordination log started empty, the addin treated the first message of the run as old history, so it never reached the console or the session log. It now skips only what was already in the log when you pressed Start Server, and a log you clear mid-run is shown from its first message. Separately, when copying a plot for the agent failed, the hidden image device the copy had opened stayed open. It is now always closed, and your current graphics device is left as it was.
- **Annotation instructions given once (clauder-mcp 0.16.4).** From a user's run. Task instructions had to go in a column copied onto every row, which bloated the file and repeated them for every row in a batch. `run_annotation_job` now takes `instructions` once and gives them to every call ahead of the rows. Claude gets them as a system prompt, so long instructions can be reused from call to call instead of paid for in full each time. The instructions are recorded at the top of the raw replies file.
- **Gemini CLI removed (R 0.16.4 / clauder-mcp 0.16.3).** Google shut Gemini CLI down on June 18, 2026, and Antigravity (`agy`) replaced it. `install_cli(tools = "gemini")` and the `gemini` option of `run_annotation_job` are gone, and both now point you to `agy` instead.
- **Labelling calls see only the row (clauder-mcp 0.16.3).** `run_annotation_job` now starts each Claude call with no tools, MCP servers, hooks, CLAUDE.md or slash commands, from an empty folder, so the model labelling a row sees nothing but that row (installed plugins are still listed but have nothing to run through). Older Claude Code versions get whichever of these options they have. Codex calls also start from an empty folder. Every reply is kept word for word in `{name}_annotating_raw.jsonl`. A reply that isn't valid JSON or doesn't fit the schema is asked again, up to three tries. Hitting your plan's usage limit stops the job with every saved row kept, and running it again picks up where it stopped. Two new options: `no_api_key = true` removes API keys from each call so the CLI uses your subscription login, and `batch_size` sends several rows per call for very large jobs (the default stays 1, so no row can influence another). A crash no longer leaves a job reading "running" forever, and the working file is never left half written.
- **The exported script reruns, and checkpoints restore by name (R 0.16.4).** Found rehearsing a demo. When an agent's code failed, the exported clean script kept that code as live code, so rerunning the script stopped at the same error; it now appears once, commented out. `restore_session("before_filter")` failed with "checkpoint not found" because only the stamped file name was accepted; the label a checkpoint was saved with now works, and a miss lists the checkpoints that exist.

- **Console logging turns on when it says it is on (R 0.16.3).** From a user report. "Also log my own console commands" is remembered between sessions and the box comes back ticked, but after restarting R nothing was being recorded until the box was unticked and ticked again. It now starts with the server. Calling `start_console_logging()` before starting a session also said logging was on while writing nowhere; it now says commands are recorded once a session starts, and they are. Starting a session prints where its log is, and your commands are no longer appended to the previous session's log while the server is stopped.

- **Fewer check-ins on long jobs, nothing lost from long output, a quieter Agents panel (R 0.16.2 / clauder-mcp 0.16.2).** `get_async_result` now waits for the job and returns the moment it finishes (up to `wait_s` seconds, default 300), so a 20-minute model fit takes a handful of calls instead of about 120. When output is too long to send in full, the whole thing is saved to a file and the agent is told where, so it can read the part that was cut instead of running the code again. The addin's Agents panel now hides agents not seen in a day, like `cr_roster()` already did, so a freshly opened session no longer lists agents from weeks ago.

- **Console logging from the addin fixed (R 0.14.2).** Ticking "Also log my own console commands" in the addin armed nothing on 0.14.1, while calling `start_console_logging()` in the console worked. Cause: `globalCallingHandlers()` (used to observe warnings and messages) can only be called with an empty handler stack, and inside the Shiny observer that handles the checkbox it errors, which aborted the function before the console callback was registered. The callback is now registered first and unconditionally; the handlers are installed only when logging is started from the console, and otherwise warnings are read from `last.warning` after each command. Started from the addin, `message()` output is the one thing not captured, and the addin says so.

- **Control what reaches the agent, and stop sending plots nobody saw (R 0.15.0 / clauder-mcp 0.15.0).** From two user requests. A new AGENT CONTEXT panel in the addin does two things. "Send plots to the agent automatically" can be turned off: the agent is told a plot was drawn and asks for it with `execute_r_with_plot`, saving roughly 4,500 tokens per image when you mostly want text. Your Plots pane is unaffected either way. "Tools available to the agent" hides whole groups you are not using (editor, session, coordination, background jobs, manuscript audit); all 41 tools cost about 8,600 tokens of schema on every request, and a programming-only session needs about 1,200 of that. Both settings are per session and take effect without a restart, though some MCP clients only notice a changed tool list on reconnect. Separately, a bug fix: `p <- ggplot(...)` returned a full image to the agent even though assignment displays nothing, so the agent was sent plots that never appeared in your Plots pane. Capture now requires the plot to have actually been shown.

- **Logging fixes (R 0.14.1).** Two problems from a user report. Agent output was never written to the log, only the code, because the entry was written before the code ran; the log now records what each call printed. And the output capture added in 0.14.0 could stop console logging entirely: it opened its own output sink before registering the console callback, so if that sink could not be opened, nothing was logged at all. Opening it is now optional and failing back to logging commands and their values, the sink is restored if another execution unwinds it, and an agent run no longer pops a sink it did not open. Logged output lines are marked so that replay, history and notebook export skip them.

- **Console logging now captures output, not just results (R 0.14.0).** From follow-up on the logging request. The log recorded the value a command returned, so anything printed as a side effect was missing: `cat()`, progress output, and `print()` called inside a function. Running `f()` showed the call but not what `f()` printed, which is exactly the context an agent needs when you hand it an error you hit yourself. Standard output is now teed to the log and grouped under the command that produced it, alongside the warnings, messages, and errors already captured. Your console still shows everything as normal.

- **Windows session-liveness fix (R 0.13.2).** Checking whether a recorded R session was still alive used `tools::pskill(pid, signal = 0)`. That is the standard idiom on Unix, but on Windows `pskill` always calls `TerminateProcess` regardless of signal, so the check killed the session it was asking about, then reported it as alive and left the stale discovery file in place. Starting a server could therefore terminate another RStudio session and leave agents routed to a dead port. Liveness is now probed without signalling. Separately, registering a session whose name is already held by a different live session now warns instead of silently overwriting its discovery file, which had left agents holding the wrong port and token.

- **Unified console logging (R 0.13.0).** The session log recorded what the agent ran, but not what you ran, so asking an agent to explain an error you hit in the console meant re-running the work through it. Tick "Also log my own console commands" under Logging and your console activity joins the same file, tagged by who ran what: the command, its printed result, and any warnings, messages, or errors. "Read the last 100 lines of the log" is now enough for an agent to see both sides of the session. Off by default; toggle it in the addin or call `start_console_logging()` / `stop_console_logging()`.

- **Editor tools fixed, plus approve-before-apply edits (R 0.12.5 / clauder-mcp 0.14.4).** From two user reports. `modify_code_section` and `insert_text` now save to disk by default and report `saved_to_disk`, so an agent no longer believes it wrote a file when the change sat unsaved in the buffer. Bounded replacements may change the line count (the old equality constraint is gone). Both tools accept a `path` to target a specific file, open and focus it, and refuse to edit a different document instead of failing silently. `get_active_document` now reports the path, the document id, and whether the buffer differs from disk, so buffer state and file state stop being confused for each other. New `suggest_edit` tool: the agent proposes a change and waits for the user to approve it, using `rstudioapi::showEditSuggestion()` when the installed rstudioapi provides it, and otherwise staging the edit unsaved so the user accepts by saving or rejects with undo.

- **Reviewer Zero now reasons, not just reconciles (R 0.12.4).** Added a mandatory Pass 5 (content reasoning) to the base auditing protocol. The deterministic tools (reconcile_values, verify_references, check_cross_references, probe_scripts) find numeric, reference, cross-reference, and code defects, but they do not reason about meaning, and a manuscript can clear every one of them and still be wrong. Pass 5 is a gated, equal-weight pass with eight checks the tools cannot do: instrument and source attribution, whether each reported test is computable from the data that exists, whether each cited figure or table actually contains the claimed evidence, magnitude wording, convergence across studies, causal and generality framing, data existence for descriptive claims, and supplement and appendix integration (every supplement cited, and no body claim resting on an uncited one). In a controlled benchmark on a synthetic manuscript with a known defect set, this raised detection from below a native-tools baseline (16.8 of 24) to clearly above it (21.3 of 24), recovering exactly the reasoning defects the old tool-led protocol was missing, with no rise in false positives.

- **Shared-connection identity, coordination visibility, and a stale-session guard (R 0.12.2 / clauder-mcp 0.14.2).** Three fixes from a live three-persona field session. (1) Personas sharing one MCP connection were renaming each other, because `set_agent_name` changes the identity of the whole connection. New `as_agent` parameter on `send_message`, `check_messages`, and `wait_for_message` acts as a named persona for one call, with a separate read cursor per name. The bridge now enforces the pattern: a second `set_agent_name` with a different name is refused unless forced, every send confirmation echoes the name it was sent as, and the agent intro states where the current identity came from. (2) Coordination messages bypass R by design, so the console and the Agents panel showed nothing while agents talked. The addin now echoes each new coordination event to the console in full (no truncation), appends it to the session log, and shows a live coordination roster with last-seen ages. (3) A bridge still pointed at a dead R session used to report "success" while writing to a coordination log no live agent reads. Coordination calls now fail loudly when no live session exists, and announce it when the connection re-binds to a different live session. Also from pilot 2: `check_cross_references` understands S-prefixed supplement numbering, and the audit protocol documents `unname()` for htest fields and author-plus-year citation matching.

- **Agent identity and cross-restart history (R 0.11.0 / clauder-mcp 0.13.0).** Built from field reports of a multi-day, three-agent session. New `set_agent_name` tool: an agent sets its working name (for example "Claude-Stasis") once, and execution history, message attribution, presence, and its read cursor all carry that name. This fixes the case where several agents or personas share one MCP connection and collapse into a single random id. `get_session_history` gains `include_past`: it parses prior session log files on disk, so the audit of who ran what now survives R restarts. The coordination protocol now makes identity the first step of check-in.

- **Researcher workflow release (R 0.10.0 / clauder-mcp 0.12.0).** Three workflows that paid tools charge for, built on machinery ClaudeR already had. (1) Systematic review screening: two independent AI screeners from different model families judge every abstract against your criteria, and the new `screening_report` tool computes agreement, Cohen's kappa, PRISMA flow counts, and the conflict set, so the human reads only the disagreements. (2) Grant Panel Mode: `grant_panel_prompt(rubric = "nih")` convenes a mock study section, one reviewer per criterion, anchored weaknesses, and a ranked list of revisions that would move the score. (3) Response to Reviewers: `reviewer_response_prompt()` parses a decision letter into a point-by-point registry, reruns analyses so answers carry real computed numbers, gates until every point is answered, and exports the response letter with `export_response_letter()` plus Word comments in the manuscript.

- **Coordination v2 + consensus gate (R 0.9.0 / clauder-mcp 0.11.0).** The multi-agent board is now a typed, append-only event log on disk, designed from field reports of real multi-hour multi-agent sessions: typed signals instead of prose-grepping, per-agent read cursors (the shared-dataframe race is structurally impossible), reply threading, lease-based task claims, a fact store for shared state, auto-stamped presence, and a `wait_for_message` tool that blocks until a partner's event arrives, without touching the busy R session. New consensus gate: after `propose_plan()`, every execution response carries an agreement banner until all agents run `confirm_agreement()` with the required sentence verbatim. Only then is the plan marked approved. Plus `referee_prompt(stance = "reviewer2")`: a hostile-but-fair Reviewer 2 that opens with an unprimed three-sentence read (central claim, and would a strong venue accept it?) and ranks findings fatal / must-fix / minor, each tagged to the study it concerns.

- **Referee Mode v2: configurable reviewers (R 0.8.0).** `referee_prompt()` now takes `lenses` (run any subset), `reviewers_per_lens` (2 = adversarial prosecutor + verifier pairs, 3 adds a backwards reader), `model` (a tier for all subagents, e.g. `"haiku"` for quick passes or `"opus"` for submission-grade, or a named per-lens vector), and `cross_vendor = TRUE` to dispatch logic/methods reviewers to a different model vendor via codex/agy/qwen one-shots. Anti-collapse rules are now mandatory in the protocol: reviewer prompts must be written from scratch per lens and stance, the consistency lens reads back-to-front, and every finding carries a corroboration count across independent reviewers.
- **Referee Mode (R 0.7.0 / clauder-mcp 0.10.0).** The substantive manuscript review that paid services charge ~$50 a pass for, running free on the subscription you already have, and delivered where it belongs: as Word comments in your manuscript. `reviewer_zero_prompt(referee = TRUE)` (or standalone `referee_prompt()`) runs five content-only review lenses (argument logic, methods, internal consistency, evidence presentation, framing) as parallel subagents where the CLI supports them. Every finding must anchor to a verbatim quote and survive an independent verification pass before it lands in the document, severities are kept honest, and a clean report on a sound paper is a valid outcome. Alongside it, the new `check_cross_references` tool deterministically catches dangling references ("see Table 4" when Table 4 no longer exists) and tables or figures the text never mentions.

- **Value-first auditing (R 0.6.0 / clauder-mcp 0.9.0).** Built from field feedback after a full manuscript+supplement audit. `read_file` now transparently extracts `.docx`/`.pdf` (previously returned raw bytes), and the extractor preserves structure: headings marked, table cells emitted row-wise with separators (they were previously dropped entirely). New `reconcile_values` tool: enumerates every number in a manuscript and reconciles each against the corpus your code produced, respecting displayed precision (5038.5 matches 5038.46), commas, percents, scientific notation, and `< .001` thresholds. The per-value `values_registry` makes numeric completeness a construction, not a diligence hope. Reviewer Zero now sets audit-clean print options (no more tibble 3-sig-fig false alarms), gates on the value sweep, and takes final verdicts from clean-room runs via `probe_scripts(capture_output = TRUE)`. CrossRef lookups retry with backoff instead of silently truncating the reference check on 429s.

- **Researcher toolkit release (R 0.5.0 / clauder-mcp 0.8.0).** Five additions aimed at getting papers out the door. (1) Reviewer Zero write-back: `reviewer_zero_prompt(writeback = TRUE)` turns every flagged claim into a native Word comment in a copy of the manuscript, via the new `annotate_manuscript()`. (2) Citation upgrades: `verify_references` now flags retracted/corrected papers using Crossref update notices, resolves arXiv IDs (with a cite-the-published-version check), and bibliographically matches DOI-less references. New `search_citations` (OpenAlex) and `get_bibtex` (doi.org) tools mean agents look up citations instead of inventing them. (3) `generate_notebook`: session logs become narrated Quarto lab notebooks that re-run the analysis when rendered. (4) `generate_codebook`: one call produces the variable-level codebook plus package/script/output inventory that OSF and journals require. (5) All wired into CI.
- **Session checkpoints (R 0.4.0 / clauder-mcp 0.7.0).** Three new MCP tools: `checkpoint_session` snapshots the R global environment to disk, `restore_session` rolls it back (saving the current state first, so restores are undoable), and `list_checkpoints` shows what's available. Agents are briefed to checkpoint before risky operations. Users can always recover from the console with `ClaudeR::restore_session()`.
- **Reviewer Zero: preregistration audits and robustness checks.** `reviewer_zero_prompt(prereg_path = ...)` appends a Pass 5 that audits the executed analysis against the preregistered plan and produces a complete deviation report. `reviewer_zero_prompt(robustness = TRUE)` appends a Pass 6 that runs a specification-curve analysis on the primary claims: defensible alternative specs fan out through background jobs and come back as a sensitivity table plus a specification curve.
- **Deep-dive audit release (R 0.3.1 / clauder-mcp 0.6.2).** 20+ bug fixes across the addin, bridge, and Lab Mode: reopened addin UIs now share live state with the running server (settings toggles work again after closing/reopening the UI), plot capture is device-aware (`png(); plot(); dev.off()` can no longer resend a stale on-screen figure), `modify_code_section` no longer corrupts replacements containing backslashes, async job results are idempotent and survive bridge timeouts, error responses include everything printed before the error, one agent's long computation no longer tells other agents the addin is down, and Lab Mode's Round-2+ re-verification gate actually fires. Session tokens now come from OS entropy. Logging is on by default. CI (GitHub Actions) now guards every push: R functional checks plus a real MCP stdio handshake against the built bridge.
- **mcp SDK pinned to 1.x.** The MCP 2026-07-28 spec release shipped `mcp` 2.0.0 to PyPI, which removes the server API the bridge is built on. `clauder-mcp` >= 0.6.1 pins `mcp<2`. If your bridge broke, run `uvx --refresh clauder-mcp`. SDK 2.0 migration (and the new Tasks extension for async tools) is planned.
- **AI-Driven Data Annotation.** Two new MCP tools (`load_annotation_data`, `annotate`) let an agent label a CSV dataset row by row without writing any code. Define annotation fields in a `_schema` column, call `data_annotation_prompt()` to get the protocol, and the agent handles the rest. The original file is never modified and sessions resume automatically if interrupted.
- **Multi-Agent Coordination Protocol.** Built-in protocol for multiple agents sharing one RStudio session. Agents negotiate through a shared message board in the R environment, agree on a task plan, claim tasks before working, and cross-check each other's output. Load it with `multi_agent_prompt()`.
- **`verify_references` tool.** Extracts DOIs from a manuscript's bibliography, queries the CrossRef API for each, and returns metadata (title, authors, year, journal) for comparison against manuscript claims. Non-resolving DOIs, metadata mismatches, and references without DOIs are flagged. Works standalone ("check my references") or as Pass 4 of Reviewer Zero.
- **R Best Practices Protocol.** Built-in statistical analysis protocol covering EDA, assumption checking, model building, diagnostics, multiple-corrections, and reporting. Load it with `r_best_practices_prompt()` or tell the agent to read it.
- **Reviewer Zero: Automated Academic Audits.** Now a 4-pass protocol for AI-driven manuscript verification. The agent extracts every statistical and methodological claim, verifies its extraction, recomputes values against the author's R code, and checks references via CrossRef. Methodological claims (e.g., "zero variance made testing impossible") are tested directly rather than accepted at face value. Run `reviewer_zero_prompt()` to get the full protocol.
- **`clean_error_log` tool.** Point the agent at a session log and it will parse every code block, find errors, check whether a fix follows each one, then strip the error blocks and any duplicate code that preceded them. The result is a clean log with only the working code. Accepts an optional `output_path` to write to a separate file instead of overwriting the original.
- **Persistent server across UI restarts.** Closing the Shiny addin (console stop or Done button) no longer kills the MCP server. Re-running `claudeAddin()` reconnects to the still-running server with the correct port, session name, and execution count. Only clicking "Stop Server" in the UI actually stops the server.
- **Descriptive log filenames.** Log files now include the session name, port, and timestamp: `clauder_default_8787_20260301_143022.R`. A new log file is created each time you click Start Server. All subsequent code execution appends to that file.
- **Viewer content capture & `insert_text` tool.** Two new tools: `get_viewer_content` reads HTML from interactive widgets (plotly, DT, leaflet) with pagination so agents can inspect htmlwidget output without blowing up context. `insert_text` inserts text at the cursor position or a specific line/column in the active document. During agent execution, htmlwidgets open in the browser instead of stealing the Shiny addin's viewer pane.
- **Multi-session routing fix.** Agents now prefer the session named "default" when multiple sessions are active, preventing misrouting caused by non-deterministic discovery order. Once bound, agents stay sticky to their session. Non-default agents should call `connect_session` to target a specific session.
- **Reproducibility metadata in logs.** When logging is enabled, each new session log starts with a header containing the date, working directory, and full `sessionInfo()` output (R version, platform, attached packages). Anyone who receives the log can see exactly what environment the code ran in.
- **Export clean script.** Click "Export Clean Script" in the Shiny addin to strip all timestamps, agent labels, and log headers from a session log, producing a runnable `.R` file with just the code. Error blocks are preserved as comments. Also available programmatically via `export_log_as_script()`.
- **PyPI package (`clauder-mcp`).** The Python MCP bridge is now available as a standalone package on PyPI. Run it with `uvx clauder-mcp` for zero-config setup with no Python path or pip install needed. The installers (`install_cli()` and `install_clauder()`) default to uvx, with a `use_uvx = FALSE` fallback for legacy setups.
- **`read_file` tool.** Agents can now read any text file from disk (.R, .qmd, .csv, .log, etc.) without it being open in RStudio. Enables session continuity workflows: point an agent at a previous log file and tell it to pick up where the last session left off.
- **Codex CLI support.** `install_cli(tools = "codex")` generates the setup command for OpenAI Codex. Codex joins Claude Code and Gemini as a supported CLI agent.
- **Multi-agent orchestration.** Run multiple AI agents on the same R session or spread them across separate RStudio windows. Each agent gets a unique ID on startup. Console output, log files, and execution history are all attributed per agent, so you always know who did what. On its very first tool call, each agent receives a context briefing with its own ID, any other agents active on the session, and the log file path, giving it full awareness of the shared environment without any manual setup. Agents can call `get_session_history` to review what other agents have done, or read the shared log file directly. The Shiny viewer tracks connected agents in real-time.
- **Session discovery.** Each RStudio session writes a discovery file to `~/.claude_r_sessions/` on startup. AI agents find sessions automatically with no hardcoded ports. Name your sessions (e.g. "analysis", "modeling") and run them on different ports. When multiple sessions exist, agents automatically route to the session named "default". Non-default agents should call `connect_session` to bind to their target session. Single-session setups work with zero config.
- **Redesigned Shiny viewer.** Cleaner UI with grouped panels for Session, Agents, Logging, and Advanced settings. Shows connected agents and execution count in real-time. Click the `?` button for a built-in guide on multi-session setup and agent identity.
- **Non-blocking async execution.** `execute_r_async` now runs long-running code in a separate R process via `callr`, keeping the main session fully responsive. Other agents can continue working while a job runs. The agent writes self-contained code (explicitly saving/loading data via `saveRDS`), submits it, and collects the result with `get_async_result`. No environment copying and no memory doubling, only the data the job needs gets serialized.
- **Stale plot detection.** Fixed a bug where the last generated plot image would persist and re-appear on every subsequent `execute_r` call, even when no new plot was created.
- **Reduced plot token usage.** Plot capture now uses smaller dimensions (600x400, dpi 100) to reduce base64 image size and avoid token overflow errors.
- **MCP tool annotations.** All tools now include `readOnlyHint`, `destructiveHint`, and `idempotentHint` annotations per the current MCP spec.
- **Hardened string escaping.** `escape_r_string` now handles backticks, carriage returns, tabs, and null bytes. Applied to task tool inputs to prevent injection.
- **Fixed `install_cli()` command syntax.** Updated to use `--transport stdio` flag and `--` separator for current Claude Code CLI. Now removes stale MCP registrations before adding fresh ones, preventing issues when upgrading R versions.

</details>

## Table of Contents

- [Quick Start](#quick-start)
- [Features](#features)
- [Python Sessions and Positron](#python-sessions-and-positron)
- [Terminal R and Clusters](#terminal-r-and-clusters)
- [How It Works](#how-it-works)
- [Reviewer Zero](#reviewer-zero-automated-academic-audits)
- [R Best Practices Protocol](#r-best-practices-protocol)
- [Multi-Agent Coordination Protocol](#multi-agent-coordination-protocol)
- [AI-Driven Data Annotation](#ai-driven-data-annotation)
- [Systematic Review Screening](#systematic-review-screening)
- [Grant Panel Mode](#grant-panel-mode)
- [Response to Reviewers](#response-to-reviewers)
- [CLI Integration](#cli-integration)
- [Security Model](#security-model)
- [Installation](#installation)
- [Usage](#usage)
- [Logging Options](#logging-options)
- [Example Interactions](#example-interactions)
- [Important Notes](#important-notes)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [License](#license)
- [Contributing](#contributing)

## Features

ClaudeR empowers your AI assistant with a suite of tools to interact with your R environment:

- **`execute_r`**: Execute R code and return the output.
- **`execute_r_with_plot`**: Execute R code that generates a plot that the model can see.
- **`execute_r_async`**: Execute long-running R code asynchronously (>25 seconds). Returns a job ID for polling.
- **`get_async_result`**: Wait for an async job and return its result the moment it finishes (up to `wait_s` seconds, default and maximum 50, since apps give up on a tool call after about a minute). Call again to keep waiting. `wait_s = 0` just checks.
- **`list_sessions`**: List all active RStudio sessions the agent can connect to.
- **`connect_session`**: Connect to a specific RStudio session by name for multi-session workflows.
- **`get_session_history`**: View execution history filtered by agent ID.
- **`read_file`**: Read any file from disk (.R, .qmd, .csv, .log, etc.) without needing it open in RStudio. Manuscripts are handled transparently: `.docx` and `.pdf` are extracted as structured text with headings marked and table cells kept separated. Supports `start_line`/`end_line` pagination for large files.
- **`check_cross_references`**: Deterministic internal-reference integrity: flags dangling mentions ("see Table 4" with no Table 4) and tables/figures never referenced in the text.
- **`annotate_manuscript`** (R function, used by the audit protocols): writes findings into a copy of a `.docx` as native, anchored Word comments, so authors can accept/dismiss the audit inside Word.
- **`reconcile_values`**: The audit backbone. Extracts every numeric value from a manuscript and reconciles each against the numbers your code actually produced (logs, outputs, tables), respecting displayed precision, commas, percents, and scientific notation. A threshold such as `p < .001` is never accepted on its own: it is listed for a check against the test it belongs to. Returns a per-value registry so nothing can be silently skipped.
- **`get_active_document`**: Read the focused editor buffer. Returns the content, the file path, and whether the buffer has unsaved changes, so buffer state and disk state are never confused.
- **`get_r_info`**: Get information about the R environment.
- **`modify_code_section`**: Regex find-and-replace in an editor document. Handles multi-line patterns, allows the replacement to change the line count, preserves literal backslashes, saves to disk by default, and accepts a `path` to target a specific file.
- **`insert_text`**: Insert text at the cursor or a specific line/column. Saves to disk by default; accepts a `path` to target a specific file.
- **`suggest_edit`**: Propose an edit for the user to approve instead of applying it. Uses `rstudioapi::showEditSuggestion()` when available, otherwise stages the change in the editor unsaved so the user accepts by saving or rejects with undo.
- **`get_viewer_content`**: Read HTML content from the viewer pane (plotly, DT, leaflet widgets) with pagination support.
- **`clean_error_log`**: Clean a session log by removing error blocks and their duplicate predecessors, leaving only working code and the fixes that followed.
- **`search_project_code`**: Search for a regex pattern across project source files (.R, .Rmd, .qmd). Returns file, line number, and snippet.
- **`probe_scripts`**: Source R scripts in a clean background session and report what objects are created (names, classes, dimensions) without affecting your main session.
- **`verify_references`**: Verify academic references: DOIs are checked against CrossRef (with retraction/correction flags from Crossref update notices), arXiv IDs are resolved with a published-version check, and DOI-less entries get bibliographic matching with candidate DOIs.
- **`search_citations`**: Search the OpenAlex scholarly index for the correct reference for a claim (title, authors, year, venue, DOI, citation count) instead of citing from memory.
- **`get_bibtex`**: Fetch the canonical BibTeX entry for a DOI via doi.org content negotiation.
- **`generate_notebook`**: Turn a session log into a narrated Quarto lab notebook. Rendering re-runs the code so outputs and plots regenerate.
- **`generate_codebook`**: Scan a project and emit the codebook OSF and journals require: versioned package list, script inventory, per-variable summaries (class, n, missingness), and outputs produced.
- **`screening_report`**: Summarize systematic-review screening passes. Computes agreement and Cohen's kappa between two model screeners, the PRISMA flow counts, and the conflict set a human must adjudicate.
- **`send_message` / `check_messages` / `wait_for_message` / `coordination_roster`**: Typed multi-agent messaging on an append-only shared log. `wait_for_message` blocks until a matching event arrives (rendezvous without polling), and everything works even while the R session is busy executing another agent's code.
- **`wake_on_message`**: Gives an idle agent a command to run in the background that finishes when a message for it arrives, so its app wakes it. No timers, no repeated checking. Works in any app that tells the agent when a background command finishes, including Claude Code and Antigravity.
- **`checkpoint_session`**: Snapshot the R global environment to disk before risky operations. Checkpoints survive R restarts.
- **`restore_session`**: Roll the environment back to a checkpoint. The current state is saved first, so a restore is itself undoable. Also callable from the console (`ClaudeR::restore_session()`) when you need to recover from an agent mistake yourself.
- **`list_checkpoints`**: List saved checkpoints for the current session.
- **`create_task_list`**: Generate a task list based on your prompt to prevent omissions in long-context tasks.
- **`update_task_status`**: Track progress for each task in the generated list.

With these tools, you can:

- **Direct Code Execution**: The AI can write, execute, and install packages in your active RStudio session.
- **Feedback & Assistance**: Get explanations of your R scripts or request edits at specific lines.
- **Visualization**: The AI can generate, view, and refine plots and visualizations.
- **Data Analysis**: Let the AI analyze your datasets and iteratively provide insights.
- **Multi-Agent Workflows**: Run Claude Desktop, Claude Code, Codex, and Antigravity on the same R session simultaneously. Each agent is uniquely identified, and they can see each other's work through shared history and log files.
- **Long-Running Analysis**: Async execution handles model fitting, simulations, and large data processing without timing out.
- **Code Logging**: Save all code executed by the AI to log files for future reference. Every entry is tagged with the agent that ran it.
- **Console Printing**: Print the AI's code to the console before execution.
- **Environment Integration**: The AI can access variables and functions in your R environment.
- **Dynamic Summaries**: Summaries can dynamically pull results from objects and data frames to safeguard against hallucinations.
- **Quarto Renders**: The AI can create and render Quarto presentations. For best results, ask for a .qmd file and for it to be rendered in HTML when it's finished.
- **Reviewer Zero**: A built-in protocol for automated academic auditing. The AI reads a manuscript block-by-block, extracts every statistical claim into a registry, verifies its extraction, then recomputes each claim against the author's R code. Run `reviewer_zero_prompt()` for the full protocol. See the [Reviewer Zero](#reviewer-zero-automated-academic-audits) section below.

## Reviewer Zero: Automated Academic Audits

ClaudeR includes a built-in protocol for AI-driven technical review of academic manuscripts. The AI acts as "Reviewer Zero": systematically verifying that every p-value, coefficient, and confidence interval in your paper matches the code that produced it.

**How it works (core protocol):**
1. **Extract**: The AI reads your manuscript block-by-block with paginated `read_file` (`.docx` and `.pdf` are extracted with structure preserved, including table cells), pulling every quantitative and methodological claim into a structured registry (a data.frame visible in your RStudio Environment pane). Audit-clean print options are set first, so console output can never truncate the precision being checked.
2. **Verify**: The AI re-reads the source lines for each claim to confirm it didn't misread values. No code runs until every claim is verified.
3. **Reconcile & Recompute**: The backbone is the value sweep: `reconcile_values` enumerates *every* numeric value in the manuscript and supplement and reconciles each against the corpus of numbers your code actually produced, at the document's displayed precision. Every unmatched value must be recomputed or explained, and every threshold such as `p < .001` confirmed against its test, before the audit may proceed: completeness by construction, not by diligence. Claim-level recomputation then runs against clean-room script outputs (`probe_scripts` with output capture), so a stale object in your session can never make a check agree spuriously. Methodological claims (e.g., "zero variance made testing impossible") are tested directly rather than accepted at face value.
4. **References**: `verify_references` checks every DOI against CrossRef and flags metadata mismatches, non-resolving DOIs, and **retracted or corrected papers**. arXiv preprints are resolved and matched against published versions. DOI-less references get bibliographic matching. In-text citations are cross-checked against the bibliography.

**Optional extensions**, composable via arguments (examples below): a preregistration deviation audit (`prereg_path`), a specification-curve robustness check (`robustness`), write-back of every finding as Word comments (`writeback`), and **Referee Mode** (`referee`, or standalone `referee_prompt()`), a substantive review of the reasoning itself: argument logic, methods, internal consistency, evidence presentation, and framing, run by parallel reviewer subagents with configurable model tiers, adversarial stances, and cross-vendor dispatch, with a deterministic `check_cross_references` pass and delivery as anchored Word comments.

**To get started:**
```r
# Print the full protocol prompt to give to your AI agent
reviewer_zero_prompt()

# Optional Pass 5: audit the analysis against your preregistration.
# Produces a deviation report (followed / disclosed deviation /
# undisclosed deviation / not executed) plus a list of exploratory
# analyses that are not labelled as such.
reviewer_zero_prompt(prereg_path = "prereg.docx")

# Optional Pass 6: specification-curve robustness check. The agent
# enumerates defensible alternative analysis choices for the primary
# claims, runs the grid in background jobs, and reports a sensitivity
# table plus a specification curve.
reviewer_zero_prompt(robustness = TRUE)

# Optional write-back: every flagged claim becomes a native Word comment
# in a copy of the manuscript, so you can accept/dismiss findings in Word.
reviewer_zero_prompt(writeback = TRUE)

# All extensions together
reviewer_zero_prompt(prereg_path = "prereg.docx", robustness = TRUE, writeback = TRUE)

# Referee Mode, configured. Quick-and-dirty pass on a fast model tier:
referee_prompt(model = "haiku")

# Submission-grade: strongest tier, adversarial reviewer pairs per lens
# (prosecutor + verifier), and lenses dispatched across model vendors
# (codex/agy/qwen) so same-model blind spots can't hide the same flaw twice:
referee_prompt(model = "opus", reviewers_per_lens = 2, cross_vendor = TRUE)

# Mix tiers per lens: deep model where the reasoning is hard, fast elsewhere
referee_prompt(model = c(logic = "opus", methods = "opus", consistency = "haiku"))
```

The protocol works with `.docx`, `.pdf`, `.qmd`, `.Rmd`, `.tex`, or plain text manuscripts and supports multi-script R projects.

## R Best Practices Protocol

ClaudeR comes with a built-in statistical analysis protocol inspired by the modeling workflows I learned from my statistics courses and refined through oof moments from using AI agents in real statistical work. The goal is to steer models with natural language to reproducible, theory-driven analysis which covers EDA, assumption checking, model building, diagnostics, multiple-corrections, and reporting.

```r
# Print the full protocol to give to your AI agent
r_best_practices_prompt()
```

You can also just tell the agent to run `ClaudeR::r_best_practices_prompt()` and it will read the protocol itself.

## Multi-Agent Coordination Protocol

When two or more agents share the same RStudio session, they need a way to divide work without stepping on each other. Coordination v2 runs on a typed, append-only event log on disk, shared by the R session and every agent's bridge: typed signals instead of prose conventions, per-agent read cursors (so no agent can clobber another's state), `to:` addressing with reply threading, lease-based task claims, a latest-wins fact store for shared state, presence stamped by every write, and `wait_for_message` so an agent can block until its partner's signal arrives instead of polling. The log survives R restarts.

**Being woken instead of checking.** An idle agent doesn't need a timer. It calls `wake_on_message` once and runs the command it gets back as a background command. In Claude Code that means the Bash tool with `run_in_background`. In Antigravity, the command carries on in the background by itself. The command finishes the moment a message for that agent lands, and the app wakes the agent, which reads with `check_messages` and starts the command again. MCP itself has no way for a tool server to wake a model, which is why this goes through the app's own background commands.

The board belongs to the session name, so a session that reuses a name picks up its old messages, and an agent new to the board reads all of them on its first check. To start clean, tick **Fresh start on restart** in the addin, or run `start_server("name", fresh_start = TRUE)`. The old board moves to an `archive` folder inside `~/.clauder_coord/<session name>` and is never deleted. A name nobody has used starts empty anyway. The archive is still a file on your computer, so an agent that runs R code can read it if it goes looking.

The centerpiece is the **consensus gate**: when an agent proposes a plan with `propose_plan()`, every code-execution response in the session carries a banner demanding explicit agreement until every agent has run `confirm_agreement()` with a required sentence, verbatim. Agents cannot talk past each other into conflicting work: the plan is only marked approved when all parties have confirmed they read each other's position and agree.

```r
# Print the full protocol to give to your AI agents
multi_agent_prompt()
```

You can also just tell the agents to run `ClaudeR::multi_agent_prompt()` and they will read the protocol themselves.

## AI-Driven Data Annotation

ClaudeR includes a purpose-built annotation workflow for labelling CSV datasets with an AI agent. The agent works through the dataset row by row using two dedicated MCP tools, with no code required on the agent's end.

**CSV format:** add a `_schema` column to your file and define the annotation fields in the first row using a simple type syntax:

```
text,label,confidence,_schema
"Some text","","","label:choice[positive,negative,neutral];confidence:float[0,1]"
"More text","","",""
```

Supported types: `choice[a,b,c]`, `float[min,max]`, `int[min,max]`, `bool`, `text`

**Running an annotation session:**

```r
# Print the full protocol to give to your agent
data_annotation_prompt()
```

Or tell the agent to run `ClaudeR::data_annotation_prompt()` and it will read the protocol itself. The agent then calls `load_annotation_data` to start and `annotate` to label each row. The original file is never modified, and sessions are automatically resumable if interrupted.

**Running it in the background:** for a bigger file, `run_annotation_job` labels every row in the background, each in a fresh call to claude, codex, agy, qwen or a local ollama model that sees only that row.

- Each Claude call starts in an empty folder with no tools, MCP servers, hooks, CLAUDE.md or slash commands, so nothing but the row reaches the model. Claude Code still lists your installed plugins, but they have nothing to run through. Codex calls also start in an empty folder.
- Claude Code's own system prompt is left out too. That's the long block of built-in instructions Claude Code gives the model before anything you type: that it's a command-line coding assistant, how to use Bash and the file tools, how to format replies for a terminal, git habits, when to ask permission, and so on. A labeller has no tools, files or terminal for any of it to apply to, and it can colour the answers, so each call gets an empty system prompt (or just your `instructions`). Pass `keep_claude_code_prompt = true` to keep it, for example to match a run made before clauder-mcp 0.16.5. A Claude Code without the `--system-prompt` option keeps it either way; the first line of the raw replies file says which happened.
- `instructions` takes your task instructions or codebook once and gives them to every call ahead of the rows, so you don't have to copy them into a column on every row. Claude gets them as the system prompt (the whole of it, unless you keep Claude Code's own), which stays the same from call to call and can be reused between calls. They're recorded at the top of the raw replies file.
- Labels go to `{name}_annotating.csv`, and every reply is kept word for word in `{name}_annotating_raw.jsonl`, so you can check what the model actually said.
- A reply that isn't valid JSON or doesn't fit the schema is asked again, up to three times.
- If you hit your plan's usage limit, the job stops with every saved row kept. Run it again later and it picks up where it stopped.
- `no_api_key = true` removes API keys from each call (for Claude, every `ANTHROPIC_*` variable, so a custom base URL can't route the call to a key either), so the CLI uses your subscription login and never bills a key. Leave it off if an API key is how you sign in.
- `batch_size` sends several rows per call for very large jobs. The default is 1, which keeps one row from influencing another. Raise it only when speed matters more than that.

Check on a job with `get_annotation_job_status`, or stop it with `cancel_annotation_job`.

## Systematic Review Screening

Title and abstract screening is the slowest part of a systematic review. Two humans normally read every record. ClaudeR replaces the bulk reading with two independent AI screeners and leaves the human only the disagreements.

The workflow: export your deduplicated database search to a CSV, add your inclusion and exclusion criteria as a `_schema` column, and run `run_annotation_job` twice with two different model families (for example Claude and a free local ollama model). Then:

```r
# Agreement, Cohen's kappa, PRISMA counts, and the conflict set
screening_report("pass_claude_annotating.csv", "pass_qwen_annotating.csv")
```

The report gives you percent agreement, Cohen's kappa between the screeners, the PRISMA flow numbers, and a `screening_conflicts` data frame holding only the records the two models disagreed on. You adjudicate those, typically a small fraction of the total. Every decision carries a reason, so the audit trail answers "why was this record excluded" with one filter. Print the full protocol with `screening_prompt()`.

## Grant Panel Mode

A mock study section for your grant before the real one meets. One reviewer subagent per criterion, honest scores, and every weakness anchored to a quote from your proposal.

```r
grant_panel_prompt(rubric = "nih")   # Significance, Investigators, Innovation,
                                     # Approach, Environment, scored 1 to 9
grant_panel_prompt(rubric = "nsf")   # Intellectual Merit and Broader Impacts
```

The chair synthesis ends with the part that matters: a ranked list of concrete revisions that would move your score, each phrased as something you can do this week. Findings can be written into a copy of the proposal as Word comments.

## Response to Reviewers

The revise-and-resubmit workflow, compressed. Give the agent the decision letter and your manuscript, and run `reviewer_response_prompt()`. The agent parses the letter into individual reviewer points, locates each point in your manuscript, and drafts a point-by-point response. Where a reviewer asks a data question, the agent reruns the analysis in your live session, so the answer contains real computed numbers rather than recalled ones. A gate blocks completion until every point has a drafted response.

The deliverables: a formatted response letter via `export_response_letter()` (markdown, plus .docx when pandoc is installed), and your manuscript annotated with a Word comment at each spot that needs an edit, tagged with the reviewer point it answers.

## Python Sessions and Positron

ClaudeR also connects an agent to a live **Python** session, and both halves work in
[Positron](https://positron.posit.co) as well as RStudio.

```python
import clauder
clauder.start()
```

The agent then executes code in that session, where your loaded dataframes and fitted
models already are, and sees the figures it draws. Run it in Positron, Jupyter, VS Code,
or a bare REPL. Sessions announce themselves the same way R ones do, so `list_sessions`
shows both and the agent connects to either by name:

```
Active sessions (2):
  analysis [python] — port 8790, pid 8088, started 2026-09-09T10:50:09
  modelling [r] — port 8787, pid 84615, started 2026-09-09T09:12:44
```

Start it once per session, the same as `claudeAddin()` in R. If the port is busy it moves
to the next free one and tells you which it took.

Every session needs its own name, because that is how the agent tells them apart.
`clauder.start()` uses the name `default`, which is also what the R addin fills in for
you. With an R session already running under that name, Python stops with

```
RuntimeError: Session name 'default' is already owned by a live or unknown process
```

Give the Python session a name of its own, and tell the agent to connect to that name:

```python
clauder.start(session_name = "analysis")
```

If you would rather not type it each time, run it from an IPython startup file:

```python
# ~/.ipython/profile_default/startup/50-clauder.py
import clauder
clauder.start(quiet=True)
```

That opens a server in every Python session you start, including ones you did not intend
to expose to an agent, so it is off by default and worth thinking about before enabling.

### What works where

A Python session gets the live environment. It does not get the editor or the audit
tooling, because those drive the IDE through `rstudioapi`, which has no Python equivalent.

| | R | Python |
|---|---|---|
| Execute code in your live session | yes | yes |
| Plots returned to the agent, and in your plot pane | yes | yes |
| Per-agent log of every line executed | yes | yes |
| Multi-agent coordination and the consensus gate | yes | yes |
| Read and edit your open editor buffer | yes | no |
| Approve-before-apply edits (`suggest_edit`) | yes | no |
| Checkpoint and roll back the environment | yes | no |
| Reviewer Zero and the audit tools | yes | no |

R in a plain terminal, started with `start_server()`, has everything in the R column
except the two editor rows. See [Terminal R and Clusters](#terminal-r-and-clusters).

So "load this file, fit the model, plot the residuals" works in Python. "Look at the file
I have open and fix that function" is R only. An agent can still read and write those
files with its own file tools, it just cannot go through your editor buffer.

### Positron notes

R in Positron needs nothing special. Positron ships an `rstudioapi` compatibility layer,
so the editor tools work there, with one difference: `suggest_edit` stages the change
unsaved rather than using `showEditSuggestion()`, which Positron does not implement. You
accept by saving or reject with undo.

## Terminal R and Clusters

You don't need RStudio. `start_server()` does what the addin's **Start Server** button does, from any R console:

```r
library(ClaudeR)
start_server("analysis")
```

At an R prompt it returns straight away and the prompt stays yours. Agents are served whenever R is idle, and whatever they create is there for you to use. If your own code is running when an agent's request arrives, the request waits and runs the moment your code finishes. `stop_server()` stops it.

For a session you leave alone, such as a tmux pane or a batch job on a cluster, run it from `Rscript`. There it serves until interrupted:

```bash
Rscript -e 'ClaudeR::start_server("fit", port = 8790)'
```

What differs from RStudio:

- **No editor tools.** Reading and editing the open document needs an editor, so those four tools are left out of what the agent is offered. Everything else works: code, plots, checkpoints, logging, coordination, background jobs and the audit tools.
- **Plots without a screen.** With no display, R's default graphics device is a PDF file, which the agent could never see. While the server runs, `start_server()` swaps in a hidden image device, so plots reach the agent the way they do from the Plots pane. If R does have a screen (terminal R on your laptop), plots open in a window as usual and the agent sees those.
- **The bridge runs on the same machine as R.** It finds sessions through files in your home folder and talks to `127.0.0.1`, so run your AI tool on the machine R is on.

`start_server()` also works inside RStudio and Positron, as an alternative to the addin window that leaves the console free. Running `claudeAddin()` later opens the window on the server that is already running.

## How It Works

ClaudeR uses the **Model Context Protocol (MCP)** to create a bidirectional connection between an AI assistant and your RStudio environment. MCP is an open protocol from Anthropic that allows the AI to safely interact with local tools and data.

Here's the workflow:
1.  The Python MCP server acts as a bridge.
2.  The AI sends a code execution request to the MCP server.
3.  The server forwards the request to the R add-in running in RStudio.
4.  The code executes in your R session, and the results are sent back to the AI.

This architecture ensures that the AI can only perform approved operations through well-defined interfaces, keeping you in complete control of your R environment.

## CLI Integration

ClaudeR supports command-line interface (CLI) agents: the **Claude Code CLI**, the **OpenAI Codex CLI**, the **Qwen Code CLI**, and the **Google Antigravity CLI** (`agy`). The Google Gemini CLI shut down on June 18, 2026, and `agy` replaced it. This is ideal for developers who prefer a terminal-based workflow, allowing you to interact with your AI assistant directly from the command line while maintaining a live connection to your RStudio session.

## Security Model

ClaudeR is a **supervised power tool**. The agent executes R code in your live RStudio session, the same session where your data and variables live. You should review what it does, just as you would review a colleague's code before running it.

### Server authentication

Binding to `127.0.0.1` is **not** a security boundary. Any other process on your machine can post code to the port, and so can any webpage you visit, via a cross-origin POST that browsers send without a CORS preflight. Either one is arbitrary code execution in your R session. ClaudeR has two defences:

- **Origin block (always on).** Any request carrying an `Origin` header is rejected with a 403. Only browsers set `Origin`, and the MCP bridge never does, so this closes the drive-by-webpage vector with no configuration and no compatibility cost.
- **Session token (opt-in).** On **Start Server**, ClaudeR mints a random token and writes it to the discovery file (mode `0600`, readable only by you). The bridge reads it and echoes it back as `X-Clauder-Token`. Tick **Require auth token** under *Advanced* to reject every request that lacks it. This closes the local-process vector too.

The token is **off by default** because enforcing it rejects any bridge older than `clauder-mcp` 0.6.0, which would break existing installs on upgrade. To turn it on:

```bash
uvx --refresh clauder-mcp    # get a bridge that sends the token
```

Then tick **Require auth token** in the addin's Advanced panel and restart the server. Until you do, the addin prints a one-time console notice when a token-less bridge connects.

### Guardrails (not a sandbox)

`validate_code_security()` rejects the obvious footguns: `system()`, `system2()`, `shell()`, `rstudioapi::terminal`, and recursive/wildcard deletes. Treat this as a **seatbelt, not a sandbox**. It is a regex blocklist and it is trivially bypassable by design (`get("system")(...)`, `do.call`, `eval(parse(...))`, and so on). It is there to catch careless generation, not a determined agent. The agent's job is to run arbitrary R, so there is no version of this that is airtight.

### What ClaudeR does NOT restrict

The agent can read any file you can read, install packages, overwrite objects in your environment, make network calls, and consume compute. These are necessary for it to be useful. So:

- **Use logging** (enabled by default) for a full record of every line executed and which agent ran it.
- **Work in a project directory** to limit what the agent sees by default.
- **Review before trusting**: especially for Reviewer Zero audits, treat the output as a draft that you verify.

### Prompt injection: read this before auditing someone else's manuscript

ClaudeR deliberately combines three things: an agent that can **execute arbitrary R**, tools that pull in **untrusted third-party content** (`read_file`, `get_viewer_content`, `verify_references`, `load_annotation_data`), and an R session that can **write files and reach the network**.

That combination means a manuscript, CSV, or HTML widget authored by someone else is untrusted input on a path to code execution. Reviewer Zero's whole premise (point the agent at a paper you did not write) is exactly the risky shape. A document containing text aimed at the *model* rather than the reader can redirect what the agent does.

No filter fixes this, because running code is the feature. Mitigate by treating agent sessions over third-party documents as you would running a stranger's script: do it in a project directory, keep logging on, read the log, and don't leave credentials lying around in the working directory or environment.

> Restrictions apply only to code executed by the AI. Your manually executed R code is unaffected.

## Installation

### Step 1: Install ClaudeR from GitHub

Run this command in your RStudio console:

```R
if (!require("devtools")) install.packages("devtools")
devtools::install_github("IMNMV/ClaudeR")
```

### Step 2: Run the Correct Installer

Choose the option that matches your workflow.

#### Option A: For Desktop Apps (Claude Desktop / Cursor)

This function configures the MCP config file automatically for desktop applications. By default it uses `uvx` to run the `clauder-mcp` PyPI package, which handles all Python dependencies automatically.

```R
# Load the package
library(ClaudeR)

# Run the installer for Claude Desktop
install_clauder()

# Optional: For Cursor users
# install_clauder(for_cursor = TRUE)
```

For users who cannot use `uvx` (e.g. restricted environments), fall back to the legacy Python path method:

```R
library(ClaudeR)
install_clauder(use_uvx = FALSE, python_path = "/path/to/your/python")
```

#### Option B: For CLI Tools (Claude Code / Codex / Qwen / Antigravity)

This non-interactive function generates the exact command or JSON configuration needed for your CLI tool.

```R
library(ClaudeR)

# For Claude Code CLI
install_cli(tools = "claude")

# For OpenAI Codex CLI
install_cli(tools = "codex")

# For Qwen Code CLI
install_cli(tools = "qwen")

# For Google Antigravity CLI (agy, Gemini CLI's replacement)
install_cli(tools = "agy")
```

For users who cannot use `uvx`, fall back to the legacy Python path method:

```R
install_cli(tools = "claude", use_uvx = FALSE, python_path = "/path/to/my/python")
```

After running the function, you must **manually apply the configuration**:
- **For Claude / Codex / Qwen**: Copy the command printed in the R console and run it in your terminal.
- **For Antigravity (agy)**: Copy the generated JSON into `~/.gemini/config/mcp_config.json` (global) or `.agents/mcp_config.json` (per-workspace).

After setup, **quit and restart** any active Desktop Apps or terminal sessions for the new settings to load.

> **Note**: If you upgrade R versions, re-run `install_cli()` or `install_clauder()` to update the MCP server path. The CLI installer automatically removes stale registrations before adding fresh ones.

## Usage

### Part 1: In RStudio

For **all** workflows, you must first start the ClaudeR server. Without RStudio, run `start_server()` from any R console instead (see [Terminal R and Clusters](#terminal-r-and-clusters)).

```r
library(ClaudeR)
claudeAddin()
```

The ClaudeR add-in will appear in your RStudio Viewer pane. Click **"Start Server"**. Keep this window active while using your preferred tool.

![ClaudeR Addin Interface](assets/shiny_ui.png)

### Part 2: In Your AI Tool

- **For Desktop Apps**: Open the Claude Desktop App or Cursor and begin your session.
- **For CLI Tools**: Open your terminal and use the `claude`, `codex`, `qwen` or `agy` commands to start interacting with your AI assistant.

> Note: You can regain console/active document control by clicking the stop button in the RStudio console. This closes the Shiny UI but the MCP server keeps running in the background and your AI agents stay connected. Re-run `claudeAddin()` to bring the viewer pane back with the same server state (port, session name, execution count). To fully stop the server, click **"Stop Server"** in the UI before closing.

## Logging Options

- **Print Code to Console**: See the AI's code in your R console before it runs. The code will be preceded by the header: `### LLM [agent-id] executing the following code ###`.
- **Log Code to File**: Save all executed code to a log file. Each entry is tagged with the agent ID that executed it, so you can trace which AI agent ran what.
- **Custom Log Path**: Specify a custom location for log files.
- **Descriptive Filenames**: Log files are named `clauder_<session>_<port>_<timestamp>.R` (e.g., `clauder_default_8787_20260301_143022.R`) so you can tell at a glance which session produced which log.
- **Reproducibility Header**: Each log starts with a header containing the date, working directory, and full `sessionInfo()` output (R version, platform, attached/loaded packages). This makes logs self-documenting for reproducibility.
- **Export Clean Script**: Click "Export Clean Script" in the logging panel to produce a runnable `.R` file stripped of all timestamps and log headers. Error blocks are kept as comments so you can see what went wrong. Also callable from the console with `export_log_as_script()`.

A new log file is created each time you click **Start Server**. All code executed by agents appends to that file until you stop and start the server again.

## Example Interactions

- "I have a dataset named `data` in my environment. Perform exploratory data analysis on it."
- "Load the `mtcars` dataset and create a scatterplot of `mpg` vs. `hp` with a trend line."
- "Fit a linear model to predict `mpg` based on `wt` and `hp`."
- "Generate a correlation matrix for the `iris` dataset and visualize it."
- "I have a qmd file active. Please make a nice quarto presentation on gradient descent. The audience is very technical. Make sure it looks smooth. Save the presentation in /Users/nyk/QuartoDocs/"

If you can do it with R, your AI assistant can too.

## Important Notes

- **Session Persistence**: Variables, data, and functions created by the AI remain in your R session.
- **Code Visibility**: By default, the AI's code is printed to your console.
- **Port Configuration**: The default port is `8787`, but you can change it if needed. On **RStudio Server**, 8787 is the IDE's own port, so pick a different one (e.g. 8788).
- **Package Installation**: The AI can install packages. Use clear prompts to guide its behavior.

## Troubleshooting

- **Connection Issues**:
    - Ensure your AI tool is configured correctly.
    - Verify the Python path in your `config` or CLI command.
    - Make sure the server is running in the add-in.
    - Restart RStudio if the port is in use.
- **Python Dependency Issues**:
    - **`could not find function install_clauder`**: Restart your R session (`Session -> Restart R`) and try again.
    - **MCP Server Failed to Start**: If using `uvx`, ensure `uv` is installed (`curl -LsSf https://astral.sh/uv/install.sh | sh`). If using the legacy method, this usually means the wrong Python environment was detected. Re-run the installer with the correct `python_path` or switch to `use_uvx = TRUE`.
- **AI Can't See Results**:
    - Ensure the add-in window is open and the server is running.
- **Plots Not Displaying**:
    - Instruct the AI to wrap plot objects in `print()` (e.g., `print(my_plot)`).
    - Tell the AI to use the `execute_r_with_plot` function.
- **Long-Running Code Timing Out**:
    - Ask the AI to use `execute_r_async` for code that takes longer than 25 seconds.
    - The AI collects the result with `get_async_result`, which waits until the job is done.
    - Async jobs run in a separate R process via `callr` and do **not** have access to your main session's environment. The AI must write self-contained code that uses `saveRDS()` to pass data in and write results out, then loads them back into the main session after the job completes.
- **"Session name 'default' is already owned by a live or unknown process"**:
    - Another session, R or Python, is already running under that name. Each session needs its own. In Python, start with a name, e.g. `clauder.start(session_name = "analysis")`. In R, type a different name in the addin's Session Name box before pressing Start Server.
- **Server Restart Issues**:
    - If you see an "address already in use" error after restarting the server, it's a UI bug. The server is still active. If you encounter connection issues, switch the port number in the Viewer Pane or restart RStudio.
    - If the AI still can't connect, click **"Force Release Port"** under the Advanced section. This force-kills whatever process is holding the port so you can start fresh.
- **Stale MCP Path After R Upgrade**:
    - If tools stop working after upgrading R, re-run `install_cli()` or `install_clauder()` to update the script path.

## Limitations

- Each R session can connect to one Claude Desktop/Cursor app at a time. However, multiple CLI agents (Claude Code, Codex, Qwen, agy) can share the same session alongside a Desktop app. To isolate agents, run separate RStudio windows with different session names and ports.
- You can close the Shiny UI (Stop button in the console) to work alongside the AI. The server keeps running in the background and agents stay connected. Re-run `claudeAddin()` to bring the UI back, or click **Stop Server** in the UI to fully stop it.
- R is single-threaded, but async jobs run in a separate process via `callr` so the main session stays responsive. The background process does not share the main session's environment, so async code must be self-contained.

## Citation

If ClaudeR contributes to published work, a citation is appreciated:

```r
citation("ClaudeR")
```

```
Vitali, N. (2026). ClaudeR: Connect live RStudio and Python sessions to AI
agents over MCP. R package version 0.16.9.
https://github.com/IMNMV/ClaudeR
```

GitHub's "Cite this repository" button in the sidebar produces the same thing
from `CITATION.cff`.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
