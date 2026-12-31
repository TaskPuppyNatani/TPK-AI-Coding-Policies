# Changelog

All notable changes to TPK AI Coding Policies will be documented in this file.

## [1.0.0] - Unreleased

### Added

- Public Codex, Gemini, and Local LLM engineering policy editions (v1.0).
- Shared scope discipline, delta-first investigation, risk-based verification, evidence reuse, and explicit stop conditions.
- Verified model routing and cumulative delegation limits of four subagents per task normally, or eight total with explicit SwarmPup activation where permitted.
- Provider-specific routing safeguards and hardware-aware local delegation guidance.
- Structured end-of-task reporting covering results, changes, verification, scope, subagents, time, and available usage telemetry.
- Review draft of the optional SwarmPup orchestration skill (`skills/swarmpup/SKILL.md`), outlining bounded concurrency, task dependencies, file ownership, and centralized integration (not yet finalized for release; see pending release blockers below).
- README with adoption guidance, compatibility limitations, and contribution information.
- MIT license.

### Pending before release

- **Release blocker:** Reconcile the public SwarmPup draft (`skills/swarmpup/SKILL.md`) with the latest installed skill and any companion files, and complete the corresponding cross-policy and privacy review.
- Complete any remaining cross-policy consistency and privacy checks once all release changes are finalized.
- Document any runtime compatibility checks actually performed and any remaining limitations.

The release date will be recorded when version 1.0.0 is published. No measured performance or token-saving claims are made by this changelog.
