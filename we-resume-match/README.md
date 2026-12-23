# Tesslume Job 简历匹配 Skill

想查岗位、看完整职位描述或获取官网链接，手动连接 Tesslume Job MCP 即可。需要按简历比较岗位、核实技能门槛和安排投递优先级时，可以再选用 `we-resume-match`。它提供一套供 Agent 阅读的匹配流程。

## 先连接岗位库

1. 打开[公开接入说明](https://tesslume.aiappserver.cn/p/connect)，核对[安全与隐私说明](https://tesslume.aiappserver.cn/security)。向 Agent 分享公开说明即可。
2. 在支持 Streamable HTTP 的客户端中手动添加 `https://tesslume.aiappserver.cn/mcp`。如已有相同地址的连接，保留原名称并复用。
3. 在[首页接入区](https://tesslume.aiappserver.cn/#agent-access)点击「复制访问凭证」，直接粘贴到客户端的 Bearer 密钥栏。不要发送到聊天、放进链接或填进示例文件。
4. 用 `tools/list` 核对工具，再用 `get_stats` 验证连接。可以先问「帮我找上海的社招后端岗位，附上官网链接。」无需提供简历。

## 按需启用匹配流程

先核对[机器可读的核验信息](https://tesslume.aiappserver.cn/security.json)，逐项检查下载包和 [SKILL.md](SKILL.md) 中的指令。另请查阅[签名核验方法](https://tesslume.aiappserver.cn/security#verify)。安装和停用步骤见[安装与连接说明](references/install.md)。安装需单独确认，遇到安全拦截或无法确认来源时请暂停。

包内只有三份 Markdown 和两份 JSON 示例。文档指令会影响 Agent 的工具使用，请先阅读。[HTTP 模板](mcp-config.http.example.json)和 [stdio 示意](mcp-config.stdio.example.json)只展示配置结构，无需导入。官网连接使用基于 HTTPS 的 Streamable HTTP。

## 数据和用量

- 搜索会向远程服务发送岗位关键词及筛选条件，查看详情会发送岗位 ID。服务会记录调用、用量和相关标识。岗位库只读，分析记录、反馈及安装事件属于可选写入。
- 匹配由你选择的 Agent 完成。不要向 Tesslume Job MCP 发送简历原文、姓名、联系方式或证件号。如果 Agent 使用云端模型，请另行核对其文件和对话处理规则。
- `search_jobs` 和 `get_job` 按调用计次，`get_stats` 和 `get_my_usage` 免费。想查余额时，直接询问 Agent。详见[查询次数说明](https://tesslume.aiappserver.cn/docs#query-rules)。
- 如需更多查询，可[微信领取邀请码](https://tesslume.aiappserver.cn/#invite)，备注「Tesslume Job 续用」。在首页选择「使用邀请码」，单独复制新凭证并更新原连接的密钥，无需重装 Skill。
