# C08 Agent SDK 逐页核对

## 导入、8.1—8.5
- 产品经理用户故事→代码位置/复杂度/待改文件的Web工具场景，从用工具转为做产品，应用接管启动/参数/流程/会话。
- 8.1 Python与TS SDK，书“完全对等”仅作者概括，实际API需各自文档。图8-1 CLAUDE.md/Skills/Hooks/MCP/Headless/SDK配置至代码粒度，盒子清楚，连线缺失。安装书例pip/npm，未执行。
- 8.2 query返回异步消息流，非立即最终答案。Python示例message.type与TS ClaudeAgentOptions/totalCostUsd等命名需核对语言实际类型；不能直接翻译camelCase与snake_case。允许工具与排除/权限区别沿C07纠正。
- 8.3 system/init会话模型/tools/MCP先核配置；assistant.content数组混合text与tool_use，不能只取第一块或把全部当用户回答；user.tool_result用tool_use_id关联；result含时长/费用/usage/状态/结构化输出。
- 表8-1 success,error_max_turns,error_max_budget_usd,error_during_execution,error_max_structured_output_retries。终止消息不都是成功；structured重试明确有失败上限，与C07“直到有效”的简化形成对照。
- 示例process_query收文本/工具轨迹/metadata/error，真正实现还需初始状态和缺失最终消息检测、取消/超时、保护敏感日志。
- 8.4 Options模型/轮数/预算、allowed/disallowed、permissionmode、system/append、cwd/env、resume/no_session_persistence、output_format、MCP。示例PythonOptions混入append_system_prompt/no_session_persistence/mcp列表未核实，待当前类型文档校验。
- 表权限default回调确认、acceptEdits文件编辑自动其余询问、plan规划、bypassPermissions不问；plan也不应当OS只读沙箱。容器无网例仍缺模型API前提。
- 8.5 init捕session_id→resume继承上下文；fork_session同源分叉探索微服务与加固。上下文分叉不会隔离同一文件目录的写入；数据/权限/session_id应按业务用户绑定，不能任意客户端传入。

## 8.6—章末（阅读完成）
- 8.6 进程内MCP @tool→create_sdk_mcp_server→Options字典注册→mcp__server__tool名称调用，不额外启动工具server独立进程；description说明什么时候用/禁用，单一职责，所有模型输入验证。
- SQL示例仅startswith SELECT不足以保证只读/防注入（多语句、函数、副作用）；直接拼LIMIT、未限范围也有问题，至少数据库只读权限和结构化/参数化查询。Pydantic可表达limit ge1/le1000，但table/columns/where仍自由字符串，不能凭类型安全叫安全SQL。示例@tool参数parameters=及直接Pydantic模型的支持需当前SDK核对。
- 8.7 回调 input_data/tool_use_id/context，HookMatcher绑定事件与工具，Pre审参数可deny，Post格式化与审计。书日志变量audit_entry定义却json.dumps(entry)，会NameError；subprocess.run阻塞async且未检查状态/超时，要异步执行并报告结果。表8-3说Shell不支持async与C05 async:true矛盾，区分异步函数和后台不阻塞。
- 8.8 四道作者防线：permissionmode、allowedtools、can_use_tool、PreToolUse。前三实际顺序/条件不能按图猜：allowed不是剔除工具；can_use_tool可能只在需要许可时触发，已allow/acceptEdits可能不调用，真正每次参数检查放Pre Hook/工具端。例can_use_tool两参数allowed布尔字典待纠正为官方签名和结果类型。
- 8.9 Python schema summary/自由dict issues/risk_score，risk范围只写注释不是真校验；TS Zod嵌套severity枚举和0—10界限更严格。模型结构校验→业务/Pydantic再次校验→证据验收；最大structured重试失败时有明确error subtype。
- 8.10 analyze_codebase按focus选prompt，cwd目录、流收text/tools/metadata；main用未定义meta，部分类型/API不符，不能称原例完整可直接运行；FastAPI SSE data JSON双换行，仅done费用也应加状态/错误/断线取消/用户隔离/cwd路径授权。模型生成的可见文本不是内部完整思考过程。
- 8.11 CLI单步/管道，SDK Web、自定义工具、多轮、动态消息控制与并发；“需要if/else就SDK”经验法则，Shell仍能条件循环，依据复杂度/维护/接口需求选。书CLI零依赖与前文Node安装上下文不同，当前原生CLI或npm安装需区分。
- 生产必需：重试/成本/用户隔离/超时/熔断，尤其带副作用重试需幂等。
- 3题：代码影响分析架构与SDK能力；工具description设计；四防线关系和适用取舍。

覆盖：导入、8.1—8.11、全部示例/表/总结/3题均逐屏读取；宽表8-3右列通过页面AX文本补读。图8-1/8-2部分连线缺失。未执行SDK代码或发布服务。
