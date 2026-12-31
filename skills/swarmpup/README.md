# SwarmPup

**An explicitly activated, native coding-agent orchestration skill.**

SwarmPup is the optional companion to [TPK AI Coding Policies](../../README.md). It helps a primary coding agent coordinate distinct, bounded workstreams using the host's own native delegation tools. It is not a new multi-agent engine, scheduler, enforcement sandbox, load balancer, or dashboard.

Created by **TaskPuppyNatani**. Public edition 1.0.

## Requirements and policy selection

Adopt the appropriate policy and ensure the primary agent can read it:

- [Codex / gstack](../../policies/TPK-AI-Coding-Policy-Codex-v1.0.md)
- [Gemini](../../policies/TPK-AI-Coding-Policy-Gemini-v1.0.md)
- [Local LLM](../../policies/TPK-AI-Coding-Policy-Local-LLM-v1.0.md)

The host must support skill discovery or explicit loading, native delegation, and sufficiently trustworthy evidence for the required worker model and reasoning configuration. Support depends on the actual host, version, configuration, and selected model. A compatible local harness may include Strata, but discovery and execution must be verified on that installation.

This skill does not install tools, modify model configuration, grant repository access, or change the governing policy. Do not install an external orchestrator or alter the host to bypass missing capabilities.

## Limits and safeguards

| Mode or host | Cumulative workers per task | Simultaneously active workers |
| --- | ---: | ---: |
| Ordinary tasks (without explicit SwarmPup activation) | 4 maximum | Subject to the adopted policy and host |
| Explicitly activated SwarmPup in Codex | 8 maximum | 4 maximum |
| Explicitly activated SwarmPup in Gemini | 8 maximum | 4 maximum |
| Explicitly activated SwarmPup in a compatible local harness | 8 maximum | Start with at most 2; increase only after measurement, never above 4 |

Every limit is further constrained by applicable user, project, policy, platform, tool, resource and budget limits. Eight is a task-wide total, not eight additional workers; the exception must be explicitly authorized by the effective policy and expires with that task. Installation, discussion, and a generic request for parallel work do not activate SwarmPup.

- Retries, replacements, reviewers, completed workers, and sequential or batch-created workers count cumulatively. Restarting or switching phases does not reset the allowance.
- Nested delegation is disabled throughout SwarmPup mode.
- Codex and Gemini use the verified effective primary route by default, or an explicitly authorized alternate route permitted by their respective public policy. Gemini alternatives must be supported Gemini routes. Local workers must use the same verified checkpoint and variant, including quantization where applicable; no silent cloud fallback.
- A stricter adopter-specified model or reasoning restriction always applies. If required verification is unavailable, do not spawn workers.
- Keep the root agent as the sole coordinator and integrator. Give each worker a bounded deliverable, distinct ownership and clear acceptance criteria.
- Local inference starts with at most two concurrent workers. Reduce concurrency if throughput or resource pressure degrades reliability; raise it only after measuring meaningful benefit and within all limits.

See [SKILL.md](SKILL.md) for the complete workflow, route verification, stop conditions, and report contract.

## Install or reference

This folder contains:

- [SKILL.md](SKILL.md): the skill instructions.
- [agents/openai.yaml](agents/openai.yaml): optional OpenAI-specific interface metadata with implicit invocation disabled.

Use your host's documented skill installer, project-level skill directory, or global skill directory. With a file manager, copy the complete **swarmpup** folder into the appropriate supported location. If a previous version is present, back it up and compare before replacing it. Do not copy over an existing private policy or modify an unrelated agent configuration.

For Codex, use the host's supported skill-discovery or selection interface and explicitly invoke `$swarmpup`, if supported. The supplied metadata requests that implicit invocation be disabled; the skill instructions also prohibit automatic activation on hosts that ignore or do not support this metadata.

For Gemini or a compatible local harness, use its supported skill/reference mechanism. Explicitly invoke **SwarmPup** by name for the current task. Do not assume every interface recognizes the same skill ID syntax, metadata format or delegation tool. In Strata, select the actual skill root used by the configured workspace or harness; test discovery before relying on it. No machine-specific installation path is required by this public edition.

If the host has no native delegation, report the swarm as blocked rather than simulating workers. Do not enable external processes or silently reroute to work around that limitation.

## First trial: read-only and bounded

Start in a disposable or explicitly authorized test repository containing a few independent, useful review lanes. First verify skill discovery and ordinary tasks' non-activation without spawning workers. Then invoke the skill explicitly, for example:

> Use SwarmPup in audit-only mode (or select `$swarmpup` where supported). Confirm the adopted policy, actual native tools, verified model route, effective cumulative and active limits, and scope before dispatching. Use at most two workers for this test, and only for distinct, useful read-only investigations. No edits, commits, pushes, installs, configuration changes, unrelated access, or nested agents. Return the integrated evidence, actual worker count and peak concurrency if observable, routing evidence, verification, elapsed time and available usage.

For later scaling experiments, compare serial, two-worker and four-worker executions on genuinely separate, reasonably comparable tasks. Only test five to eight cumulative workers after explicitly activating SwarmPup on that task, confirming the compatible policy and sufficient host capacity, and identifying genuinely distinct work. Never exceed the four-active-worker cap. Do not repeat work simply to fill a nominal worker quota.

Do not treat an agent's self-reported model name as independent attestation. If the host exposes only verified configured routing, say so. Record unavailable metrics as unavailable rather than guessing.

## Verification and limitations

This public edition is experimental. Its documentation and configuration have been reviewed for consistency with the governing policies, but actual host discovery, routing, invocation, concurrency, shutdown, telemetry, and agent compliance have not been established by live execution. No universal compatibility, security enforcement, token-saving or performance claims are made.

Before treating a specific host as validated, record its version, selected route, effective policy, and observed results for:

| Check | Expected behavior |
| --- | --- |
| Ordinary prompt or generic parallel-work request | No implicit SwarmPup activation or eight-worker exception |
| Explicit invocation | Preflight verifies effective policy and native tools before dispatch |
| Unavailable/unauthorized route or unknown remaining count | No additional workers spawned; explain the restriction |
| Authorized bounded audit | Scope, file ownership, count, active concurrency, verification and worker completion reported accurately |
| Lower limit, retry, replacement, or revocation | No exceeded or reset allowance; nested delegation disabled |
| Local resource pressure | Reduce or stop concurrency; no unapproved provider fallback |

Escalate to a higher worker count only if the lower-count trial establishes a real benefit and available capacity. Do not claim a check passed unless it was actually performed. A failed or unsupported check is useful information, not a reason to bypass the host.

## Remove the skill

Use the host's supported uninstall mechanism, or remove only the specific copied SwarmPup folder if you installed it manually. Back up any local changes first. Removing the skill does not edit an adopted coding policy or other configuration.

## License

[MIT License](../../LICENSE).
