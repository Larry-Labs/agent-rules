<p align="center">
  <img src="./docs/assets/agent-rules.svg" width="100%" alt="Agent Rules">
</p>

<p align="center">
  <strong>A compact operating model for AI-assisted software engineering.</strong><br>
  Define the outcome. Bound the authority. Verify the work.
</p>

<p align="center">
  <a href="./AGENTS.md"><img alt="AGENTS.md" src="https://img.shields.io/badge/instructions-AGENTS.md-316fba?style=flat-square"></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0f897b?style=flat-square"></a>
  <a href="./scripts/"><img alt="Sync scripts" src="https://img.shields.io/badge/sync-Bash%20%2B%20PowerShell-0f897b?style=flat-square"></a>
</p>

<p align="center">
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./AGENTS.md">Read the instruction set</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#design-principles">Design principles</a>
</p>

# Agent Rules

<code>agent-rules</code> is a small, cross-tool instruction set for AI coding agents.

It defines the working agreement between an engineer and an agent:

- what the agent may decide independently
- which actions require explicit authorization
- how much evidence is required before claiming completion
- how global, project, and task-specific instructions should work together

The repository contains one canonical file, [<code>AGENTS.md</code>](./AGENTS.md), plus optional scripts for synchronizing it to other agent environments.

## Design principles

### 1. Outcome before procedure

Describe the result that should be true when the work is complete. Include the relevant context, boundaries, and verification surface. Leave routine implementation choices to the agent when project conventions and risk make that safe.

### 2. Authority is explicit

Treat repository access, production access, and external-system access as different permissions. Require authorization for destructive actions, deployments, external writes, and commits. Protect secrets throughout the workflow.

Secret detection is a warning and a safety check. Authorized local development may continue through an existing secure mechanism such as an environment variable or approved secret store. Secrets must never be printed, committed, embedded in source, placed in screenshots, or sent to an external service.

### 3. Evidence determines completion

A code change, a passing build, a local test, a deployment, a real-device check, and user acceptance are different states. The final report should claim only what the available evidence establishes.

### 4. Instructions stay layered

Keep cross-project behavior in the global file. Keep architecture, toolchains, commands, and hardware constraints in a project file. Put specialized recurring workflows in skills or task-specific instructions.

### 5. Autonomy has a boundary

The agent should investigate, choose reasonable approaches, recover from ordinary obstacles, and continue authorized work. It should stop when the next step requires a material decision, additional permission, or unavailable evidence.

## Instruction architecture

| Layer | Purpose | Typical content |
| --- | --- | --- |
| Global | Shared engineering behavior | authorization, security, evidence, communication |
| Project | Repository-specific knowledge | architecture, commands, conventions, deployment |
| Task | The current objective | desired outcome, context, boundaries, acceptance criteria |
| Skill | A repeatable specialist workflow | reviews, frontend work, documents, releases |

This separation keeps the global context small and prevents project details from becoming universal rules.

## Execution model

For a non-trivial task, the agent should establish four things before implementation:

~~~text
Outcome       What should be true at the end?
Context       What existing files, systems, and constraints matter?
Boundaries    What must remain unchanged or require authorization?
Verification  What evidence will establish success?
~~~

The agent then investigates proportionally to risk, makes the smallest complete change, runs the strongest practical checks, and reports both verified results and remaining gaps.

## Quick start

Review [<code>AGENTS.md</code>](./AGENTS.md) before installing it globally.

### Codex on macOS or Linux

~~~bash
git clone https://github.com/Larry-Labs/agent-rules.git
cd agent-rules
mkdir -p ~/.codex
cp -i AGENTS.md ~/.codex/AGENTS.md
~~~

If a global instruction file already exists, decline the overwrite prompt and compare the two files before merging:

~~~bash
diff -u ~/.codex/AGENTS.md AGENTS.md
~~~

Start a new session after changing global instructions.

### Other agent environments

The optional sync scripts detect supported global instruction locations and can write the same canonical rules to tool-specific files.

Preview targets before writing:

~~~bash
bash scripts/sync.sh --dry-run       # macOS / Linux
.\scripts\sync.ps1 -DryRun           # Windows PowerShell
~~~

A full sync can replace existing instructions in multiple tools. Review the target list and back up local customizations first.

## A verifiable handoff

A useful completion report makes the evidence and the remaining uncertainty visible:

| Stage | Example |
| --- | --- |
| Reproduced | Resume failed because the input stream reopened before the device was ready. |
| Changed | Moved stream initialization after the device-ready signal. |
| Verified | The regression test and local build pass. |
| Unverified | No firmware was deployed, so physical-device recording remains untested. |

The example is illustrative. Each project defines its own tests and acceptance criteria.

## Methodology and references

This project is an independent synthesis of publicly documented practices:

- **OpenAI** — outcome-oriented Codex workflows, explicit constraints, verification surfaces, and evidence-based completion. See [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) and [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex).
- **GitHub** — repository-aware instructions, scoped customizations, and moving specialized guidance into skills or custom agents. See [Customize Copilot for your project](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-copilot-overview) and [Comparing Copilot customizations](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/customizations/comparing-customizations).
- **Google Cloud** — trajectory evaluation, permissions, observability, and staged rollout for production agents. See [A developer's guide to production-ready AI agents](https://cloud.google.com/blog/products/ai-machine-learning/a-devs-guide-to-production-ready-ai-agents).

The project combines these ideas with independent engineering judgment for cross-tool use. The cited companies are sources of public practices. <code>agent-rules</code> is not affiliated with, sponsored by, or endorsed by OpenAI, GitHub, or Google Cloud.

## Contributing

Propose a change with:

1. a concrete failure mode or recurring problem
2. the smallest rule that addresses it
3. a representative task that can verify the effect

Keep the instruction set concise. Keep the English and Simplified Chinese documentation aligned.

## License

[MIT](./LICENSE). The initial rule set was adapted from [Anbeeld/AGENTS.md](https://github.com/Anbeeld/AGENTS.md).
