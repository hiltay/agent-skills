# agent-skills

可复用的 AI 编程助手指令合集 — 适配 Cursor、Gemini CLI、Claude Code 三大平台，拿来即用。

每个 skill 是一个独立目录，包含主指令文件和可选的参考资料。根据你使用的工具，将对应的文件复制到项目中即可。

## 支持平台

| 平台 | 指令文件 | 项目级路径 | 全局路径 |
|------|---------|-----------|---------|
| Cursor | `SKILL.md` | `.cursor/skills/<skill>/` | `~/.cursor/skills/<skill>/` |
| Gemini CLI | `GEMINI.md` | 项目根目录 | `~/.gemini/GEMINI.md` |
| Claude Code | `CLAUDE.md` | 项目根目录 | `~/.claude/CLAUDE.md` |

## 使用方法

### 1. 选择你需要的 skill

浏览下方 [Skills 列表](#skills-列表)，找到你需要的 skill。

### 2. 根据平台复制对应文件

**Cursor**

```bash
# 复制到项目（仅当前项目可用）
cp -r skills/readme-gen /path/to/your-project/.cursor/skills/

# 或复制到全局（所有项目可用）
cp -r skills/readme-gen ~/.cursor/skills/
```

**Gemini CLI**

```bash
# 复制到项目根目录
cp skills/readme-gen/GEMINI.md /path/to/your-project/

# 或追加到全局配置
cat skills/readme-gen/GEMINI.md >> ~/.gemini/GEMINI.md
```

**Claude Code**

```bash
# 复制到项目根目录
cp skills/readme-gen/CLAUDE.md /path/to/your-project/

# 或追加到全局配置
cat skills/readme-gen/CLAUDE.md >> ~/.claude/CLAUDE.md
```

> **提示**：如果同时使用多个 skill，Gemini CLI 和 Claude Code 需要将内容合并到同一个文件中；Cursor 则每个 skill 独立目录，互不影响。

### 3. 开始使用

正常对话即可，agent 会自动读取指令并按照 skill 定义的工作流执行。

## Skills 列表

| Skill | 说明 | 适用场景 |
|-------|------|---------|
| [readme-gen](skills/readme-gen/) | 为 Python / Rust 项目生成中文 README | 新建项目、补充文档 |

## 目录结构

每个 skill 目录包含三个平台的指令文件，内容等价：

```
agent-skills/
├── skills/
│   └── readme-gen/           # README 文档生成
│       ├── SKILL.md          # Cursor 指令
│       ├── GEMINI.md         # Gemini CLI 指令
│       ├── CLAUDE.md         # Claude Code 指令
│       └── templates.md      # 模板参考（所有平台共用）
├── .gitignore
├── LICENSE
└── README.md
```

## 平台差异说明

三个平台的指令内容基本一致，主要差异在于：

| 差异项 | Cursor | Gemini CLI | Claude Code |
|--------|--------|-----------|-------------|
| 文件格式 | YAML frontmatter + Markdown | 纯 Markdown | 纯 Markdown |
| 引用附件 | `[file](file.md)` 相对路径 | `@file.md` 导入语法 | 直接写在同一文件中 |
| 自动触发 | 根据 description 字段匹配 | 每次对话自动加载 | 每次对话自动加载 |
| 多 skill | 各自独立目录 | 合并到同一文件 | 合并到同一文件 |

## 许可证

MIT
