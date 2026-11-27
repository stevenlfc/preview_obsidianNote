# C05 Hooks逐页核对

来源：https://weread.qq.com/web/reader/99032c10813abb996g010247kd6432e00228d645920e3401 。逐屏阅读覆盖引言与5.1—5.4；后续继续。没有执行书中任何命令或配置。

引言.env误提交导致凭据轮换半日，是作者教学事故。核心区分建议与执行检查，类比中间件前后处理。5.1 Policy与Mechanism分离：CLAUDE.md规则、Skill流程、Hook事件处理。表5-1工作层/触发/约束/控制/类比：记忆认知常加载建议交通牌；Skill认知语义/显式指引手册；Hook执行事件强制路障。事件处理器会运行不等于每项策略正确，也不是所有Hook都能阻止动作。

5.2作者17事件五组，数量是出版状态不是固定永远。会话：SessionStart启动/恢复，CLAUDE_ENV_FILE写export（NODE_ENV=development、DEBUG_LOG=true示例）给后续Bash；SessionEnd终止原因clear/logout/prompt_input_exit，用清理/统计；PreCompact压缩前manual/auto备份。
工具：PreToolUse模型决定工具后实际执行前，allow/deny/updatedInput；例子把rm -rf /tmp/test改加--dry-run，这不是标准GNU rm有效选项，不作为可执行安全例子。PostToolUse成功后不能撤销，additionalContext反馈Lint，后处理格式化，updatedMCPToolOutput替MCP输出；PostToolUseFailure失败反馈/告警；PermissionRequest仅需询问权限时触发可程序allow/deny，与每次调用前不同；UserPromptSubmit用户输入后模型处理前可预处理或加分支背景（作者把它归工具组是分类，不是实际工具事件）。
子智能体：SubagentStart按角色名匹配，不能阻止，可注入背景；SubagentStop可拦停止，输入transcript_path及agent_transcript_path，评估角色交付。正文误称前章第3章子智能体，应为第4章。
完成：Stop模型完成响应，可block要求补工作，不等于会话永久关闭；Notification按permission_prompt/idle_prompt/auth_success分类，自定义提醒，本文未授权发送且未发送。
新事件：TeammateIdle队友闲置、TaskCompleted标完成；ConfigChange审计配置更改；WorktreeCreate/WorktreeRemove工作树自定义创建/清理。阻止维度：作者列PreToolUse、PermissionRequest、UserPromptSubmit、Stop、SubagentStop、TeammateIdle、TaskCompleted、ConfigChange、WorktreeCreate；其余可观测/反馈/副作用，但“只读模式”不等于脚本只能读。三个重点Pre（守门）、Post（反馈）、Stop（交付门控）。具体输出协议与退出码因事件不同需官方核对。

5.3图5-1六来源已读：managed-settings.json、项目settings.json、项目local、用户settings、插件hooks/hooks.json、子智能体frontmatter。作者把企业>项目>项目local>用户>插件>角色称优先级，现行settings通常local优于project，hooks合并与设置优先级不宜混为固定六级覆盖链，需核对。项目共享、local个人、用户跨项目；local默认忽略需检查实际Git而非凭名保证。
配置三层hooks→事件数组→matcher对象→hooks处理器列表；PreToolUse matcherBash command脚本timeout30；Post Write|Edit formatter示例$CLAUDE_FILE_PATH需核对当前输入stdin路径，不能默认为可用环境变量。matcher工具正则、*全部，Stop/Notification/UserPromptSubmit忽略工具matcher，SubagentStart/Stop匹配角色类型。

5.4三处理器command/prompt/agent。command Shell脚本stdin JSON（session_id/tool_name/tool_input等）→stdout JSON决策，退出0成功JSON、2有意阻止stderr反馈、其他错误不阻流程作者描述需按事件核对。作者fail-open好比报警器故障不禁人出入，这是可用性选择而非所有安全策略最佳；关键阻断需处理脚本异常。
prompt一次模型判定，$ARGUMENTS替Hook完整输入JSON，输出ok布尔/reason，例安全评估model claude-haiku-4-5、timeout30，仅适合已有信息可判断。模型安全判定不是确定性保证。
agent多步读文件搜证，例运行单测timeout120，书中最多50轮，与列Read/Grep/Glob及是否真能Bash运行存在能力问题需当前官方核对；输出同ok/reason。
作者选择法则能command不用prompt，能prompt不用agent，按判断深度换灵活性与成本，确定规则可靠也要建立在正确规则/解析。图5-2文字标题可见，中间图形基本空白，未读到完整布局。

## 5.5—5.8.1：输出协议、安全脚本、质量闭环（逐屏续读）
- 5.5 区分旧顶层 decision/reason 与 PreToolUse 的 hookSpecificOutput：事件名、permissionDecision（allow/deny/ask）、permissionDecisionReason、additionalContext。顶层 continue、stopReason、suppressOutput、systemMessage 的用途不同；书中“所有事件均支持 additionalContext”需要按现行事件文档核对，不能抹平差异。
- 5.6.1 Bash 防护：stdin JSON → jq 提取 command → 遍历危险模式 → deny；调试写 stderr。示例把 curl.*|sh 当成字符串包含匹配，实际不会获得正则含义；命令字符串黑名单也不能覆盖空格、变量、别名等变形。示例同时 stdout JSON 与 exit 2，应核对 exit 2 时 JSON 是否被忽略。
- 5.6.2 Write|Edit 文件保护：从 tool_input.file_path 取路径，分别检查目录片段（.git/.ssh/node_modules）、文件名（.env/credentials/secrets/密钥）、扩展名（pem/key/p12/pfx）。这是演示规则；其他工具修改、符号链接、路径规范化仍需考虑。返回 allow 不等于安全隔离。
- 5.6.3 PostToolUse 审计：按日期写 .claude/logs，记录时间、工具名、tool_input；没有记录结果、失败事件及完整身份，也不自动完成秘密脱敏。5.6.4 将两种 PreToolUse 与一个 PostToolUse 集成 settings.json。书中“全量”限定于该事件捕获的调用。
- 5.7.1 根据扩展名选 Prettier/Black/gofmt，用 command -v 检查依赖，缺失则跳过，体现非关键格式化的优雅降级；必须区别安全检查是否也应放行。
- 5.7.2 Lint 结果经 additionalContext 返回模型形成修改→检查→反馈→修复。原例 LINT_RESULT=$(npx eslint ... 2>&1) || true 后再检查 $?，此时状态已被 true 覆盖，失败分支无法正确进入；应保存退出码。原例手拼 JSON 也需要结构化转义。Lint 通过只说明规则通过，不能证明业务正确。
- 5.7.3 Stop 测试门禁：按 package.json/pyproject.toml/pytest.ini/go.mod 选测试；失败 decision:block + reason，保留前50行输出；stop_hook_active=true 时放行以防循环。这个终止策略意味着第二次仍失败也可能停下，不能宣称永远阻止未通过的交付；要显式报告未通过并控制重试次数。
- 5.8.1 子智能体 Frontmatter Hook 将规则绑定特定角色和生命周期，避免全局拦截每个 Bash；db-reader 示例 PreToolUse 做 SQL 检查、Stop prompt 检查 PII。仅正文说只读不足以限制数据库权限，应叠加账户权限与结构化查询控制。

## 5.8.2—章末（正文阅读完成）
- SubagentStart 按角色 matcher 给 code-reviewer 注入团队编码标准。SubagentStop 从 agent_transcript_path 读完整交互，例子找 issue/问题/bug 与建议词，发现问题而无建议则 block。关键词检查只能证明词出现，不能证明每个问题均有可行建议。
- 三层：Frontmatter 内部自检、SubagentStart 外部注入、SubagentStop 外部验收。
- 5.9 async:true + timeout:300，仅 command；结果在后续轮次交付，不能阻止已继续的当前操作；用于日志/非关键审计，不用于需即时拒绝的安全门禁。
- 5.10 表5-2列 CLAUDE_PROJECT_DIR、CLAUDE_SESSION_ID、CLAUDE_TOOL_NAME、CLAUDE_FILE_PATH、CLAUDE_ENV_FILE（仅SessionStart）、CLAUDE_NOTIFICATION（仅Notification）。前三种事件信息不能直接假定都有环境变量，需从官方 stdin JSON 核对。
- 调试三步：诊断 stderr；模拟 JSON 输入执行脚本（不执行 JSON 内的危险 command）；claude --debug 查看匹配/耗时/结果。Shell 欢迎 echo 污染 stdout，需仅交互 Shell 输出。书说启动捕获配置快照，改后 /hooks 确认或重启，现行行为需验证。
- 5.11 设计三维：何时（事件）/如何判断（command→prompt→agent）/影响谁（位置）。先审计观察数日→依据实际高风险加 PreToolUse→渐进收紧保留审计；团队共享规则需协商，拒绝必须清楚解释，监控误拦截。
- 小结17事件和3处理器为书中版本计数。prompt/agent 依然依赖模型判断；执行点由系统触发不代表判断100%确定，也不代表完全不能绕过。
- 章末4题：选一个粗心事故设计事件/类型/matcher/条件；Stop vs CI；Pre阻止与Post不可撤销的不对称；全局vs角色Frontmatter配置。

覆盖：导入与5.1—5.11、脚本/表/小结/4道题均已逐屏读取。图5-2部分线条在阅读器为空白，不能声称完整识别该原图；可依据正文自制示意图并标注。
