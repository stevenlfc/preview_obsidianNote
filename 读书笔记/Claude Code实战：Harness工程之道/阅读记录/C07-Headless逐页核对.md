# C07 Headless 逐页核对

## 导入、7.1—7.3前半
- PR积压案例：AI初审安全/质量/覆盖，人做业务架构和最终批准。-p/--print使一次非交互运行输出退出；自动化要显式接管人原有的权限审批/质量检查/流程控制。
- 表7-1书说headless默认不保存（现行实际需核验）；权限“跳过或白名单”不能泛化成自动跳过所有权限。
- 7.2 四维：输出协议、成本、安全、执行控制。图7-1为空白，仅依据正文重建。
- text供阅读，json最终envelope含type/subtype/session_id/is_error/duration_ms/duration_api_ms/num_turns/total_cost_usd/usage/result/structured_output；stream-json NDJSON按事件输出，system/init检查模型与工具/MCP，最后result检查完成状态。stream-json示例可能需要--verbose现行核验。
- 成本max-turns与max-budget-usd约束不同。书说每次工具调用一轮并5读文件6轮，以及上限时还给部分结论，均不能直接当所有版本精确行为；平行tooluse与agent回合不必一对一。错误subtype error_max_turns/error_max_budget_usd必须当未完整完成，不能过CI门禁。
- 7.2.3 作者把--allowedTools解释为封闭白名单，仅列Read/Grep/Glob；现行是无需审批允许列表，真正限制可用集合还需--tools/disallowedTools及权限设置，待官方核对。跳过权限仅书中隔离场景讨论，不执行。
- 7.2.4 model/fallback-model作任务分级与过载降级，但降级必须用质量标准判断。system-prompt替换默认指令与append追加不同，移除默认指令不等于移除模型能力，追加也不保证绝对遵守。json-schema约束业务对象→structured_output，形状正确不代表事实正确；重试也会有上限失败，书中“直到有效”为教学简化。
- 7.3 Unix管道日志→分析、gitdiff→摘要、API→健康解释。输入数据和指令隔离，stdout结构化，控制大文件和凭证，不盲目外发日志。

## 7.3后半—7.12
- 管道：grep预筛选再语义分析，模型输出经jq再邮件，代码输出重定向文件。阅读书例不构成真实发信授权；直接重定向需防Markdown混入源码、覆盖原文件。
- 7.4 官方Action v1与直接CLI两条路。事件PR opened/synchronize/reopened与@claude评论；concurrency PR编号取消旧任务；claude_args统一传CLI；读仓库与写评论权限区别。例issue_comment并发键pull_request.number为空，需用issue.number补足。取消旧运行不能撤销它已发的评论。
- CLI例路径过滤src/**、生成diff文件列表、json费用/is_error/result入输出、github-script发评论、grep critical gate。问题：提取is_error未实际判失败；仅关键词会误判“没有critical”；直接把模型输出插JS模板或shell有注入风险，改用env/文件结构化传递；还需required checks配置才阻止合并。
- 7.5 三job：lint先，security与coverage needs:lint并行；任务模型/预算分级。但只生成格式检查文本不会把发现问题转为job失败，故needs不能自动证明质量通过。
- 7.6 stream消费system/assistant/result，增量--include-partial-messages，compact_boundary显示压缩；原例只取content[0]与无条件DONE会丢后续块/错误状态，应遍历类型并核验最终result。
- 7.7 新调用新上下文与是否保存历史是两回事；session_id→resume，continue当前目录最近，fork-session独立分支，no-session-persistence不留磁盘会话。书“默认不持久化”与后面resume例需现行纠正；resume不是刷新已变动文件的保证。
- 7.8 Secrets认证；关闭非必要后台流量；Bash默认/最大超时，输出上限、自动压缩百分比（数值作者版本不是推荐万能常量）。MCP config＋strict只限定配置来源，非OS沙箱。
- 7.9 GitLab rules MR事件、Jenkins凭证与JSON、review.sh环境检查/选20个文件/带时间报告；20文件裁剪必须明示覆盖范围，未检查不能写无问题。
- 7.10 五层：最小权限、Secrets、容器、成本、审计。容器--network none会连模型API也阻断，完整在线Claude需允许受控API出站，不能照搬“无网Claude仍运行”。Secrets原文精确值可能被日志遮蔽，但变形/编码/PR评论不保证遮蔽。tee完整多行json并非严格jsonl；应压成单行或用NDJSON事件并设置留存/脱敏。
- 7.11 Agent SDK TS/Python query接管编程控制，书TS result字符串声明却赋对象，应按schema类型处理；SDK不自动提供业务验收。
- 7.12 观察者→顾问→门禁（授权人工逃生覆盖）→主动修复（新commit可审查）；每阶段作者建议2—4周，看误报/成本/接受度推进，不只等时间。

## 章末
- 小结流水线标准节点：输入、可解析输出、成本、版本控制配置；质量仍要业务验收。
- 3题：团队审查权威与Lint职责/误报；max-turns5 vs budget0.50哪个先耗尽；为实际CI平台设计事件/权限/预算/安全的完整配置。

覆盖：C07导入、7.1—7.12、完整YAML与脚本/表/总结/3题均已逐屏读取；图7-1原内容在页面空白，不声称识别。未执行安装、外发、部署或书例命令。
