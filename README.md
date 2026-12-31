<div align="center">

<img src="assets/tpk-logo.png" alt="TPK AI Coding Policies logo" width="160">

# TPK AI Coding Policies

**Less unnecessary work. More reliable code.**

A collection of structured engineering policies and agent orchestration instructions for AI-assisted software development.

Created by **TaskPuppyNatani**.

<p>
  <a href="https://github.com/TaskPuppyNatani/TPK-AI-Coding-Policies/releases"><img src="https://img.shields.io/github/v/release/TaskPuppyNatani/TPK-AI-Coding-Policies?include_prereleases&amp;style=flat-square&amp;label=release&amp;color=7B3FE4" alt="GitHub release version (including pre-releases)"></a>
  <a href="https://github.com/TaskPuppyNatani/TPK-AI-Coding-Policies/releases"><img src="https://img.shields.io/github/downloads/TaskPuppyNatani/TPK-AI-Coding-Policies/total?style=flat-square&amp;label=asset%20downloads&amp;color=00B8D9" alt="Total GitHub release asset downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/TaskPuppyNatani/TPK-AI-Coding-Policies?style=flat-square&amp;label=license&amp;color=39D353" alt="MIT License"></a>
  <a href="https://github.com/TaskPuppyNatani/TPK-AI-Coding-Policies/stargazers"><img src="https://img.shields.io/github/stars/TaskPuppyNatani/TPK-AI-Coding-Policies?style=flat-square&amp;label=stars&amp;color=7B3FE4" alt="GitHub stars"></a>
  <a href="https://github.com/TaskPuppyNatani/TPK-AI-Coding-Policies/forks"><img src="https://img.shields.io/github/forks/TaskPuppyNatani/TPK-AI-Coding-Policies?style=flat-square&amp;label=forks&amp;color=00B8D9" alt="GitHub forks"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/status-experimental%20pre--release-39D353?style=flat-square" alt="Experimental release status"></a>
</p>

<sub>Asset downloads counts GitHub release assets only (not source archive downloads).</sub>

</div>

---

## Overview

TPK AI Coding Policies is designed to help AI coding agents work efficiently, responsibly, and within clearly defined engineering boundaries.

Rather than maximizing agent activity or minimizing token consumption at the expense of correctness, these policies focus on achieving the best result for the total effort invested.

The goal is not to make AI coding agents do less work.

**The goal is to make them do less unnecessary work.**

## Available Policies

| Codex | Gemini | Local LLM |
| :---: | :---: | :---: |
| OpenAI Codex and compatible workflows | Gemini-based coding agents | Locally hosted language models and compatible agent harnesses |
| Explicitly authorized alternate worker models or allowlists permitted | Explicitly authorized alternate Gemini routes or allowlists permitted | Same verified local checkpoint and variant (including quantization when applicable) |
| [Open Codex policy →](policies/TPK-AI-Coding-Policy-Codex-v1.0.md) | [Open Gemini policy →](policies/TPK-AI-Coding-Policy-Gemini-v1.0.md) | [Open Local LLM policy →](policies/TPK-AI-Coding-Policy-Local-LLM-v1.0.md) |

Each policy shares a common engineering philosophy while accounting for the capabilities and limitations of its intended environment.

By design, the Codex and Gemini policies permit explicitly authorized alternate worker models or allowlists, whereas the Local LLM policy intentionally restricts subagents to the same verified local model checkpoint and variant (including quantization when applicable) as the primary agent.

## Core Features

- **Delta-first investigation:** Focus on relevant changes before expanding investigation.
- **Risk-based verification:** Scale testing and review according to engineering risk.
- **Controlled delegation:** Use subagents when they provide concrete value.
- **Verified model routing:** Prevent unauthorized or unverified model substitutions.
- **Scope discipline:** Avoid unrelated changes and speculative refactoring.
- **Evidence reuse:** Preserve valid findings and avoid redundant investigation.
- **Pre-seal review:** Resolve consequential findings before declaring work complete.
- **Transparent reporting:** Report actual verification, timing, delegation, and usage telemetry.
- **Explicit stop conditions:** Finish when the acceptance criteria are satisfied.
- **Git safety:** Protect existing work and respect repository-operation permissions.

## SwarmPup

SwarmPup is an optional, explicitly activated agent orchestration skill designed for complex engineering tasks that benefit from multiple independent workstreams. Its public edition is documented in [`skills/swarmpup/README.md`](skills/swarmpup/README.md) and [`skills/swarmpup/SKILL.md`](skills/swarmpup/SKILL.md) (with optional OpenAI metadata at [`skills/swarmpup/agents/openai.yaml`](skills/swarmpup/agents/openai.yaml)). It is experimental: live runtime compatibility and policy compliance remain untested.

| Mode | Maximum cumulative subagents per task |
|---|---:|
| Standard operation | 4 |
| SwarmPup explicitly activated | 8 |

These limits are ceilings, not targets. Under SwarmPup, simultaneous active workers are capped at four across hosts; compatible local LLM harnesses start with at most two concurrent workers and scale only after measuring adequate capacity and benefit.

SwarmPup emphasizes:

- Verified native subagent execution.
- Bounded parallel workstreams.
- Independent investigations and reviews.
- Explicit file ownership.
- Controlled concurrency.
- Hardware-aware local inference.
- Centralized integration and final verification.

Installing SwarmPup does not automatically activate it. The user must explicitly invoke it for the current task.

All applicable platform, model, permission, and policy restrictions remain binding.

## Getting Started

### 1. Select a policy

Choose the policy that matches your coding agent or inference environment.

### 2. Configure your agent

Place the selected policy in your project or agent configuration directory.

Reference it from your `AGENTS.md`, equivalent instruction file, or task prompt using the mechanisms supported by your agent harness.

Example:

```markdown
Follow the engineering, delegation, verification,
and reporting requirements defined in:

TPK-AI-Coding-Policy-Codex-v1.0.md
```

Ensure the agent can actually access and read the referenced file.

#### Gemini / Antigravity bootstrap option

In testing on Linux Mint 27 with Antigravity desktop, direct automatic injection of the full Gemini policy (50,771 bytes on disk) was truncated. To instruct Gemini to retrieve all 19 sections in bounded reads, copy [`bootstrap/gemini/GEMINI.md`](bootstrap/gemini/GEMINI.md) to your target workspace root as `GEMINI.md` and place the authoritative Gemini policy at the relative path specified inside it (`policies/TPK-AI-Coding-Policy-Gemini-v1.0.md`).

Preserve any existing user instruction files—do not silently overwrite an existing `GEMINI.md`. See the [Gemini / Antigravity compatibility report](compatibility/Gemini-Antigravity.md) for the observed truncation behavior, installation details, and limitations.

### 3. Configure model restrictions

Review the selected policy's model-routing requirements and configure any approved models or reasoning settings supported by your environment.

Do not assume that an agent harness supports verified model selection or native delegation.

If the required route cannot be verified, continue without subagents.

### 4. Optionally install SwarmPup

The public SwarmPup skill (v1.0, experimental) is included in [`skills/swarmpup/`](skills/swarmpup/README.md). Review [`skills/swarmpup/README.md`](skills/swarmpup/README.md) for installation, bounded first-trial guidance, and limitations, and [`skills/swarmpup/SKILL.md`](skills/swarmpup/SKILL.md) for the complete workflow and route-verification rules.

Live runtime compatibility, skill discovery, routing, concurrency, and policy compliance have not yet been verified on specific hosts. Test in a bounded, read-only trial before broader use.

Explicitly invoke SwarmPup when a sufficiently complex task warrants additional delegation.

## Compatibility

The policies are written in Markdown and are operating-system independent.

They are intended for use on:

- Linux
- Windows
- macOS

Actual tool availability, skill loading, model routing, telemetry, and delegation capabilities depend on the selected agent harness.

A policy cannot grant capabilities that the underlying environment does not provide.

### Observed compatibility matrix

| Policy / Harness | Status | Details |
| --- | --- | --- |
| Gemini / Antigravity desktop (Linux Mint 27, Gemini Helium (Medium) configured selection) | 9/9 behavioral scenarios satisfied with bootstrap (see evidence limitations; real delegation untested) | [Gemini / Antigravity report](compatibility/Gemini-Antigravity.md) |
| Codex | Untested | Pending live compatibility validation |
| Local LLM | Untested | Pending live compatibility validation |

These entries record observed behavioral compatibility rather than platform guarantees, universal model compatibility, or real multi-agent execution.

## Task Reporting

The policies establish a structured end-of-task reporting format:

| Section | Purpose |
|---|---|
| RESULT | Concise task outcome |
| CHANGES | Meaningful changes performed |
| VERIFICATION | Tests and checks actually executed |
| SCOPE | Investigation boundaries and remaining uncertainty |
| SUBAGENTS | Actual delegation count, models, and purposes |
| NATIVE EXECUTION HANDOFF / MODEL OFFLOADING *(when applicable)* | Native routing, handoff, or built-in offloading authorization, classification, and evidence (Gemini and Local LLM workflows) |
| TIME | Observed task duration and timestamps |
| USAGE | Available usage and resource telemetry |

Unavailable information must be reported as unavailable rather than estimated or fabricated.

## Design Philosophy

Effective AI-assisted engineering should be:

- Narrow enough to understand.
- Broad enough to be correct.
- Verified enough to trust.
- Stopped when complete.

More agents do not automatically produce better results.

More tests do not automatically provide greater confidence.

More tokens do not automatically produce better engineering.

Every additional action should serve a meaningful purpose.

## Customization

Users are encouraged to adapt these policies to their own engineering environments, hardware, models, budgets, and project requirements.

When modifying the policies, preserve internal consistency between delegation limits, model verification, permissions, and reporting requirements.

## Limitations

These policies are behavioral instructions, not a technical enforcement or security sandbox.

Compliance depends on the capabilities and instruction-following behavior of the underlying model and agent harness.

The policies have been developed through practical experimentation with AI-assisted engineering workflows. They do not guarantee correctness, security, reduced token consumption, or improved performance.

## Contributing

Feedback, improvements, compatibility reports, and reproducible evaluation results are welcome.

When proposing changes, explain the problem being addressed, the intended behavior, and any relevant verification evidence.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Author

**TaskPuppyNatani**

[GitHub](https://github.com/TaskPuppyNatani)

---

<div align="center">

**TPK AI Coding Policies**

*Efficient by design. Accountable by principle.*

</div>
