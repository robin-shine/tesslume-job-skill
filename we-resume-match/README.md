# Tesslume Job 简历匹配 Skill

查询岗位、查看完整职位描述和官网链接只需要远程 MCP。可选的 `we-resume-match` 0.1.24 提供简历匹配、技能门槛核对和推荐排序指引。本版同时适用于新旧 Agent Key：新 Key 的实例 ID、幂等键、推荐 ID 和隐藏凭证规则见 [SKILL.md](SKILL.md)；缺少这些可选能力时，仍可正常查询岗位。

## 首次接入

1. 在[首页接入区](https://tesslume.aiappserver.cn/#agent-access)点击「复制接入 Prompt」。浏览器会申请或复用试用凭证，也可使用你在「使用邀请码」中填写的码。**这段指令含访问凭证，对话可能留存。** 只发给你信任的 Agent，请勿公开分享。
2. 改动前，Agent 应在同一轮列出两项选择，分别说明连接远程 MCP 和在客户端安装 Skill 的权限。你可以一次明确同意两项，也可以只连接 MCP。仅复制指令不代表批准安装。
3. 确认后，连接或复用 `https://tesslume.aiappserver.cn/mcp`，保留已有连接的名称和工具前缀。使用 `tools/list` 和 `get_stats` 验证。可以先问「帮我找上海的社招后端岗位，附上官网链接。」无需提供简历。

不想让凭证进入对话时，请按[手动配置文档](https://tesslume.aiappserver.cn/docs#manual)打开[专用入口](https://tesslume.aiappserver.cn/#manualSetup)，点击「复制访问凭证」，自行粘贴到客户端的 Bearer 私密字段。Agent 不应主动索要凭证。[公开接入说明](https://tesslume.aiappserver.cn/p/connect)不含凭证。

## 核验可选的匹配 Skill

只有用户明确同意且客户端允许时，才可获取并核验首次接入指令中的 GitHub 固定提交版本。请通过独立可信渠道确认发布来源和签名公钥。访问 GitHub 时不要发送 MCP 凭证、接入 Prompt、简历或其他个人资料。

按[签名核验指引](https://tesslume.aiappserver.cn/security#verify)和[核验清单](https://tesslume.aiappserver.cn/security.json)比对 ZIP 的 SHA-256，验证 Ed25519 签名。包内只能有 3 份 Markdown 和 2 份 JSON。逐项比对文件路径和源码，审阅全部内容，包括 [SKILL.md](SKILL.md)。[HTTP 模板](mcp-config.http.example.json)和 [stdio 示例](mcp-config.stdio.example.json)仅供参考。不要执行包内指令来验证包本身。

全部核验通过后才能安装。无法核验或遇到安全拦截就跳过安装，已授权且可用的 MCP 仍可查岗。请让 Agent 分别报告连接和安装结果。已安装或续用时不重装、不覆盖。详细步骤见[安装与连接说明](references/install.md)。

## 数据和用量

- 搜索会向远程服务发送岗位关键词及筛选条件，查看详情会发送岗位 ID。服务会记录调用、用量和相关标识。岗位库只读，分析记录和反馈属于可选写入；安装或激活事件仅在旧 Key 提供时支持。
- 匹配由你选择的 Agent 完成。不要向 Tesslume Job MCP 发送简历原文、姓名、联系方式或证件号。如果 Agent 使用云端模型，请另行核对其文件和对话处理规则。
- `search_jobs` 和 `get_job` 按调用计次，`get_stats` 和 `get_my_usage` 免费。想查余额时，直接询问 Agent。详见[查询次数说明](https://tesslume.aiappserver.cn/docs#query-rules)。
- 旧 Key 如需更多查询，可[微信领取邀请码](https://tesslume.aiappserver.cn/#invite)，备注「Tesslume Job 续用」。在首页选择「使用邀请码」，填入后重新「复制接入 Prompt」，私发给信任的 Agent 更新同地址连接。手动配置时只需替换原连接的密钥。
- 新 Agent Key 续用时，请打开[官网](https://tesslume.aiappserver.cn/)按页面提示购买或续用，再用新 Key 替换原连接保存的凭证；不要套用旧 Key 的邀请码流程。
