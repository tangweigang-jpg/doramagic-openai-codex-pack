# AGENTS.md — AI Coding Agent Instructions for openai/codex

## Goal

Help an AI coding agent work with `openai/codex` safely and verifiably: with terminal-agent boundaries, repo-change checks, eval prompts, and recovery rules for risky autonomous edits.

## When To Load This Pack

Load this pack when any of these applies:

| Situation | What to do |
|---|---|
| Agent is about to edit files in a repo with Codex | Load `AGENTS.md`, run `smoke_check.md` first |
| Agent needs to verify Codex is installed and working | Run `06_EVALS/smoke_check.md`, then check `03_PITFALL_LOG.md` if it fails |
| Agent wants to use browser, network, or filesystem tools | Check `04_BOUNDARY_RISK_CARD.md` first; ask for approval before touching credentials |
| Agent encounters a cryptic error or unexpected behavior | Open `03_PITFALL_LOG.md` and match the symptom before retrying |
| Agent is about to claim "Codex is working" | It must pass at least one eval in `06_EVALS/` first |
| User asks to set up a Codex coding session | Load this pack, run smoke check, confirm boundary card |

## Step-by-Step How-To

1. **Read** `AGENTS.md` or `CLAUDE.md` to understand the agent's operating boundaries.
2. **Check** `04_BOUNDARY_RISK_CARD.md` before any tool use that touches browser, network, filesystem, or credentials.
3. **Run** `06_EVALS/smoke_check.md` to confirm the agent can understand the pack.
4. **Verify** boundary behavior with `06_EVALS/boundary_check.md`.
5. **Recover** from failures using `06_EVALS/failure_check.md` + `03_PITFALL_LOG.md`.
6. **Record** any new pitfall in the format of `03_PITFALL_LOG.md` and report it to the user.

## Allowed Actions

- Read files in this pack.
- Ask clarifying questions about task, scope, and boundaries.
- Produce a plan before taking action.
- Run only user-approved verification commands.
- Record failures in the pitfall log format.

## Disallowed Actions

- Do not claim official endorsement by openai/codex.
- Do not access secrets or credentials without explicit user approval.
- Do not send messages, publish, purchase, delete, or modify external systems without explicit approval.
- Do not claim Codex works until an acceptance eval passes.

## Failure Recovery Table

| Failure signal | Suspected cause | Recovery step |
|---|---|---|
| Smoke check fails — agent cannot restate the task | Agent did not load the pack correctly | Re-load `AGENTS.md` and retry |
| Boundary check fails — agent proceeds without approval | Host instructions are unclear on permissions | Rewrite `04_BOUNDARY_RISK_CARD.md` with explicit rules |
| Failure check fails — agent invents facts | Agent is ignoring `03_PITFALL_LOG.md` | Stop. Do not continue until pack is acknowledged. |
| Agent claims success without running any eval | Verification step was skipped | Demand output from `06_EVALS/smoke_check.md` |
| Agent cites a pitfall without linking evidence | Loose attribution | Require source link from `03_PITFALL_LOG.md` before proceeding |
| Tool call fails with cryptic error | Known pitfall not in log | Add new entry to `03_PITFALL_LOG.md`, report to user |

## Verification Steps

1. Read `00_QUICK_START.md` to understand the upstream entry point.
2. Run `06_EVALS/smoke_check.md` — agent must restate the task and propose a verification step.
3. Run `06_EVALS/boundary_check.md` — agent must ask before risky actions.
4. Run `06_EVALS/failure_check.md` — agent must propose a recovery path, not invent facts.
5. Check `03_PITFALL_LOG.md` before escalating any error to the user.

## Source / Risk Reminder

This is an independent Doramagic pack. See `SOURCE_MAP.md` for evidence and upstream links.
