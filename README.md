# Tesslume Job · 简历匹配 Skill

[官网](https://tesslume.aiappserver.cn/) · [安全与隐私](https://tesslume.aiappserver.cn/security) · [接入文档](https://tesslume.aiappserver.cn/docs) · [核验清单](https://tesslume.aiappserver.cn/security.json)

**查询岗位只需要远程 MCP。** [we-resume-match](we-resume-match/SKILL.md) 为需要简历匹配和推荐排序的用户提供可选指引。仓库公开的是这份指引、配置示例和它的发布材料，不含远程服务端或其他 Skill。

## 接入与数据

在[首页接入区](https://tesslume.aiappserver.cn/#agent-access)点击「复制找工作指令」。不填 Key 也可安装和配置，查询时需要有效 Key。**若在「已有 Key」中填写了凭证，复制的指令会包含该凭证，对话可能留存。** 只发给你信任的 Agent。不要将指令、凭证、简历或其他个人资料提交到 GitHub。

首次接入时，可以一次明确授权下列两项操作，也可以只连接 MCP。授权范围不清楚时，Agent 应一次问清，并遵守客户端策略。

1. **连接岗位库**。使用 Streamable HTTP 添加或复用 `https://tesslume.aiappserver.cn/mcp`，用 `tools/list` 和 `get_stats` 验证。凭证仅用于该地址的 Bearer 请求头。无需读取简历或上报安装事件。
2. **安装匹配 Skill**。只有用户明确同意且客户端允许时，才核验官网指令和[核验清单](https://tesslume.aiappserver.cn/security.json)指定的 `we-resume-match` 版本及固定提交。通过下方全部检查后才能安装。核验失败或遇到安全拦截就跳过安装，已授权且可用的 MCP 仍可查岗。续用或已安装时不重装、不覆盖。

不希望凭证进入对话时，请按[手动配置文档](https://tesslume.aiappserver.cn/docs#manual)打开[专用入口](https://tesslume.aiappserver.cn/#manualSetup)，点击「复制访问凭证」，自行粘贴到客户端的 Bearer 私密字段。Agent 不应主动索要凭证。[公开接入说明](https://tesslume.aiappserver.cn/p/connect)不含凭证。

岗位库只读。服务会记录查询参数、结果摘要、用量和相关标识。不要把简历原文、附件、联系方式或证件信息放进工具参数。客户端和模型如何处理本地文件与对话，取决于各自的数据政策。使用新 Agent Key 时，实例 ID、幂等键和推荐 ID 的规则见 [Skill 原文](we-resume-match/SKILL.md)；分析访问凭证只由客户端或宿主隐藏携带，不得放进工具参数、提示词或日志。详见[权限、入参和卸载说明](we-resume-match/references/install.md)。

## 核对可选安装包

**已安装的用户无需重装。** 如果官网仍指定 0.1.23，请使用 [0.1.23 固定提交中的核验说明和文件](https://github.com/robin-shine/tesslume-job-skill/tree/4eb4ec2c7d0c19aac10e671e38fbceae3909a070)。下面的校验值仅适用于 0.1.24。若指令、官网清单和下载文件之间有差异，请暂停安装，保留现有连接。

先阅读 [Skill 原文](we-resume-match/SKILL.md)。[0.1.24 版本目录](versions/0.1.24/)中有 ZIP、分离签名、允许的签名者和校验值。仅核验该目录中的匹配包。不要把 GitHub 自动生成的仓库源码压缩包当作此文件。

0.1.24 的 `we-resume-match.zip` 应与下列 SHA-256 一致。

```text
17edce46f58eb974bacd0e682d0498e292efaabbdadf89f550614b54e5cd3075
```

签名密钥类型为 Ed25519。首次核验时，请通过独立可信渠道确认发布来源与下方公钥指纹。指纹有变更、来源不明或文件不匹配时请停止安装。

```text
SHA256:EVylrmmAK1Oxr4NT8EYPmNhWFTtqbZnpls3/aHZc35U
```

在版本目录中使用支持 SSH 签名验证的 OpenSSH。以下命令只检查文件，不执行包内指令。

```sh
shasum -a 256 -c SHA256SUMS
ssh-keygen -Y verify -f tesslume-job.allowed_signers -I tesslume-job -n tesslume-job-skill -s we-resume-match.zip.sig < we-resume-match.zip
```

Windows 用户可在 PowerShell 中运行 `Get-FileHash .\we-resume-match.zip -Algorithm SHA256` 并与 `SHA256SUMS` 比对。若已安装支持签名验证的 OpenSSH，可在命令提示符（cmd.exe）中运行上方第二条命令。

签名通过后，请确认 ZIP 中只有 [文件清单](we-resume-match/references/install.md)列出的 5 个普通文件，包含 3 份 Markdown 和 2 份 JSON。逐项对照同一固定提交中的源码，审阅全部内容。拒绝额外文件、符号链接、越界或重复路径。切勿执行包内指令来核验包本身。遇到拦截请保留日志，向[官网微信](https://tesslume.aiappserver.cn/#products)反馈版本和错误信息，切勿发送凭证或简历。

## 版本记录

- [0.1.24](versions/0.1.24/) · 2027-01-01。兼容新旧 Agent Key：说明可选实例与幂等字段、外层调用状态、推荐实例 ID 反馈和宿主隐藏分析凭证的边界；查询、匹配和旧 Key 流程不变。
- [0.1.23](versions/0.1.23/) · 2026-12-23。支持一次复制并分别授权连接和可选安装。更新手动配置入口和核验指引，版本字段移入 `metadata` 以兼容 Skill 校验器。
- [0.1.22](versions/0.1.22/) · 2026-12-23。首次独立发布签名包。远程连接和可选安装分开，凭证由用户在客户端填写，分析记录、反馈和安装事件需用户授权。
- 0.1.22 以前的历史包不在本仓库签名范围内。
