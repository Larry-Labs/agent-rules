<p align="center">
  <img src="./docs/assets/agent-rules.svg" width="100%" alt="Agent Rules">
</p>

<p align="center"><strong>一份 Markdown 文件，让不同的 AI 编程助手遵循同一套工程规范。</strong></p>

<p align="center">
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0f897b?style=flat-square"></a>
  <a href="./AGENTS.md"><img alt="Format: AGENTS.md" src="https://img.shields.io/badge/format-AGENTS.md-316fba?style=flat-square"></a>
  <a href="./scripts/"><img alt="Sync: Bash and PowerShell" src="https://img.shields.io/badge/sync-Bash%20%2B%20PowerShell-525b79?style=flat-square"></a>
</p>

<p align="center">
  <a href="./README.md">English</a> · 简体中文 &nbsp;|&nbsp; <a href="./AGENTS.md">查看规则</a> · <a href="#快速开始">快速开始</a> · <a href="#其他编程助手">其他编程助手</a>
</p>

## 为什么用 Agent Rules？

编译通过了，设备从休眠中唤醒后就能正常录音吗？要回答这个问题，还得在设备上实际录一段音频。[Agent Rules](./AGENTS.md) 帮助编程助手判断该查到哪一步、什么时候需要授权，以及如何说明验证结果。

- **常规决策自主处理。** 遵循项目已有约定，遇到影响行为、兼容性、安全或成本的重要取舍时再询问。
- **关键操作明确授权。** 提交代码、部署或执行破坏性操作前，确认用户已授权该具体操作。
- **交付结论有据可查。** 分清本地测试、部署、实机验证和用户验收，如实说明失败项和未验证的部分。

## 方法论来源

Agent Rules 是一套独立整理的跨工具工程规范，参考了几类公开的主流实践：

- [OpenAI Codex 提示词指南](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide)，强调区分通用指令与具体任务，明确约束，执行相关检查，并报告实际证据。
- [OpenAI Codex Goals 方法](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)，把复杂任务看成一个完成契约，明确目标、验证依据、约束和边界。
- [GitHub Copilot 项目指令](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-copilot-overview)，建议使用仓库级上下文说明架构、项目约定、构建命令和测试方法。
- [GitHub Copilot 定制能力指南](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/customizations/comparing-customizations)，建议保持持久化指令简洁，把专门流程放入 Skill 或 Custom Agent。
- [Google Cloud 生产级 Agent 指南](https://cloud.google.com/blog/products/ai-machine-learning/a-devs-guide-to-production-ready-ai-agents)，关注行动轨迹评估、权限控制、可观测性，以及从 Sandbox 到生产环境的分阶段发布。

我们将这些实践归纳为四个原则：结果导向、分层指令、最小权限和基于证据的验证。最终内容经过独立取舍，面向多种 AI 编程工具使用。

> 以上链接是公开方法论的参考来源。Agent Rules 与 OpenAI、GitHub、Google Cloud 均无隶属、赞助或官方背书关系。

## 快速开始

在 **macOS 或 Linux** 上使用 **Codex** 时，先阅读 [`AGENTS.md`](./AGENTS.md)，再安装到默认全局目录。

```bash
git clone https://github.com/Larry-Labs/agent-rules.git
cd agent-rules
mkdir -p ~/.codex
cp -i AGENTS.md ~/.codex/AGENTS.md
```

> [!NOTE]
> 已经有全局规则？看到覆盖提示时输入 `n`，再运行 `diff -u ~/.codex/AGENTS.md AGENTS.md`，按需合并。

开启新会话，问一句「在这个项目里，哪些操作需要我授权？」检查助手如何理解当前规则。

## 交付示例

**任务**　修复设备唤醒后无法录音的问题。只运行本地测试，不操作设备。

| 阶段 | 交付时说明什么 |
| :--- | :--- |
| 复现问题 | 唤醒测试失败。设备尚未就绪，程序就尝试重新打开音频输入流。 |
| 修改内容 | 收到设备就绪信号后再初始化音频输入流。 |
| 本地验证 | 原先失败的回归测试已通过，编译成功。 |
| 待验证 | 未向设备部署固件，唤醒后能否实际录音仍需实机验证。 |

以上为示例。实际任务是否完成，取决于项目测试结果和用户的验收标准。

## 其他编程助手

仓库提供可选的同步脚本，可以将同一份规则复制到不同工具使用的文件中，包括 `CLAUDE.md` 和 `GEMINI.md`。先预览将要写入的位置。

| 平台 | 预览命令 | 脚本 |
| --- | --- | --- |
| macOS / Linux | `bash scripts/sync.sh --dry-run` | [Bash](./scripts/sync.sh) |
| Windows | `.\scripts\sync.ps1 -DryRun` | [PowerShell](./scripts/sync.ps1) |

完整同步可能覆盖多个工具的现有指令。执行前请核对目标列表，备份自定义内容。

## 如何定制

全局文件只保留跨项目通用的工程规范。编译命令、架构约束和硬件要求写在项目自己的 `AGENTS.md` 中。具体任务要达到什么结果、如何验收，在下达任务时说明。

指令用于引导助手的行为。实际访问权限仍需通过沙箱、工具权限和仓库设置来控制。

## 参与贡献

建议新增规则时，请提供一个具体的失败案例、能解决问题的最小改动，以及可以验证改动效果的任务。修改说明文档时，请同步更新中英文版本。

## 许可证

采用 [MIT 许可证](./LICENSE)，基于 [Anbeeld/AGENTS.md](https://github.com/Anbeeld/AGENTS.md) 改编。
