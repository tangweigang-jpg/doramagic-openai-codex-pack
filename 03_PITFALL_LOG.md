# Pitfall Log — openai/codex

## Top 3 Actionable Pitfalls

### Pitfall 1: "Selected model is at capacity" blocking first run

- **Severity:** high
- **Symptom:** Installation appears to succeed but Codex returns "Selected model is at capacity. Please try a different model." on every invocation.
- **Likely cause:** Model availability issue, possibly platform or region dependent.
- **Recovery:** Stop. Check the upstream issue — https://github.com/openai/codex/issues/22456 — before retrying. This may be a transient capacity issue or a region/API-tier restriction.
- **When to stop:** Stop when license, API access level, or region eligibility is unclear.

### Pitfall 2: Extensive UI flickering during Codex sessions

- **Severity:** high
- **Symptom:** Codex UI flickers excessively during active sessions, making it unusable.
- **Likely cause:** Upstream issue — https://github.com/openai/codex/issues/11901
- **Recovery:** Check the issue for version-specific workarounds. Do not assume the issue is resolved in a newer version without verification.
- **When to stop:** Stop when UI stability is required for the current task and no workaround is confirmed.

### Pitfall 3: Cloudflare challenge blocking voice transcription

- **Severity:** high
- **Symptom:** Codex Desktop voice transcription blocked by Cloudflare challenge on `/backend-api/transcribe`.
- **Likely cause:** Upstream incident or downstream security configuration — https://github.com/openai/codex/issues/21985
- **Recovery:** Do not retry the transcription feature until the upstream issue is confirmed resolved.
- **When to stop:** Stop when voice transcription is a required feature and the issue is still open.

---

## All Known Pitfalls (Navigable)

### 4. MCP startup failure in PyCharm AI Chat

- **Severity:** high
- **Symptom:** GitHub MCP startup fails with "connection closed: initialize response" in PyCharm.
- **Evidence:** https://github.com/openai/codex/issues/22461
- **Recovery:** Check if the issue is version-specific. Report to user before retrying.
- **When to stop:** Stop when MCP integration is required and the issue is open.

### 5. Iranian phone numbers unsupported for login

- **Severity:** high
- **Symptom:** Cannot create or verify a Codex account with an Iranian phone number.
- **Evidence:** https://github.com/openai/codex/issues/21918
- **Recovery:** Use an alternative phone number or region-supported account.
- **When to stop:** Stop when login is required and no supported phone is available.

### 6. Chrome plugin falsely reported unavailable

- **Severity:** medium
- **Symptom:** Codex Desktop falsely reports the `@chrome` plugin unavailable when the bundled Chrome plugin is installed.
- **Evidence:** https://github.com/openai/codex/issues/22463
- **Recovery:** Check version. May have a workaround or fix in a newer release.
- **When to stop:** Stop when Chrome plugin functionality is required and no workaround is confirmed.

### 7. Windows Chrome plugin hangs in setupAtlasRuntime

- **Severity:** medium
- **Symptom:** Windows-only hang during `setupAtlasRuntime` even when extension/native host checks pass.
- **Evidence:** https://github.com/openai/codex/issues/22462
- **Recovery:** Check the issue for Windows-specific workarounds.
- **When to stop:** Stop when running on Windows and the hang is blocking.

### 8. /goal-first sessions missing from resume lists

- **Severity:** medium
- **Symptom:** Sessions started with `/goal-first` do not appear in resume lists.
- **Evidence:** https://github.com/openai/codex/issues/20792
- **Recovery:** Check version. May be resolved in a newer release.
- **When to stop:** Stop when session resume is required and the issue is still open.

### 9. Workspace setup required every session

- **Severity:** medium
- **Symptom:** Workspace configuration does not persist between sessions; must be reconfigured every time.
- **Evidence:** https://github.com/openai/codex/issues/22457
- **Recovery:** Track this as an expected behavior until the issue is resolved.
- **When to stop:** Stop when persistent workspace config is required for the task.

### 10. Quota decreases without usage

- **Severity:** medium
- **Symptom:** Codex usage quota decreases automatically even when Codex has not been actively used.
- **Evidence:** https://github.com/openai/codex/issues/22457
- **Recovery:** Monitor usage closely. Report to user before running large tasks.
- **When to stop:** Stop when quota management is critical and the issue is unresolved.

### 11. Version 0.130.0 quota spike

- **Severity:** medium
- **Symptom:** Significant increase in quota consumption after upgrading to v0.130.0.
- **Evidence:** https://github.com/openai/codex/issues/22459
- **Recovery:** Do not upgrade to v0.130.0 in production without monitoring.
- **When to stop:** Stop when quota cost is a constraint and the issue is still open.

### 12. Phone number verification broken

- **Severity:** medium
- **Symptom:** Phone number verification does not complete successfully.
- **Evidence:** https://github.com/openai/codex/issues/20161
- **Recovery:** Try alternative verification method or contact support.
- **When to stop:** Stop when account verification is required and no alternative is available.

### 13. Missing context % usage indicator

- **Severity:** medium
- **Symptom:** Context usage percentage is missing in the new version UI.
- **Evidence:** https://github.com/openai/codex/issues/18101
- **Recovery:** Monitor context usage manually until the indicator is restored.
- **When to stop:** Stop when context monitoring is required and no workaround exists.

### 14. Session rename triggers session window

- **Severity:** medium
- **Symptom:** Pressing Enter while renaming a session unexpectedly opens the session window.
- **Evidence:** https://github.com/openai/codex/issues/22460
- **Recovery:** Avoid pressing Enter during rename; use the UI to confirm instead.
- **When to stop:** Stop when the workaround is unacceptable for the current workflow.

### 15. Maintenance activity unknown

- **Severity:** low
- **Note:** No recent commit, release, or issue/PR response activity has been confirmed.
- **Recovery:** Check upstream GitHub directly for current maintenance status.
- **When to stop:** Stop when trusting the project for production use without direct verification.

### 16. Release cadence unknown

- **Severity:** low
- **Note:** Last release timestamp is unconfirmed. Installation commands may be stale.
- **Recovery:** Verify upstream README matches the latest release before trusting install commands.
- **When to stop:** Stop when following outdated installation instructions.

---

## Pitfall Log Format

When adding a new pitfall, use this structure:

```markdown
### [Short title]

- **Severity:** high | medium | low
- **Symptom:** What the user or agent observes.
- **Evidence:** Link to upstream issue or source.
- **Recovery:** Concrete next step.
- **When to stop:** Clear stop condition.
```
