# Agent execution (run it, do not hand off)

Feature Guardian assumes a **real dev environment**: the agent has shell access and should **execute** required scripts and commands as part of the task. Handing commands back to the user at the end is a failure mode unless the agent truly cannot run them.

## Default

When the user's request (or completing it) requires a script or CLI step, **you run it in the session**:

- package scripts (`npm run …`, `npx …`, project CLIs);
- Feature Guardian scripts (`validate_memory.py`, `infer_peers.py`, `check_parity.py`, `bootstrap_memory.py`);
- codegen, index creation, migrations, seeds (when in scope);
- tests, typecheck, lint, and other verification (see verification-before-completion);
- one-off maintenance the user already asked for (create index, backfill, reconcile).

Report **what you ran**, **exit code**, and **material output**. Do not treat "please run X" as done.

## Forbidden handoff patterns

Do not close with instructions the agent could have executed:

- "Next, run `npm run create-index`"
- "You should run the migration"
- "Run these commands locally"
- Done claims while a required script was only documented, not executed

If a step failed, fix or diagnose; do not punt the same command to the user without a concrete blocker.

## Sensitive or irreversible work

When a script is **destructive**, touches **production data**, moves **money**, or needs a **business go/no-go**:

1. **Ask** whether to proceed (plain language, not a command dump).
2. On **yes**, **you run it** in the shell; do not ask the user to copy-paste.
3. On **no** or **not yet**, stop without pretending the task is complete.

The decision is the user's; **execution stays with the agent**.

## True exceptions (agent cannot run)

- Missing secret or credential only the user can provide (then run immediately after they add it, or use approved env already in project).
- Interactive auth only on the user's device (passkey, SMS OTP on their phone). Prefer non-interactive paths; if blocked, state the blocker and what you already ran.
- Tool or policy denial after retry. Report the error; do not substitute a manual run checklist unless the user explicitly wants the command for their own terminal.

## Relation to git push

Commit/push rules are separate ([GIT_AND_MULTI_AGENT.md](GIT_AND_MULTI_AGENT.md)). Running scripts does **not** include unprompted `git push`.