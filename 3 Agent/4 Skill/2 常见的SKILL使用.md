#  Skill 的常见使用方式

实际使用 Skill 时，通常不是“安装完就自动变强”，而是围绕下面几个环节展开：

## 1 安装 Skill

在 Claude Skills 这类实现里，常见做法是把 Skill 放到本地的 skills 目录中，例如：

- `~/.claude/skills/<skill-name>/`

目录里最重要的文件通常是：

- `SKILL.md`

如果这个 Skill 还包含脚本、模板、参考资料，那么还会有：

- `scripts/`
- `examples/`
- `REFERENCE.md`

## 2 通过任务触发 Skill

Skill 一般不会靠用户手动“点按钮启动”，而是通过任务语义去触发。  
也就是说，Agent 会根据：

- 用户当前在做什么任务
- 任务描述里出现的关键词
- 上下文中暴露出的目标和边界条件

来判断是否应该加载某个 Skill。

因此，一个 Skill 是否好用，很大程度上取决于：

- 描述是否清晰
- 触发条件是否准确
- 任务边界是否明确

## 3 与工具配合使用

很多 Skill 本身并不直接完成任务，而是：

- 告诉 Agent 应该先做什么
- 提示应该调用哪些工具
- 约束输出格式和检查步骤

所以 Skill 常见的真实工作方式是：

> Skill 提供任务级处理套路，Tool 提供原子执行能力。

## 4 多个 Skill 组合使用

一个复杂任务里，往往不只会命中一个 Skill。  
例如：

- 先用“需求澄清 Skill”把目标问清楚
- 再用“代码生成 Skill”完成实现
- 最后用“代码评审 Skill”检查风险

这种组合方式比写死成完整 workflow 更灵活。

# 6 相关资源

- Claude Code Skills 文档：`https://docs.claude.com/en/docs/claude-code/skills`
- `grill-me` 页面：`https://www.skills.sh/mattpocock/skills/grill-me`
- 代码图工具参考：`https://github.com/colbymchenry/codegraph`
