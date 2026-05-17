# Codex AI Context Pack for Claude Code, Codex, Cursor, and Aider

Pack version: `v1.0.0` · Last updated: `2026-05-14`

[![Pack v1.0.0](https://img.shields.io/badge/pack-v1.0.0-blue)](./CHANGELOG.md)
[![License](https://img.shields.io/github/license/tangweigang-jpg/doramagic-openai-codex-pack)](./LICENSE)
[![Issues](https://img.shields.io/github/issues/tangweigang-jpg/doramagic-openai-codex-pack)](https://github.com/tangweigang-jpg/doramagic-openai-codex-pack/issues)

Languages: English | [中文](./README.zh-CN.md)

This is an independent AI context resource pack for openai/codex.: host instructions, prompt preview, evals, pitfalls, and recovery rules you can load into Claude Code, Codex, Cursor, Aider, and other AI coding agents.

## Copy / Run / Verify

1. Copy `AGENTS.md` or `CLAUDE.md` into your AI coding host.
2. Run the first prompt from `01_PROMPT_PREVIEW.md`.
3. Verify by running `06_EVALS/smoke_check.md`. If it fails, open `03_PITFALL_LOG.md`.

Quick links:
[Start](./AGENTS.md) · [Prompt](./01_PROMPT_PREVIEW.md) · [Evals](./06_EVALS/) · [Pitfalls](./03_PITFALL_LOG.md) · [Manual](./05_HUMAN_MANUAL.md)

Your Codex agent says it is ready. It is not.

Before this pack, agents would attempt risky edits, use credentials without asking, or fail silently when Codex hits a known pitfall. You had no way to verify the agent's edit contract or recover when something broke. This pack fixes that.

## When This Helps

Use this pack when you want an AI coding agent to understand the upstream project context, setup boundaries, common pitfalls, and verification steps before it edits files, installs dependencies, or claims the tool is ready.


## What You Get

- `AGENTS.md` / `CLAUDE.md` — host instructions that define boundaries and verification steps.
- `01_PROMPT_PREVIEW.md` — copyable prompt to load before installing anything.
- `06_EVALS/` — smoke, boundary, and failure checks you can run immediately.
- `03_PITFALL_LOG.md` — top pitfalls with evidence links and recovery steps.
- `04_BOUNDARY_RISK_CARD.md` — permissions, hard boundaries, and stop conditions.
- `SOURCE_MAP.md` — upstream sources and Doramagic attribution.

## Source Attribution

This pack was assembled by [Doramagic](https://doramagic.ai/projects/codex/).

- Upstream: https://github.com/openai/codex
- License: Apache-2.0
- This is an independent pack. It is not affiliated with or endorsed by openai/codex unless explicitly stated.

If this pack helps your agent work from evidence instead of guesses, star the repo so future updates are easier to find. Open an issue for bugs, usage questions, or new pitfall reports.
