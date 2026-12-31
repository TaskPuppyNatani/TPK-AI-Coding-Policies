# Changelog

All notable changes to TPK AI Coding Policies will be documented in this file.

## [1.0.1] - Unreleased (Compatibility and documentation update)

### Added

- [`bootstrap/gemini/GEMINI.md`](bootstrap/gemini/GEMINI.md): lightweight Gemini bootstrap instructing agents to read the complete authoritative Gemini policy (`policies/TPK-AI-Coding-Policy-Gemini-v1.0.md`) across bounded ranges when direct injection is truncated.
- [`compatibility/Gemini-Antigravity.md`](compatibility/Gemini-Antigravity.md): observed compatibility report covering Antigravity desktop on Linux Mint 27 (testing date 2026-12-30), policy truncation findings, user-level SwarmPup v1.0.0 discovery, scenarios G00–G08, and limitations.

### Changed

- Updated `README.md` with a concise compatibility matrix, a link to the Gemini / Antigravity compatibility report, and Gemini bootstrap installation guidance while preserving existing guidance for other harnesses.

### Notes

- No engineering policy or SwarmPup behavioral revisions are included in this update.
- Real multi-agent execution, Codex compatibility, and local LLM compatibility remain untested.
- Version 1.0.1 is unreleased; no release archive or tag has been published.

## [1.0.0] - 2026-12-30 (Experimental public pre-release)

### Added

- Public Codex, Gemini, and Local LLM engineering policy editions (v1.0).
- Shared scope discipline, delta-first investigation, risk-based verification, evidence reuse, and explicit stop conditions.
- Verified model routing and cumulative delegation limits of four subagents per task normally, or eight total with explicit SwarmPup activation where permitted.
- Provider-specific routing safeguards and hardware-aware local delegation guidance.
- Structured end-of-task reporting covering results, changes, verification, scope, subagents, time, and available usage telemetry.
- Optional SwarmPup orchestration skill public edition (v1.0, experimental), including [`skills/swarmpup/SKILL.md`](skills/swarmpup/SKILL.md), [`skills/swarmpup/README.md`](skills/swarmpup/README.md), and [`skills/swarmpup/agents/openai.yaml`](skills/swarmpup/agents/openai.yaml) (with implicit invocation disabled), covering bounded concurrency (at most four active workers across hosts; local inference starting at two), task dependencies, file ownership, and centralized integration.
- README with adoption guidance, compatibility limitations, and contribution information.
- MIT license.

### Reconciled / Remediated before release

- Reconciled the public SwarmPup skill package against the latest private source archive (reported completed prior to final documentation verification).
- Completed policy, documentation, formatting, and privacy remediations across the root README, changelog, and three policy editions, including removing internal provenance notes and personal model-profile references from the public SwarmPup skill.

### Pending validation

- Live runtime compatibility, skill discovery, routing, concurrency, shutdown, telemetry, and policy-compliance checks remain untested across target hosts and are pending validation (not waived or completed); document any checks actually performed and remaining limitations.

Version 1.0.0 is released as an experimental public pre-release by owner authorization on 2026-12-30. No measured performance or token-saving claims are made by this changelog.
