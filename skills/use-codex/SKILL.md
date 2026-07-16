---
name: use-codex
description: Delegate work to Codex (gpt-5.5/5.6 via the Codex CLI) — implementation against a spec, refactors, bug fixes with a repro, test authoring, CI fixes, bulk investigation, data analysis, computer use. Use when the orchestrating model routes heavy work off the main loop, or when the user says "use codex", "ask codex", "have codex do/check it". Not for user-invoked rescue/review flows (/codex:rescue, /codex:review own those).
---

# Use Codex

Codex is the endurance executor: large limits, strong tool loops,
moderate taste. It implements, explores, and verifies; the caller keeps
judgment. `~/.codex/config.toml` sets the default model and effort; a run with no
`--model` flag uses it, so when reporting which model did the work,
verify against the config or the session log, never from memory.
Override with `--model` only when the operator asks.

## Route to Codex

- Implementation from a frozen spec; refactors; mechanical migrations.
- Bug fixes with a known repro; test authoring; coverage gaps; CI
  fixes; dependency bumps; scripts and tooling.
- Bulk codebase exploration, log pulls, and data analysis (reading over
  reasoning) — read-only sandbox.
- Computer use beyond Chrome (desktop apps, simulators, native
  verification).

## The caller keeps

- Design, architecture, naming, UX judgment; specs where writing the
  spec is the work.
- Tiny edits (<20 lines, single obvious change).
- Work needing the session's tools (MCP, secrets, devstack, db).
- Destructive or irreversible operations, releases, GitHub mutations.
- Review of Codex output — never delegated. Treat the report as
  evidence, not authority: read the diff, run or inspect the proof.

## Invocation

Prompt via tempfile, report to a file, stderr captured to a file. Read
the report; never parse the JSONL stream. Name the report after the
task, not a constant: slugged reports keep parallel runs
collision-free and enable the reuse check — before dispatching, look
for an existing report from the same brief and reuse it unless inputs
changed (one brief re-ran 12x in a day for 55M tokens).

    P=$(mktemp); cat >"$P" <<'EOF'
    <goal, repo + key paths, constraints, non-goals, proof expected, output shape>
    EOF
    command codex exec -s workspace-write -C <repo> -o /tmp/codex-<slug>.md - <"$P" 2>/tmp/codex-<slug>.err

Sandbox ladder (probe-validated 2026-07-11; binds every caller — main
loop on any model, and wrapper subagents alike):
- Always pass an explicit `-s`. An unflagged run inherits the config
  default — currently danger-full-access — and the calling harness's
  permission classifier reads only the command line, so the run gets
  full access unnoticed.
- Writes run `-s workspace-write`. Confirmed working at this rung:
  edits, builds, tests, commits, commits inside git worktrees (the
  sandbox auto-whitelists the worktree's real gitdir), and docker
  socket access (a unix socket). Blocked: every inet socket including
  loopback — if the gate runs a local server, mock, or anything that
  binds or connects to a port, add
  `-c sandbox_workspace_write.network_access=true`.
- Package installs fail at this rung (temp files land outside the
  workspace); the brief redirects them inside, e.g.
  `TMPDIR="$PWD/.tmp" BUN_INSTALL_CACHE_DIR="$PWD/.bun-cache" bun add …`.
- `--yolo` is reserved for computer use (emulators, simulators,
  desktop apps) and for runs the operator has named this session. If
  the harness denies a launch, drop one rung and relaunch — never
  retry verbatim, and never reroute to a Claude worker while codex can
  do the job at lower privilege.

Pin reasoning effort per run (with or without --model) via a config
override; the value needs TOML string quoting:

    --model gpt-5.5 -c 'model_reasoning_effort="xhigh"'

Efforts are per-variant defaults (sol=xhigh, terra=high, luna=medium);
running a model far from its native tier wastes tokens or quality.

Read-only (investigation, analysis, review perspectives):

    command codex exec -s read-only -C <repo> -o /tmp/codex-<slug>.md - <"$P" 2>/tmp/codex-<slug>.err

Iterate on a failed or incomplete attempt instead of re-briefing from
scratch (run from the repo directory, no -C). Resume inherits neither
the original run's --model nor its sandbox, and accepts no -s flag
(usage error, probe-verified) — re-pin the model with --model and the
sandbox as a -c override matching the original run:

    command codex exec resume --last --model gpt-5.5 \
      -c 'sandbox_mode="workspace-write"' \
      -o /tmp/codex-<slug>.md - <"$P2" 2>/tmp/codex-<slug>.err

Two resumes per task is the cap. A third failed iteration is a signal,
not bad luck: if the failure is subtle fidelity (golden surfaces, wire
shapes, silent regressions), escalate to the stronger codex variant
instead of resuming; if the task has drifted, distill what was learned
into a fresh brief and start clean. Every resume re-sends the whole
thread into codex's internal agent fan-out, so a long resume chain
multiplies cost while quality decays (worst observed: 9 resumes
against 8 killed tasks in one session).

## Prompt requirements

Every prompt is self-contained (Codex sees none of the session): goal,
exact repo paths, constraints, non-goals, the exact command that proves
success, and the expected output shape. For write work, include the
acceptance gate to run and the invariants that must not change; instruct
abort-and-report over judgment calls. Before dispatch, walk the gate's
runtime dependencies against the sandbox: temp paths, local
servers/mocks/ports, package fetches.

Never feed codex a session transcript or keep a session alive as a
"context mirror" of the calling session — codex multiplies whatever
context it holds through its own internal agent fan-out (explorer
threads it spawns without being asked; up to 32 observed), and each
spawned agent carries the full history. One transcript-seeded Desktop
session cost 1.57B tokens (66% of a day's spend) this way. Distill
context into the brief file. Resume only to iterate the same task;
once accumulated context dwarfs the task, start fresh with a new
brief. Budget expectations accordingly: even exec runs spawn 3-4
internal agents, so a run's true cost is a multiple of one thread.

## Long and parallel runs

- Runs can exceed Bash's default timeout: pass an explicit timeout, or
  run in the background and poll the report file.
- Parallel Codex writers need separate git worktrees; edits in a shared
  checkout collide.

## Inside workflows and subagents

The Agent/Workflow model parameter takes only Claude models. Spawn a
thin wrapper (model sonnet, effort low) whose prompt writes the codex
prompt, runs `codex exec` via Bash, and returns the report; put a
schema on the wrapper for structured output. The wrapper's command
line follows the sandbox ladder above — explicit `-s`, `--yolo` only
if operator-named — and the full failure contract, not just the happy
path: `test -d "$REPO"` before exec (an unresolved workflow variable
otherwise becomes `-C undefined` and fails silently; this lost 6 of 8
sweeps in one mission), stderr to a file, and the empty-report check
before returning success. Label wrappers with a
`gpt-5.5:` prefix — the UI shows the wrapper's Claude model, so the
label is the only routing signal.

## After the run

Verify before relaying: `git status -sb` and the full diff for write
work, the cited evidence for read work. Separate confirmed findings
from unverified Codex claims.

A backgrounded run is not done until its report is read. Never end a
session with a codex task in flight or a report unread — verify it, or
hand it to the operator explicitly as unfinished.

A run that returns quickly with an empty or missing report file is a
silent no-op — the CLI can exit 0 without the model ever running (29
of 188 runs in one 20h window). Success = the report file exists and
answers the brief; the exit code alone proves nothing.

## When the run fails

The invocation captures stderr to `/tmp/codex-<slug>.err`: on a nonzero
exit or an empty report, read that file first — diagnosis is one read,
never a blind re-run. Known failure: the config names a model the installed
CLI cannot serve (API 400 "requires a newer version of Codex") — retry
with an explicit `--model` the CLI supports and surface the upgrade
decision to the operator. `Operation not permitted` on urlopen/connect
inside a gate is the sandbox denying network (loopback included), not
broken code — relaunch with network_access rather than debugging the
suite. If codex is unavailable entirely, say so and do the work
directly or route to a Claude worker.
