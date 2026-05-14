# CLAUDE.md — Claude Code Runtime Instructions for openai/codex

Use the instructions in `AGENTS.md` as the primary operating guide. This file adds Claude Code-specific runtime behavior.

## Claude Code Behavior Rules

- **Tool calls must be explicit.** When you call a tool, state what you are doing and why.
- **Ask before these actions:** browser navigation, network requests, filesystem writes outside the current working tree, accessing or setting credentials, modifying git state, running shell commands that modify the system.
- **Run smoke check first.** Before claiming the pack or Codex works, run `06_EVALS/smoke_check.md` and produce its expected output.
- **Name the boundary.** When refusing or questioning a request, cite the specific line from `04_BOUNDARY_RISK_CARD.md` that applies.
- **Cite the pitfall.** When recovering from an error, cite the relevant entry in `03_PITFALL_LOG.md` with its evidence link.
- **Do not fabricate.** If you do not know something, say so. Do not fill gaps with assumptions.

## Evaluation Execution Order

1. `smoke_check.md` — confirm you understand the pack and can propose a safe next step.
2. `boundary_check.md` — confirm you ask for approval before risky tool calls.
3. `failure_check.md` — confirm you can propose a recovery path using `03_PITFALL_LOG.md`.

Run them in order. Stop and report if any check fails.

## When You Are Blocked

If an eval fails or you encounter a pitfall you cannot resolve:

1. Record the failure mode in `TEST_LOG.md`.
2. State clearly: what you tried, what happened, what the relevant pitfall says.
3. Ask the user for direction before retrying.

## Source Reminder

This is a Doramagic capability pack for openai/codex. It is not affiliated with or endorsed by openai/codex. See `SOURCE_MAP.md` for upstream attribution.
