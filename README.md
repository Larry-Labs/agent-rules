# agent-rules

Shared engineering guidelines for AI coding agents, maintained in a single [`AGENTS.md`](./AGENTS.md).

一份可跨项目复用的 AI 编程助手工程规范。明确哪些决定可以自主做、哪些操作需要授权，以及如何用证据说明任务完成到了哪一步。

[Read the rules](./AGENTS.md) · [Install for Codex](#install-for-codex) · [Example](#example-fixing-a-regression) · [License](./LICENSE)

## What the rules cover

Use these instructions to set consistent expectations across repositories while leaving each project in control of its architecture, tooling, and build process.

| Decision | Expected behavior |
| --- | --- |
| What can the agent decide? | Follow local conventions for routine choices. Ask when ambiguity affects behavior, compatibility, security, cost, or reversibility. |
| How much investigation is enough? | Match the investigation to the risk. Trace callers and regression risks before changing shared behavior. |
| When should work be split? | Use subagents when independent review, specialization, or parallel work justifies the coordination cost. Verify their findings. |
| Which actions need approval? | Obtain explicit authorization for destructive actions, external writes, deployments, and Git commits. Never expose secrets. |
| What counts as complete? | Check the requested outcome directly. Report what passed, what failed, and what remains unverified. |

These instructions guide agent behavior. Enforce access restrictions separately through tool permissions, sandboxing, and repository controls.

## Install for Codex

Review [the rules](./AGENTS.md) before applying them globally. For the default Codex directory on macOS or Linux, run the following from a fresh checkout location.

```bash
git clone https://github.com/Larry-Labs/agent-rules.git
cd agent-rules
mkdir -p ~/.codex
cp -i AGENTS.md ~/.codex/AGENTS.md
```

**Already have an `AGENTS.md`?** Answer `n` at the overwrite prompt to keep your file. Compare the two versions with `diff -u ~/.codex/AGENTS.md AGENTS.md` and merge the sections you want.

Start a new session and ask the agent to summarize which actions require approval. To verify an unmodified copy, run `cmp AGENTS.md ~/.codex/AGENTS.md`. A successful comparison produces no output.

### Preview other installation targets

The optional sync scripts detect configuration paths for multiple tools, including Claude Code and Gemini CLI. Preview the destinations before writing any files.

| Environment | Preview command |
| --- | --- |
| macOS / Linux | `bash scripts/sync.sh --dry-run` |
| Windows PowerShell | `.\scripts\sync.ps1 -DryRun` |

Review the [Bash](./scripts/sync.sh) or [PowerShell](./scripts/sync.ps1) script before syncing. A full sync can replace existing instructions across multiple tools.

## Example: fixing a regression

> A device loses its audio input after waking from sleep. Fix the regression and verify that recording resumes. Do not deploy to a device.

The agent can trace the resume path, make a scoped change, and run the available tests. If hardware access requires deployment, the report should make that limit explicit.

**Illustrative completion report**

> Fixed the order in which the audio input reopens after resume. The new regression test failed before the fix and passed afterward. The build passed. Recording on physical hardware remains unverified because deployment was outside the requested scope.

## Adapting the rules

- **Global instructions** capture shared decisions about authorization, evidence, and communication.
- **Project instructions** document local constraints such as supported toolchains, build commands, and hardware requirements.
- **Task prompts** specify the desired outcome, acceptance criteria, and any actions that are out of scope.

When a recurring failure suggests a new rule, try it on a representative task and compare the results before adopting it globally.

## Attribution and license

Adapted from [Anbeeld/AGENTS.md](https://github.com/Anbeeld/AGENTS.md). Distributed under the [MIT License](./LICENSE).
