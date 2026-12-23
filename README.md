# Tesslume Job · 简历匹配 Skill

[官网](https://tesslume.aiappserver.cn/) · [安全与隐私](https://tesslume.aiappserver.cn/security) · [接入文档](https://tesslume.aiappserver.cn/docs) · [核验清单](https://tesslume.aiappserver.cn/security.json)

**查询岗位只需要远程 MCP。** [we-resume-match](we-resume-match/SKILL.md) 为需要简历匹配和推荐排序的用户提供可选指引。仓库公开的是这份指引、配置示例和它的发布材料，不含远程服务端或其他 Skill。

## 接入与数据

1. 在支持 Streamable HTTP 的客户端核对地址 `https://tesslume.aiappserver.cn/mcp`，确认是否连接。
2. 在[首页接入区](https://tesslume.aiappserver.cn/#agent-access)单独复制访问凭证，只填入客户端的私密 Bearer 字段。不要发送到对话或提交到 Git。
3. 通过 `tools/list` 核对工具，再用 `get_stats` 验证。无需下载文件、授权读取简历或上报安装事件。

岗位库只读。服务会记录查询参数、结果摘要、用量和相关标识。不要把简历原文、附件、联系方式或证件信息放进工具参数。客户端和模型如何处理本地文件与对话，取决于各自的数据政策。详见[权限、入参和卸载说明](we-resume-match/references/install.md)。

## 核对可选安装包

先阅读 [Skill 原文](we-resume-match/SKILL.md)。[版本目录](versions/0.1.22/)中有 ZIP、分离签名、允许的签名者和校验值。仅核验该目录中的匹配包。不要把 GitHub 自动生成的仓库源码压缩包当作此文件。

签名密钥类型为 Ed25519。首次核验时，请用已信任的渠道确认发布者与下方公钥指纹。指纹有变更、来源不明或文件不匹配时请停止安装。

```text
SHA256:EVylrmmAK1Oxr4NT8EYPmNhWFTtqbZnpls3/aHZc35U
```

在版本目录中使用支持 SSH 签名验证的 OpenSSH。以下命令只检查文件，不执行包内指令。

```sh
shasum -a 256 -c SHA256SUMS
ssh-keygen -Y verify -f tesslume-job.allowed_signers -I tesslume-job -n tesslume-job-skill -s we-resume-match.zip.sig < we-resume-match.zip
```

Windows 用户可在 PowerShell 中运行 `Get-FileHash .\we-resume-match.zip -Algorithm SHA256` 并与 `SHA256SUMS` 比对。若已安装支持签名验证的 OpenSSH，可在命令提示符（cmd.exe）中运行上方第二条命令。

签名能核对发布密钥和文件完整性。请另行审阅文档会要求 Agent 执行哪些操作。遇到拦截请保留日志，向[官网微信](https://tesslume.aiappserver.cn/#invite)反馈版本和错误信息，切勿发送凭证或简历。

## 版本记录

- [0.1.22](versions/0.1.22/) · 2026-12-23。首次独立发布签名包。远程连接和可选安装分开，凭证由用户在客户端填写，分析记录、反馈和安装事件需用户授权。
- 此版本以前的历史包不在本仓库签名范围内。若官网显示的版本不同，请等两边版本一致后再验证。
