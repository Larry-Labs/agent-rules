<p align="center">
  <img src="./docs/assets/agent-rules.svg" width="100%" alt="Agent Rules">
</p>

<p align="center"><strong>One Markdown file for consistent engineering practices across AI coding agents.</strong></p>

<p align="center">
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0f897b?style=flat-square"></a>
  <a href="./AGENTS.md"><img alt="Format: AGENTS.md" src="https://img.shields.io/badge/format-AGENTS.md-316fba?style=flat-square"></a>
  <a href="./scripts/"><img alt="Sync: Bash and PowerShell" src="https://img.shields.io/badge/sync-Bash%20%2B%20PowerShell-525b79?style=flat-square"></a>
</p>

<p align="center">
  English · <a href="./README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="./AGENTS.md">Read the rules</a> · <a href="#quick-start">Quick start</a> · <a href="#other-agents">Other agents</a>
</p>

## Why Agent Rules?

A passing build tells you the code compiles. It says little about whether a device can record audio after waking from sleep. [Agent Rules](./AGENTS.md) gives coding agents a shared way to decide what to investigate, when to ask for permission, and how to report what they actually verified.

- **Autonomy by default.** Follow project conventions for routine decisions. Bring consequential trade-offs to the user.
- **Explicit permissions.** Ask before committing, deploying, or making destructive changes unless the user already authorized the specific action.
- **Evidence at handoff.** Distinguish local tests, deployment, hardware checks, and user acceptance. Keep failures and untested cases visible.

## Methodology

Agent Rules is an independent synthesis of established practices for coding agents. It is informed by:

- [OpenAI Codex prompting](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide), which emphasizes separating general instructions from task details, defining constraints, running relevant checks, and reporting evidence.
- [OpenAI Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex), which treats a complex task as a completion contract with an outcome, verification surface, constraints, and boundaries.
- [GitHub Copilot custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-copilot-overview), which recommends repository-aware instructions for architecture, conventions, build commands, and tests.
- [GitHub's customization guidance](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/customizations/comparing-customizations), which recommends keeping persistent instructions minimal and moving specialized workflows into skills or custom agents.
- [Google Cloud's production agent guidance](https://cloud.google.com/blog/products/ai-machine-learning/a-devs-guide-to-production-ready-ai-agents), which covers trajectory evaluation, permissions, observability, and staged rollout from sandbox to production.

The resulting approach combines outcome-based execution, layered instructions, least-privilege operations, and evidence-based verification. It is adapted for cross-tool use and reflects independent engineering judgment.

> These references are sources of publicly documented practices. Agent Rules is not affiliated with, sponsored by, or endorsed by OpenAI, GitHub, or Google Cloud.

## Quick start

For **Codex on macOS or Linux**, review [`AGENTS.md`](./AGENTS.md) and install it in the default global directory.

```bash
git clone https://github.com/Larry-Labs/agent-rules.git
cd agent-rules
mkdir -p ~/.codex
cp -i AGENTS.md ~/.codex/AGENTS.md
```

> [!NOTE]
> Already have global instructions? Answer `n` at the overwrite prompt, then run `diff -u ~/.codex/AGENTS.md AGENTS.md` to decide what to merge.

Start a new session. Ask *“Which actions require my approval in this project?”* to check how the agent interprets your rules.

## In practice

**Task** — Fix audio capture after resume. Run local tests and leave the device untouched.

| Stage | Example of a useful handoff |
| :--- | :--- |
| Reproduced | The resume test failed when the input stream reopened before the device was ready. |
| Changed | Moved stream initialization after the device-ready signal. |
| Verified locally | The regression test now passes. The build succeeds. |
| Still open | Recording on hardware remains unverified. No firmware was deployed. |

This example illustrates the reporting standard. The project’s own tests and acceptance criteria determine what counts as complete.

## Other agents

The optional sync scripts copy the same rules to tool-specific files, including `CLAUDE.md` and `GEMINI.md`. Preview the destinations first.

| Platform | Preview | Options |
| --- | --- | --- |
| macOS / Linux | `bash scripts/sync.sh --dry-run` | [Bash](./scripts/sync.sh) |
| Windows | `.\scripts\sync.ps1 -DryRun` | [PowerShell](./scripts/sync.ps1) |

A full sync can overwrite instructions for multiple tools. Review the target list and back up any customizations before applying it.

## Customization

Keep shared engineering practices in the global file. Put build commands, architecture constraints, and hardware requirements in the project's own `AGENTS.md`. Define the outcome and acceptance criteria in each task.

Instructions guide behavior. Use sandboxing, tool permissions, and repository controls to enforce access restrictions.

## Contributing

Propose a rule with a concrete failure case, the smallest wording change that addresses it, and a task that demonstrates the difference. Keep the English and Chinese guides in sync.

## License

[MIT](./LICENSE) · Adapted from [Anbeeld/AGENTS.md](https://github.com/Anbeeld/AGENTS.md).
