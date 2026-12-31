---
name: swarmpup
description: Explicit opt-in workflow for orchestrating a bounded team of native coding subagents in Codex, Gemini, or a compatible local LLM harness. Use only when the user explicitly invokes SwarmPup by name for the current task. Never activate automatically, including for parallel work, ordinary coding, or discussion of the skill.
---

# SwarmPup — Native Coding Agent Orchestration

**Author:** TaskPuppyNatani  
**Public version:** 1.0

> Experimental, opt-in skill. This public edition has been reconciled with its source and reviewed as documentation; live runtime compatibility and policy compliance remain untested. It provides instructions, not an enforcement mechanism.

## 1. Activation, scope, and authority

Use SwarmPup only for a task for which the user explicitly invokes and activates the skill. Merely mentioning the skill, installing or loading its instructions, requesting parallel work, or continuing a different task does not activate it. Record the task boundary and explicit activation. The skill does not carry authorization from one task to the next.

Under an adopted compatible TPK AI Coding Policy, ordinary delegation is capped at **four cumulative subagents per task**. Explicit SwarmPup activation permits **up to eight cumulative subagents for that same task** only where the effective policy explicitly contains or otherwise authorizes that exception. Eight is the total, not eight additional agents. The limit is per task, not per project, and is not a target. The exception expires when the task ends; do not use it for ordinary tasks.

If a higher-priority instruction, applicable repository policy, user restriction, platform, tool, or resource limit is lower, honor the lower limit. If an applicable policy unconditionally caps delegation at four without the explicit exception, remain at four. Neither the skill nor user invocation creates tools, changes model availability, waives permission boundaries, or overrides higher-priority instructions. If a conflict cannot be resolved, report the affected operation as blocked. Do not silently treat primary-only work as a successful swarm run.

Use only the host's real, supported native subagent/delegation interface. Do not imitate workers, launch external agents through shell commands, APIs or background processes, or route workers through a different provider to evade the policy. Disable nested delegation throughout SwarmPup mode. If native delegation is unavailable, report SwarmPup as `BLOCKED` and identify the missing capability; offer or continue otherwise authorized single-agent work only as a clearly identified fallback.

## 2. Worker models, ceilings, and concurrency

Resolve the adopted policy and any stricter instructions before spawning:

| Host | Maximum workers started over the entire activated task | Simultaneous worker limit | Verified worker route |
| --- | ---: | --- | --- |
| Codex / compatible gstack workflows | 8 | At most 4 | Model and reasoning route expressly permitted by the applicable Codex policy and current instructions; default to matching the effective primary model when no alternate is explicitly approved. |
| Gemini-native harness | 8 | At most 4 | Same verified effective primary Gemini model and variant by default; an explicitly authorized supported alternate Gemini route or Gemini allowlist is permitted only under the applicable Gemini policy and current instructions. |
| Local LLM harness (including compatible Strata workflows) | 8 | Start with at most 2; never exceed 4, and increase only after measuring sufficient capacity and benefit | Same verified effective local checkpoint and variant, including quantization where applicable. |
| Other compatible native harness | 8 only under a compatible adopted policy explicitly authorizing the exception | At most 4; local inference starts with at most 2 | Same verified effective primary model and variant, subject to any stricter restrictions. |

All entries are maxima or starting limits, not promises of platform support or mandatory counts. Never exceed four concurrently active workers on any host. Honor any lower effective cumulative or simultaneous cap, including a zero-worker limit. Distinguish active concurrency from cumulative starts: do not dispatch workers when the host cannot establish enough free active slots and remaining task allowance. For local inference, account for actual throughput, context/KV-cache pressure, RAM and VRAM. Begin with at most two active workers; only raise concurrency after observing sufficient capacity and material benefit, never above four or a stricter limit. If throughput degrades or resource pressure threatens reliability, reduce concurrency to one or zero. Do not silently move local child work to a cloud model. Do not modify a host's engine, application, launcher, model files, inference configuration, or system settings merely to run the swarm.

**Count every actual spawn** against the task's cumulative total, including failed, completed, cancelled, retried and replacement workers, scouts, reviewers, implementers, and every worker created by a batch call. Reuse existing workers only if the native interface actually supports it; a newly created child always counts. Never reset the count across phases, sessions, restarts, or primary handoffs. Account for any workers already started before activation. A genuinely separate task starts a new allowance; relabeling unfinished work does not. If activation ends or is revoked, revert to the normal ceiling and do not create more workers if the count already meets or exceeds it. If counts are opaque, stop further spawning until the remaining allowance can be established.

### Verify the route before every spawn

Use the applicable policy's verified routing rules. Inspect the actual available native tools, not a presumed model picker, parameter name or interface. Accept the following evidence only where permitted by the adopted policy, the host supports the route, and all named-model and reasoning constraints are satisfied:

- **Explicit configured route:** Select the permitted model/variant and required reasoning setting, or establish a documented effective default that meets those requirements. Confirm that the host cannot silently substitute an unauthorized route.
- **Guaranteed native inheritance:** Establish through the authoritative host contract or effective configuration that children inherit the effective primary route and applicable reasoning setting unchanged.
- **Verified fixed single-model backend (where recognized by the adopted policy):** Establish through trustworthy configuration, implementation, or request logs that the parent and children use the same fixed model/variant, with no unapproved fallback or independent child default. A shared endpoint alone is insufficient.

A native interface, agent self-identification, marketing label, model family, nickname, or guessed `auto` setting is not proof. Reuse valid unchanged routing evidence. Establish fresh evidence when the route, tool contract, effective configuration, or applicable constraints change.

If an adopter explicitly requires `<approved-model-id>` and `<required-effort>`, establish that both values are supported and selected (or guaranteed by a documented effective default), without a conflicting override. Treat these as placeholders for actual authorized configuration, not literal tool parameters. A reasoning setting is not necessarily a distinct model identifier. Do not silently substitute another route or apply a Codex-specific restriction to unrelated hosts.

Distinguish verified configured routing from independent attestation of actual backend execution. Check any independent attestation exposed by the host; when it is not exposed, report that limitation rather than inventing proof. If required routing, reasoning restrictions, or independently required attestation cannot be established, do not spawn; use zero workers if none have already started. Stop affected delegation and disclose any unexpected substitution or unauthorized spawn. Do not assume that a particular tool exposes a particular model-selection parameter.

## 3. Execute in stages

1. **Preflight.** Confirm explicit invocation, task identity and objectives, applicable policy, current cumulative worker count, native delegation availability, authorized route and reasoning constraints, resource limits, whether edits are authorized, and relevant files or subsystems. Inspect `git status --short` before any edit in a Git repository; otherwise inspect the relevant existing workspace state. State the planned worker count, concurrent limit, roles, ownership and stop conditions. Do not continue past an unresolved permission, counting, routing or capability conflict. If native delegation is unavailable, report the swarm as `BLOCKED`; offer or continue permitted single-agent work only as an explicitly identified fallback rather than simulating a swarm.
2. **Plan the dependency graph.** Give each meaningful workstream a short task ID (such as S1), goal, inputs, dependencies, acceptance criteria, and distinct file or interface ownership. Parallelize independent read-only investigations where useful. Prevent concurrent writes to the same files or shared mutable state. Make the root agent the sole coordinator, integrator, and owner of the final conclusion.
3. **Dispatch bounded waves.** Spawn only materially useful ready tasks, up to the active limit and remaining cumulative allowance. Receive and inspect results before dispatching dependent tasks. Each worker receives bounded context, authorized scope, ownership, prohibited operations, expected evidence and tests, and the response contract below. For a read-only trial, prohibit writes, commits, dependency installation, network side effects, and commands unrelated to inspection. Do not allow children to delegate further.
4. **Integrate.** Review worker outputs against the task and relevant actual code or evidence. Resolve contradictions by targeted verification; do not treat child conclusions as fact solely because a worker reports success. Merge only authorized changes. Preserve unrelated user work. No automatic commits, pushes, tags, force-pushes, destructive cleanup, or access outside the authorized scope. Stop or narrow affected work on conflicting evidence, repeated errors, unexpected routing, unavailable capabilities, rate/resource/budget exhaustion, or user revocation.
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

Follow the adopted TPK AI Coding Policy's report requirements for every task prompt generated by the skill, including the following sections in this order for Codex/gstack, Gemini and Local LLM workflows. If applicable under the Gemini or Local LLM policy, include the separate `NATIVE EXECUTION HANDOFF / MODEL OFFLOADING` section after SUBAGENTS and before TIME, with all policy-required details. Treat genuine non-child handoffs separately from actual child delegation; do not use them as permission to relax child rules.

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
- Primary model: verified effective configured identity/variant or an accurately stated limitation. Child model(s): verified configured route/variant for each, applicable reasoning setting, route-verification evidence, and independent execution attestation status. Record independently attested identity separately from configured routing.
- Each worker's task ID, distinct contribution and relevant completion/stop status.
- Whether any planned independent pre-seal review completed.
- Any unavailable verification or unexpected route/count deviation and the action taken.

State `Subagents used: 0` if none were started and the count is known. Do not hide violations behind a nominal limit.

### TIME
Actual observed start/end timestamps and elapsed task duration when available. Otherwise `Task duration: unavailable`. Report phase-specific timing only when observed.

### USAGE
Report exact starting and ending short-window (including five-hour, where applicable) and weekly usage only when those metrics are directly exposed and the measurements are comparable; report a directly observed remaining/end value alone if only that value is exposed. Compute exact deltas only when both endpoints were directly observed and are comparable. Report actual exposed token counts, cost, throughput, or meaningful local RAM/VRAM/resource usage as applicable. Distinguish unavailable or not applicable telemetry from zero. Never estimate or invent telemetry.

## 6. Suggested trial profiles

- **Audit-only first:** Use distinct, independent read-only lanes such as architecture, error handling, tests, CLI/GUI boundaries, dependencies, documentation, security, or performance. Use only relevant lanes and remain within the actual limits.
- **Implementation second:** After a successful audit, use nonoverlapping file ownership, dependency-aware waves, explicit acceptance criteria, consequential review where warranted, and one root integrator.
- **Scaling experiment last:** Compare two, four, and—only when the effective policy permits—eight cumulative workers across genuinely separate, comparable trials, never by resetting the count of an unfinished task. For local inference, begin with no more than two concurrently active workers. Increase concurrency only after measuring adequate capacity and benefit, never exceeding four simultaneously active workers or a lower applicable limit. More agents are not automatically better.

Prefer the smallest justified team. The purpose is to improve engineering reliability and total effort, not to maximize worker count.
