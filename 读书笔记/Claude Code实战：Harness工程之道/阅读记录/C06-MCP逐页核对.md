# C06 MCP 逐页核对

阅读方式：已登录微信读书阅读器，可视正文连续滚动，有重叠；以下是概念记录而非全文转存。

## 导入、6.1—6.7.1
- Jira P1分布需求引出客户端与外部数据的标准连接。M×N专用适配器→M+N协议端点；5客户端100数据源500→105是理想接口开发数量，不是总安全/业务成本变为105。
- 6.1 历史：书载2024-11推出、2025-12捐AAIF与生态数量，作为作者时点，不声称已实时验证增长数据。
- 6.2 JSON-RPC 2.0客户端—服务端。Claude Code客户端发现能力/构造请求/处理响应，独立server包装数据库/API/文件；借鉴LSP消息设计。图6-1盒子可读，部分连线缺失；6-2同样。
- 三种核心能力：Tools可调用函数（名称/描述/input schema/返回，可能副作用）；Resources URI式只读内容；Prompts复用模板。只读查询也可作为tool，因此不能用是否只读完全区分；具体客户端呈现和控制机制各异。
- 6.3 stdio启动本地子进程，stdin/stdout JSON-RPC；远程推荐HTTP，支持认证；旧HTTP+SSE迁移。stdio的server仍可联网，不意味着整个处理离线或自动最高安全；Streamable HTTP也能以SSE流返回，不能把所有SSE都叫弃用。
- 6.4 claude mcp add/list/test/remove示例（test命令需查当前CLI）；项目根.mcp.json示例mcpServers→name→command/args/env，远程type/url/headers。环境替换${VAR}及${VAR:-default}，引用不把密钥写仓库；.env不一定自动加载。书把各scope都说操作.mcp.json、用户~/.claude目录、凭证写settings.local.json，均待现行文档纠正。
- 6.5 PostgreSQL统计订单示例，最关键只读数据库账户，不能靠提示词阻止INSERT/UPDATE/DROP。结果月份/统计值是书中示例，非用户真实数据库。
- 6.6 TS示例McpServer+StdioServerTransport+Zod，内存todos，tool_add/list，stats资源，stderr日志；工具描述用于选对，schema运行时校验用于参数形状（不等于业务授权），stderr保护协议。内存示例重启丢失、随机ID不保证全局唯一。Python代码使用Server.tool且generate_id未定义，不能直接当完整可运行SDK工程；需对官方SDK版本校验。
- 6.7.1 表filesystem/fetch/postgres/memory/git，书列旧npx名称；当前维护状态、发行来源和启动方式必须单独验证，不直接推荐执行。

## 6.7.2—章末（阅读完成）
- 第三方表 GitHub/Notion/Sentry/Context7/Bytebase DBHub，协议标签为书中时点。全栈组合filesystem/fetch/github/database，说明多个工具如何串联分析→工单→文档获取，不代表用户授权这些外发操作。
- 6.8 三层书中设计：首次连接批准、工具级确认、远程OAuth令牌过期/刷新；但6.10又讲管理员预授权，故“首次强制无法绕过”本身有场景例外。只读查询也涉及敏感数据传输，不能只按是否写操作决定风险。
- 风险：提示注入、组合权限（读文件＋发邮件导致外泄）、冒名工具；可信来源是起点而非充分保证，数据库最小权限、env凭证、工具边界不可省略。
- 6.9 厨房（MCP有能力）＋菜谱（Skill策略）：Sprint要求→识别Skill→get_sprint→list_issues(P1)→get_issue_details→按模板报告。图6-3全部流程块与内部箭头可读，顶层部分箭头缺失。Skill并不新建权限。
- 6.10 managed-mcp.json/企业后台集中预配和审批，必须核对当前支持模式；既减少重复配置也集中审计，不能认为管理即自动安全。
- 6.11 调试 list/test/--mcp-debug（后两项待核对）；输出书中警告10000/截断25000，MAX_MCP_OUTPUT_TOKENS；优先LIMIT/聚合减少数据，再决定上限，截断必须暴露而不能当完整结果。
- 故障表：启动错查command/args/工作目录；超时MCP_TIMEOUT毫秒；认证查环境/失效刷新；截断缩小查询；JSON错误让stderr诊断、stdout仅协议。
- 章末3题：自己的数据源配置；直接粘贴数据 vs MCP何时更好；内部工具的MCP核心能力＋Skill业务流程。

覆盖：导入、6.1—6.11，所有表格、TS/Python示例、总结与3题已逐屏读取。源码为教学示意，未执行或宣称通过SDK编译。部分原图箭头空白见各节说明。
