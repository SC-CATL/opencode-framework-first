# 贡献指南

感谢你的关注！本项目是一个 OpenCode skill（Markdown + frontmatter），贡献门槛很低。

## 可以贡献什么

- 补充/修正 `skills/framework-first/SKILL.md` 的规则、判据与示例
- 改进 README、文档与措辞
- 报告规则在真实项目中失效、误触发、被绕过的情况

## 提交流程

1. Fork 本仓库并新建分支：`feat/xxx` 或 `fix/xxx`。
2. 修改 `skills/framework-first/SKILL.md`。保持：
   - frontmatter 的 `name`、`description` 完整（`description` 决定是否被自动推荐）。
   - 规则可执行、可判定，避免模糊表述。
   - 中文行文风格与现有内容一致。
3. 本地自测：把改动后的 `skills/framework-first` 放到 `~/.config/opencode/skills/`（或项目 `.opencode/skills/`），在 OpenCode 里用 `@framework-first` 触发，确认行为符合预期。
4. 提交 PR，说明：改了什么、解决什么问题、如何验证。

## 规则修改的判断标准

- 新规则必须能回答「什么时候触发、做什么、什么情况停下」。
- 优先级（P0/P1/P2）分级要与现有定义一致，不随意新增级别。
- 不引入与「先读框架、在对应骨架下改」相冲突的捷径。

## 提交信息

使用简洁的 Conventional Commits 风格，例如：

```text
feat: 增加框架问题分级示例
fix: 修正小改动快速通道的边界描述
docs: 补充安装说明
```

## 许可证

提交即表示你同意以 [MIT](./LICENSE) 许可证授权你的贡献。
