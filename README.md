# AIPM-Vibecoding-Skill

> 给 AI 产品经理 vibe coding 工作流准备的 Claude Code Skill 库。
> 让不写代码的 PM，也能用 Claude Code / Cursor 把想法变成可运行的产品。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills](https://img.shields.io/badge/skills-1-blue.svg)](#-当前包含的-skill)

---

## 🎯 这是什么

这是一个**为 AI PM 量身定做**的 Claude Code Skill 集合。

vibe coding（用自然语言指挥 AI 写代码）的核心痛点：
- ❌ 模糊的需求描述 → AI 自由发挥 → 做出来不是想要的
- ❌ 没有边界约束 → AI 顺手重构、加依赖、改架构
- ❌ 没有验收标准 → 做完了不知道对不对

本 Skill 库就是为解决这些痛点而生。每个 skill 都遵循三个原则：
- ✅ **强引导**：4 步对话流程，每步都让用户确认才进下一步
- ✅ **强约束**：明确"不做什么"比"做什么"更重要
- ✅ **强验收**：每条标准都可观测、可测试

---

## 📦 当前包含的 Skill

| Skill | 版本 | 触发命令 | 一句话定位 |
|---|---|---|---|
| **vibe-coding-prd** | v1.0.0 | `/vibe-coding-prd` `/vcprd` | 帮 vibe coding PM 写 AI 可直接执行的 PRD（4 步引导对话） |

> 🚧 更多 skill 正在路上 → 见 [未来规划](#-未来规划)

---

## 🚀 安装

### 方式 1：clone 整个仓库（推荐）

```bash
# 安装所有 skill
git clone https://github.com/chusimin/AIPM-Vibecoding-Skill.git ~/.claude/skills/vibe-coding-prd

# 重启 Claude Code 后，输入命令触发
# /vcprd  → 启动 vibe-coding-prd skill
```

### 方式 2：只装单个 skill（适合大家挑选）

```bash
# 在临时目录 clone
git clone https://github.com/chusimin/AIPM-Vibecoding-Skill.git /tmp/skills

# 拷贝想用的 skill 到 Claude Code skill 目录
cp -r /tmp/skills/. ~/.claude/skills/vibe-coding-prd/
```

### 验证安装

```bash
ls ~/.claude/skills/vibe-coding-prd/SKILL.md && echo "✅ 装好了"
```

打开 Claude Code，输入 `/vcprd`，看到引导对话就是装好了。

---

## 📚 当前 Skill 详解：vibe-coding-prd

### 这个 skill 干什么

写一份**给 Claude Code / Cursor 直接执行**的 PRD（不是给团队 review 的传统 PRD）。

| 维度 | 传统 PRD | Vibe Coding PRD |
|---|---|---|
| 读者 | 开发团队 | AI 编程助手 |
| 模糊处 | 可以会议讨论补齐 | 必须明确，否则 AI 自由发挥 |
| 重点 | What + Why | How + What NOT to do + Acceptance |
| 形容词 | 允许（"现代化的"）| 禁止（必须用具体值）|

### 4 步引导工作流

```
Step 1: 前置信息确认（5 必答题或读取已有 BRD/MRD）
   ↓ 用户确认 ✓
Step 2: 产品架构草图（1 屏架构卡片）
   ↓ 用户确认 ✓
Step 3: PRD 5 模块逐个撰写
   ├─ Context（上下文）       ← 用户确认
   ├─ Scope（范围）           ← 用户确认
   ├─ Specification（规范）   ← 用户确认
   ├─ Acceptance（验收）      ← 用户确认
   └─ Guardrails（护栏）      ← 用户确认
   ↓
Step 4: 17 项自查清单 + 二次确认
```

### 触发方式

**主动**（立即启动）：
- 命令：`/vibe-coding-prd`、`/vcprd`
- 自然语言："写 vibe coding PRD"、"给 Claude Code 用的 PRD"

**被动建议**（检测到新项目梳理 ≥ 3 个信号时主动询问）：
- ① 描述新项目 idea
- ② 提到 ≥2 个具体功能
- ③ 提到平台或技术栈
- ④ 提到目标用户
- ⑤ 问下一步该怎么做
- ⑥ 当前目录无 PRD.md

### 文件结构

```
vibe-coding-prd/
├── SKILL.md              # AI 加载的核心规则（692 行）
├── README.md             # 本文件
├── VERSION               # 版本号
├── CHANGELOG.md          # 变更日志
├── examples/             # 3 个完整跨平台示例
│   ├── web-tool.md       # Next.js + Vercel
│   ├── ios-app.md        # SwiftUI + iOS
│   └── miniprogram.md    # 微信原生 + 云开发
└── templates/
    └── prd-template.md   # 占位符模板
```

详细使用说明请看 [SKILL.md](./SKILL.md)。

---

## 🗺️ 未来规划

按 vibe coding 完整工作流，本库未来会增加以下 skill：

| Skill | 状态 | 解决什么痛点 |
|---|---|---|
| **vibe-coding-prd** | ✅ 已发布 | 写 AI 可直接执行的 PRD |
| **pre-flight** | 🚧 规划中 | 开工前环境预检（防止撞工具权限墙）|
| **doc-audit** | 🚧 规划中 | 项目文档完整性审查 |
| **agent-research** | 🚧 规划中 | AI 角色 prompt 工程化研究流水线 |
| **eng-control** | 🚧 规划中 | 钱学森工程控制论的代码完备性审查 |
| **ai-eval** | 🚧 规划中 | AI 评测集 + bad case 管理 |
| **decision-log** | 🚧 规划中 | 产品决策记录 |

完整工作流：

```
新项目
  ↓
[pre-flight]      → 检查工具/环境就绪
  ↓
[vibe-coding-prd] → 产出 PRD
  ↓
[doc-audit]       → 检查文档清单是否齐全
  ↓
[agent-research]  → 仅 AI 项目，研究角色 prompt
  ↓
开发代码
  ↓
[eng-control]     → 上线前审查
  ↓
[ai-eval]         → 仅 AI 项目，评测通过才能上线
  ↓
上线
```

---

## 🔧 维护与更新

### 更新规则
1. 每次改动任何 skill → 更新该 skill 的 `VERSION` + `CHANGELOG.md`
2. 加新 skill 或重大改动 → 更新本文件（`README.md`）的"📦 当前包含的 Skill"章节
3. 完成里程碑 → 在 GitHub 打 tag（如 `v1.1.0`）

### Git 工作流（自用）

```bash
cd ~/.claude/skills/vibe-coding-prd

# 1. 改完 skill 后查看变更
git status
git diff

# 2. 提交
git add .
git commit -m "feat(vibe-coding-prd): 改了什么"

# 3. 推送
git push
```

### 同事拉取最新版

```bash
cd ~/.claude/skills/vibe-coding-prd
git pull
```

然后**重启 Claude Code** 让新版生效。

---

## 🤝 欢迎贡献

发现 skill 触发不准确、流程有 bug、自查清单不够、想加新 skill？

欢迎提 [Issue](https://github.com/chusimin/AIPM-Vibecoding-Skill/issues) 或直接 PR。

每个新 skill 应该满足：
- ✅ 解决一个具体痛点（不要做全能型）
- ✅ 触发条件精确（不要和已有 skill 冲突）
- ✅ 引导对话清晰（让用户在每一步都明确知道发生了什么）
- ✅ 有完整的 README + 至少 1 个示例

---

## 📄 License

MIT —— 随意使用、修改、分发。

---

## 👤 作者

[@chusimin](https://github.com/chusimin) — 一个不写代码的 AI 产品经理。

> 这个库是从一次完整的 vibe coding 项目复盘中沉淀出来的方法论。
> 如果它帮到了你，欢迎 ⭐ Star 支持。

---

**最后更新**：见 [CHANGELOG.md](./CHANGELOG.md)
