# agent-rules

Minimal, practical rules for AI coding agents. More autonomy, clear boundaries, verifiable results.

为 AI 编程助手设计的精简工程规范。更多自主权，明确的安全边界，可验证的结果。

[AGENTS.md](./AGENTS.md) is the shared instruction file. It lets agents choose how to work while making permissions and evidence explicit.

## How the rules work

- **Decide routine details independently.** Follow project conventions. Ask when an unresolved choice materially affects behavior, compatibility, cost, or safety.
- **Choose the workflow to fit the task.** Use plans and subagents when they help. Keep changes small and investigate failures before retrying.
- **Respect permissions.** Protect secrets. Require explicit authorization for destructive actions, external writes, deployments, and Git commits.
- **Verify the outcome.** Report what was tested and what remains unknown. Distinguish a successful build from a real-device test or user acceptance.
- **Communicate clearly.** Lead with the result, distinguish facts from assumptions, and reply in plain Chinese when the user writes Chinese.

## Install for Codex

From the repository root, copy the rules to the default global location. The command prompts before replacing an existing file.

```bash
mkdir -p ~/.codex
cp -i AGENTS.md ~/.codex/AGENTS.md
```

If you already maintain custom instructions, review the differences and merge the rules you want to keep. Start a new Codex session after updating the file.

## Keep global rules small

Keep project commands, architecture, and deployment details in each project's own `AGENTS.md`. Use skills for repeatable workflows. Add a global rule when a recurring problem warrants it, then check its effect on real tasks.

Adapted from [Anbeeld/AGENTS.md](https://github.com/Anbeeld/AGENTS.md) under the [MIT License](./LICENSE).
