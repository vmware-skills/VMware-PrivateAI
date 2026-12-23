<!-- mcp-name: io.github.vmware-skills/vmware-privateai -->

MCP 接入：[定位、连接方式、安全与审计指南](https://github.com/vmware-skills/marketplace/blob/main/docs/mcp-guide-CN.md)。

# VMware-PrivateAI

<!-- weekly-highlights:2026-12-07:start -->
## 本周更新 — 2026 年 12 月 7–13 日

以下区分截至本次更新时的主线改动与已发布内容。

- 主线仅补测试：连续 SIGINT/SIGTERM 必须只登出一次、完成清理，并保留第一个信号的退出状态。
- 本周没有运行时功能变更或新包发布，也没有新增 GPU、vGPU、DirectPath 或 PAIS 验收证据。

详见[发布说明](RELEASE_NOTES.md)。
<!-- weekly-highlights:2026-12-07:end -->

<a id="readme-overview"></a>

部署前，先检查 GPU 就绪情况与 VMware Private AI 资源。

[English](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/README.md) · 简体中文

社区维护 · MIT 开源 · 非 VMware/Broadcom/NVIDIA 官方产品。

[![24 秒调查示意演示](https://raw.githubusercontent.com/vmware-skills/marketplace/main/assets/demos/vmware-skills-zh.gif)](https://github.com/vmware-skills/marketplace/releases/download/demos-2026-11-13-operations/vmware-skills-zh.mp4)

GIF 使用合成数据；视频包含脱敏的历史截图。[下载家族 AI 配音介绍（约 3 分钟）](https://github.com/vmware-skills/marketplace/releases/download/demos-2026-11-13-operations/vmware-skills-zh.mp4)

<a id="readme-capabilities-and-workflows"></a>

## 能解决什么问题？

- 检查 GPU/vGPU 清单、配置与利用率。
- 查询受支持的 PAIS 目录与模型资源。
- 进行本地规格估算与隔离包检查。

<a id="readme-quick-start"></a>

## 快速开始

安装已发布 CLI，并查看可用命令：

```sh
uv tool install vmware-privateai==2.5.5
vmware-privateai --help
```

需要 uv 与 Python >=3.11。远程查询前，在本地配置目标与凭据。[配置指南](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/skills/vmware-privateai/references/setup-guide.md)。

完成本地配置后可一键安装：[Claude Desktop 扩展（.mcpb）](https://github.com/vmware-skills/VMware-PrivateAI/releases/download/v2.5.5/vmware-privateai-2.5.5.mcpb) · [在 VS Code 中安装](https://insiders.vscode.dev/redirect/mcp/install?name=vmware-privateai&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22--from%22%2C%22vmware-privateai%3D%3D2.5.5%22%2C%22vmware-privateai-mcp%22%5D%7D)。两者运行同一个固定的 2.5.5 版本。桌面扩展默认只提供只读工具，需要写操作时把“Tools to offer”改为 `all`。

Agent 宿主安装见本模块的[配置指南](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/skills/vmware-privateai/references/setup-guide.md)，以及 [Cursor、Codex、Gemini CLI、Cline 与本地模型示例](https://github.com/vmware-skills/marketplace/blob/main/docs/agent-hosts-CN.md)。WorkBuddy 用户可在 [SkillHub](https://skillhub.cn) 搜索 `vmware-privateai` 安装技能，并按 [WorkBuddy 说明](https://github.com/vmware-skills/marketplace/blob/main/docs/agent-hosts-CN.md#workbuddy) 注册 MCP。

选模型可用[共享模型自测流程](https://github.com/vmware-skills/marketplace/blob/main/model-fit/RUNNER-CN.md)：统一任务、复核质量与安全，再按任务组选择最小已测通过配置；不代表生产质量保证。

<a id="readme-safety-and-audit"></a>

## 使用边界

包含 GPU 分配及相关敏感 VM 操作。未知 API 响应保持未知；PAIS 真机验证限制及 Python 3.11+ 要求见文档。

<a id="readme-mcp-configuration"></a> <a id="readme-troubleshooting"></a> <a id="readme-reference"></a>

## 详细文档

- [能力范围](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/skills/vmware-privateai/references/capabilities.md)
- [CLI 用法](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/skills/vmware-privateai/references/cli-reference.md)
- [详细用法与架构](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/skills/vmware-privateai/references/detailed-guide-CN.md)
- [MCP 启动配置](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/.mcp.json)
- [唯一技能指令正本](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/skills/vmware-privateai/SKILL.md)

<a id="readme-companion-skills"></a>

属于 [VMware Skills 家族](https://github.com/vmware-skills/marketplace/blob/main/README-CN.md)：15 个 skill、14 个 MCP server 与一个共享 Policy 库。如果对你有用，欢迎 Star 家族门户。

<a id="readme-license"></a>

[问题与反馈](https://github.com/vmware-skills/VMware-PrivateAI/issues) · [MIT](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/LICENSE)

## MCP 结果契约

支持 offset 的列表提供 `next_offset`，值为 null 时停止翻页，不要用 `truncated` 循环。失败调用由 Policy 1.26.0 提供 `structuredContent.vmware_error`。保留原有文本、旧标记、成功值与确认机制。详见[契约说明](https://github.com/vmware-skills/VMware-PrivateAI/blob/main/skills/vmware-privateai/references/mcp-result-contract-CN.md)。

测试：[本地测试与验收边界](TESTING-CN.md)。
