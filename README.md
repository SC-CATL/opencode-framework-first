# opencode-framework-first

一个 OpenCode skill：**改代码前先读框架，在对应框架/目录骨架下修改。**

它强制 agent 在动手改代码前先理解项目结构，把改动落在正确的分层里；发现框架混乱时主动提示并按优先级分级，而不是顺着混乱继续堆代码。

## 它解决什么问题

- agent 不看项目结构，随手把代码塞进根目录或第一个看到的文件。
- 新功能放错层（业务逻辑写进 UI、数据访问写进 controller）。
- 项目有骨架，但 agent 另起一套结构。
- 框架本身已经混乱，agent 却假装没看见、继续放大问题。

## 安装

OpenCode 会自动发现 skill。二选一：

**全局（推荐，所有项目生效）**

```bash
git clone https://github.com/SC-CATL/opencode-framework-first.git
# 把 skills/framework-first 复制到全局 skills 目录
# Linux/macOS
cp -r opencode-framework-first/skills/framework-first ~/.config/opencode/skills/
# Windows (PowerShell)
Copy-Item -Recurse opencode-framework-first/skills/framework-first "$env:USERPROFILE\.config\opencode\skills\"
```

**项目级（只在某个仓库生效）**

```bash
mkdir -p .opencode/skills
cp -r opencode-framework-first/skills/framework-first .opencode/skills/
```

配置变更会热加载，无需重启。

## 使用

- 自动：在代码任务中，OpenCode 会按 `description` 推荐并加载本 skill。
- 手动：在对话里提到 `@framework-first`，或说「用框架优先帮我改这个功能」。

## 行为规则

| 场景 | 行为 |
| --- | --- |
| 小改动（typo、文案、单行、格式，不新增不改结构） | 直接改，不汇报 |
| 较大改动（新增文件、跨文件、跨层、新功能、重构） | 先读框架 → 输出「框架理解」→ 等确认 → 才动手 |
| 空目录 / 无框架 | 先报建议骨架（分层 + 目录树 + 职责）→ 等确认 → 再建 |
| 框架不明 / 要打破分层 / 动公共核心模块 | 停下询问（「越界就停」） |
| 发现框架混乱 | 主动提示，按 P0/P1/P2 分级给优先级，不擅自重构 |

读框架的顺序固定为：架构文档 → 项目约定（README / AGENTS / package.json 等）→ 目录骨架 → 同类文件参照。

### 「框架理解」汇报模板

```markdown
## 框架理解
- 技术栈：
- 分层/模块骨架：
  - <层A>：职责，示例路径
  - <层B>：职责，示例路径
- 本次改动落点：<具体目录/层，及为什么属于这里>
- 参照的同类文件：
- 计划改动：
  - [新增/修改] <路径> — <做什么>
- 明确不动：<不想碰/跨层的部分>
- 框架问题 & 建议：<按优先级列 [P0/P1/P2] 问题 + 影响 + 建议改法；无则写「无」>
- 不确定项：<需要用户确认的点，或「无」>
```

### 框架问题分级

| 级别 | 含义 | 处理时机 |
| --- | --- | --- |
| **P0 严重** | 阻塞正确修改或持续制造 bug | 改动前先停下，等用户决定 |
| **P1 重要** | 不阻塞但放大不一致、增加维护成本 | 本次改动后提醒，建议尽快单独整理 |
| **P2 建议** | 体验/整洁度问题 | 记录即可，不打断当前任务 |

## 仓库结构

```text
opencode-framework-first/
├── LICENSE
├── README.md
├── .gitignore
└── skills/
    └── framework-first/
        └── SKILL.md
```

## 贡献

欢迎补充规则、修正措辞、报告失效场景。请先阅读 [CONTRIBUTING.md](./CONTRIBUTING.md) 与 [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)。安全问题请按 [SECURITY.md](./SECURITY.md) 私下报告。

## 许可证

[MIT](./LICENSE) © 2026 SC-CATL
