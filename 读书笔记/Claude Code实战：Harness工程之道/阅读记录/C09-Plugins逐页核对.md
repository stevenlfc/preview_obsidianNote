# C09 Plugins 逐页核对

## 导入、9.1—9.6.1
- 把Skills/Hooks/Commands/Agents/MCP一起标准打包/安装，解决手工迁移遗漏/冲突。Plugin自身不是新的模型推理能力。导入图9-1完整包装示意可读。
- 9.1 表9-1将Agents标第3章、Skills第4章，实际本书3Skills/4Agents，新版使用正确章节映射。
- 9.2 根目录commands/agents/skills/hooks/.mcp.json/README，只有manifest在.claude-plugin/plugin.json；不要把功能目录移入.claude-plugin。书说manifest name/version/desc必需及author字符串，待当前schema确认。
- name决定命名空间；version语义版本；desc说明包功能而不是Skill调用路由；author/repository/license/keywords分别责任/来源/许可/发现。
- 9.2.2 commands/review.md frontmatter＋正文审查标准；agents/security-scanner.md角色/tools/model；hooks/hooks.json书例为hooks数组event/matcher/command数组，与C05事件键嵌套协议不一致，需修正；相对路径应插件根变量，不取用户cwd。MCP postgres包名书@anthropic/mcp-server-postgres未验证，别当官方有效安装命令。
- 9.3 作者marketplace@source/GitHubURL/本地path直接install，list/remove/update与--plugin-dir本地测试。真实当前入口需先注册marketplace再install name@market，不能照搬猜命令。卸载撤掉注册不回滚脚本已改文件/发外部请求。
- 9.3.4 书CLAUDE_PLUGIN_ROOT当自定义全局存储路径，应核对，它实际通常是执行时当前插件根只读路径变量，不是任意全局缓存配置开关。
- 9.4 plugin:component避免同名插件组件冲突；书无冲突可短名/review，当前须文档核对，卡默认完整限定名。
- 9.5 team-toolkit完整结构/manifest/security-scanner审查（Glob发现→Grep候选→Read确认→有证据报告，疑似标疑似、给建议）；Hook危险字符串列表，旧顶层decision deny/allow混用需更新；源码发布gitcommit/tag/push是书例，未执行。
- 9.6.1 私有marketplace书根marketplace.json含name/desc/plugins/name/repository/version；当前路径.claude-plugin/marketplace.json和source字段等待核对，不直接当实用模板。
