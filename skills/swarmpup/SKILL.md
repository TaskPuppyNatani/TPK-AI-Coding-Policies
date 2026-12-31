---
name: swarmpup
description: Explicit opt-in workflow for orchestrating a bounded team of native coding subagents in Codex, Gemini, or a compatible local LLM harness. Use only when the user explicitly invokes SwarmPup by name for the current task. Never activate automatically, including for parallel work, ordinary coding, or discussion of the skill.
---

# SwarmPup — Native Coding Agent Orchestration

**Author:** TaskPuppyNatani  
**Public version:** 1.0 (review draft)

> Review status: This public adaptation is reconstructed from the archived November 23 skill and the December 30 policy update report. It is not a verified copy of the current installed skill. Compare against the current source before releasing. No platform capabilities or live execution have been independently tested for this draft.

## 1. Activation, scope, and authority

Use SwarmPup only for a task for which the user explicitly invokes and activates the skill. Merely mentioning the skill, installing or loading its instructions, requesting parallel work, or continuing a different task does not activate it. Record the task boundary and explicit activation. The skill does not carry authorization from one task to the next.

Under an adopted compatible TPK AI Coding Policy, ordinary delegation is capped at **four cumulative subagents per task**. Explicit SwarmPup activation permits **up to eight cumulative subagents for that same task**, not eight additional agents. The limit is per task, not per project, and is not a target.

If a higher-priority instruction, applicable repository policy, user restriction, platform, tool, or resource limit is lower, honor the lower limit. If an applicable policy unconditionally caps delegation at four without the explicit exception, remain at four. Neither the skill nor user invocation creates tools, changes model availability, waives permission boundaries, or overrides higher-priority instructions. If a conflict cannot be resolved, continue safe primary-only work where permitted or report the blocker.

Use only the host's real, supported native subagent/delegation interface. Do not imitate workers, launch external agents through shell commands, APIs or background processes, or route workers through a different provider to evade the policy. Disable nested delegation throughout SwarmPup mode.

## 2. Worker models, ceilings, and concurrency

Resolve the adopted policy and any stricter instructions before spawning:

| Host | Maximum workers started over the entire activated task | Simultaneous worker limit | Verified worker route |
| --- | ---: | --- | --- |
| Codex / compatible gstack workflows | 8 | At most 4 | Model and reasoning route expressly permitted by the applicable Codex policy and current instructions; default to matching the effective primary model when no alternate is explicitly approved. |
| Gemini-native harness | 8 | At most 4, or a lower verified host limit | Same verified effective primary Gemini model and variant; respect any stricter applicable route and reasoning restrictions. |
| Local LLM harness | 8 | Start with at most 2; increase only after observing sufficient capacity and benefit, within any stricter limits | Same verified effective local checkpoint and variant, including quantization where applicable. |
| Other compatible native harness | 8 | Start with at most 2, subject to verified host limits | Same verified effective primary model and variant, subject to any stricter restrictions. |

All entries are maxima or starting limits, not promises of platform support or mandatory counts. The Gemini and other-harness concurrency limits are conservative public-edition defaults, not claims about the host's capabilities. Honor any lower effective cap for the current task. Distinguish active concurrency from cumulative starts. When local inference slows or resource pressure threatens reliability, reduce concurrency, including to one or zero. Do not modify a host's engine, application, launcher, model files, inference configuration, or system settings merely to run the swarm.

**Count every actual spawn** against the task's cumulative total, including failed, completed, cancelled, retried and replacement workers, scouts, reviewers, implementers, and every worker created by a batch call. Reuse existing workers only if the native interface actually supports it; a newly created child always counts. Never reset the count across phases, sessions, restarts, or primary handoffs. Account for any workers already started before activation. A genuinely separate task starts a new allowance; relabeling unfinished work does not. If activation ends or is revoked, revert to the normal ceiling and do not create more workers if the count already meets or exceeds it. If counts are opaque, stop further spawning until the remaining allowance can be established.

### Verify the route before every spawn

Use the applicable policy's verified routing rules. Accept one of these paths where the host supports it and all named-model and reasoning constraints are satisfied:

- **Explicit configured route:** Select the permitted model/variant and required reasoning setting, or establish a documented effective default that meets those requirements. Confirm that the host cannot silently substitute an unauthorized route.
- **Guaranteed native inheritance:** Establish through the authoritative host contract or effective configuration that children inherit the effective primary route and applicable reasoning setting unchanged.
- **Verified fixed single-model backend:** Establish through trustworthy configuration, implementation, or request logs that the parent and children use the same fixed model/variant, with no unapproved fallback or independent child default. A shared endpoint alone is insufficient.

A native interface, agent self-identification, marketing label, model family, nickname, or guessed `auto` setting is not proof. Reuse valid unchanged routing evidence. Establish fresh evidence when the route, tool contract, effective configuration, or applicable constraints change.

For an adopter who explicitly requires the Codex **GPT-6 Luna Max** profile, the configured route is `gpt-6-luna` with reasoning effort `max` when the host exposes and verifies that exact combination; the reasoning setting is not a separate model ID. Do not assume this route exists or silently replace it. The named profile is an example of a stricter adopter configuration, not a universal requirement of the public edition.

Distinguish verified configured routing from independent attestation of actual backend execution. If independent attestation is not exposed, report that limitation; do not invent proof. If required routing or reasoning restrictions cannot be established, use zero workers. Stop affected delegation and disclose any unexpected substitution or unauthorized spawn. Do not assume that a particular tool exposes a particular model-selection parameter.

## 3. Execute in stages

1. **Preflight.** Confirm explicit invocation, task identity and objectives, applicable policy, current cumulative worker count, native delegation availability, authorized route and reasoning constraints, resource limits, whether edits are authorized, and relevant files or subsystems. Inspect repository status before editing where applicable. State the planned worker count, concurrent limit, roles, ownership and stop conditions. Do not continue past an unresolved permission, counting, routing or capability conflict. If native delegation is unavailable, report it; offer or continue permitted single-agent work rather than simulating a swarm.
2. **Plan the dependency graph.** Give each meaningful workstream a short task ID (such as S1), goal, inputs, dependencies, acceptance criteria, and distinct file or interface ownership. Parallelize independent read-only investigations where useful. Prevent concurrent writes to the same files or shared mutable state. Make the root agent the sole coordinator, integrator, and owner of the final conclusion.
3. **Dispatch bounded waves.** Spawn only materially useful ready tasks, up to the active limit and remaining cumulative allowance. Receive and inspect results before dispatching dependent tasks. Each worker receives bounded context, authorized scope, ownership, prohibited operations, expected evidence and tests, and the response contract below. For a read-only trial, prohibit writes, commits, dependency installation, network side effects, and commands unrelated to inspection. Do not allow children to delegate further.
4. **Integrate.** Review worker outputs against the task and relevant actual code or evidence. Resolve contradictions by targeted verification; do not treat child conclusions as fact solely because a worker reports success. Merge only authorized changes. Preserve unrelated user work. No automatic commits, pushes, tags, destructive cleanup, or access outside the authorized scope. Stop or narrow affected work on conflicting evidence, repeated errors, unexpected routing, unavailable capabilities, rate/resource/budget exhaustion, or user revocation.
5. **Verify and compare.** Run the narrowest tests or checks sufficient to meet the applicable policy and acceptance criteria. Complete planned consequential independent review before claiming a result sealed, merge-ready, or fully verified. Track observed elapsed time and available per-agent tokens, cost, throughput or hardware measurements without guessing. Report if concurrent workers on a constrained backend were slower or less reliable; compare with a serial baseline only if it was actually measured under comparable conditions.
6. **Close.** Account for all started native workers. Ensure they are complete or stopped through supported tools, or accurately identify still-running or unobservable workers. Do not claim cleanup or completion without evidence. Report meaningful changes, actual findings and remaining uncertainty.

Genuine native primary-agent handoffs and built-in model offloading are governed separately by the adopted policy. SwarmPup activation does not authorize them, allow unapproved child models, or reset the cumulative count. If a purported handoff cannot be distinguished from a child spawn, apply the stricter child rules.

## 4. Worker response contract

Require each worker to return concise, directly relevant evidence:

- `TASK_ID`
- `RESULT` — completed, blocked, partial, or other accurate status.
- `EVIDENCE` — relevant files/lines, observations and tests actually performed.
- `CHANGES` — authorized edits only, or none.
- `RISKS` — remaining limitations, failures or unresolved questions.
- `NEXT_DEPENDENCY` — information or integration needed from the root.
- `TIME/USAGE` — directly observed values or unavailable.

No nested workers. Do not request sprawling logs when a narrow excerpt or referenced artifact suffices.

## 5. Required root final report

Follow the adopted policy's report requirements, including the following sections in this order for Codex/gstack prompts. Include a separate native execution handoff/offloading report if applicable and required by the adopted policy.

### RESULT
Accurate status: `FIXED`, `IMPLEMENTED`, `SEALED`, `REVIEW COMPLETE`, `BLOCKED`, or another concise result. Do not claim a seal without the required verification and review.

### CHANGES
Meaningful changes only, or none for read-only work.

### VERIFICATION
Report only checks actually run, including failures and skipped verification.

### SCOPE
Identify inspected files/subsystems, intentionally skipped broader work, and remaining uncertainty. State `Remaining uncertainty: none identified.` only when supported.

### SUBAGENTS
Report:
- Delegation mode (normal or explicitly activated SwarmPup), effective cumulative cap and concurrent limit.
- Actual total started and observed peak concurrency if exposed, including failures and replacements; distinguish unknown activity from zero.
- Effective primary and worker model/variant, applicable reasoning setting, route-verification evidence, and independent execution attestation status.
- Each worker's task ID, distinct contribution and relevant completion/stop status.
- Whether any planned independent pre-seal review completed.
- Any unavailable verification or unexpected route/count deviation and the action taken.

State `Subagents used: 0` if none were started and the count is known. Do not hide violations behind a nominal limit.

### TIME
Actual observed start/end timestamps and elapsed task duration when available. Otherwise `Task duration: unavailable`. Report phase-specific timing only when observed.

### USAGE
Report directly exposed short-window and weekly usage, token counts, cost, throughput, or meaningful local resource usage where available. Compute deltas only from directly observed comparable endpoints. If the applicable data are absent, state unavailable or not applicable. Never estimate or invent telemetry.

## 6. Suggested trial profiles

- **Audit-only first:** Use distinct, independent read-only lanes such as architecture, error handling, tests, CLI/GUI boundaries, dependencies, documentation, security, or performance. Use only relevant lanes and remain within the actual limits.
- **Implementation second:** After a successful audit, use nonoverlapping file ownership, dependency-aware waves, explicit acceptance criteria, consequential review where warranted, and one root integrator.
- **Scaling experiment last:** Compare two, four, and—only when the effective policy permits—eight cumulative workers across genuinely separate, comparable trials, never by resetting the count of an unfinished task. For local inference, begin with no more than two concurrently active workers. Increase concurrency only after measuring adequate capacity and benefit. More agents are not automatically better.

Prefer the smallest justified team. The purpose is to improve engineering reliability and total effort, not to maximize worker count.
