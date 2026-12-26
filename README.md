# 苹果 UI 设计技能库（Apple HIG & Liquid Glass）

本仓库整理了 5 个公开的 Apple Human Interface Guidelines（HIG）与 Liquid Glass 相关 Agent Skills / 设计参考仓库，便于在 Cursor、Claude Code、Codex 等 AI Agent 中按需引用。各上游内容保持原目录结构，许可证与 NOTICE 一并保留。

本仓库是独立整理项目，与 Apple Inc. 无关联、未获其背书。Apple、iPhone、iPad、macOS、SF Symbols 等为 Apple Inc. 的商标。指南原文、设计资源与字体的权利归 Apple 及其许可方所有。

## 目录结构

```
.
├── README.md
└── skills/
    ├── apple-design-skill/              # HIG 设计评审技能（dickwu）
    ├── apple-design-system/             # Apple 设计系统目录（mjmirza）
    ├── HIGAgentSkills/                  # 157 篇 HIG 精炼参考（justinwetch）
    ├── apple-skills/                    # apple-ui / ios / liquid-glass / icon-composer
    └── Human-Interface-Guidelines/      # Apple HIG 原文镜像（realmaitreal）
```

导入时已去掉各上游的 `.git`，并删除导入子目录中的 `.github/workflows`，避免在本仓库误触发 GitHub Actions。本次导入未发现超过 10MB 的单个二进制文件。

## 五个上游技能仓库索引

| 名称 | 本仓库目录 | 核心内容 | 原始链接 | 开源协议 |
|---|---|---|---|---|
| Apple Design Skill | [`skills/apple-design-skill/`](skills/apple-design-skill/) | 基于 123 页 HIG 的设计评审技能；含 Liquid Glass 指南、跨平台词汇对照、对比度检查与评测提示。入口：`SKILL.md`、`.cursorrules` | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) | 技能与脚本为 MIT（见 `LICENSE`、`NOTICE.md`）。`references/hig/` 中的指南文本归 Apple，MIT 不覆盖该部分 |
| Apple Design System Catalog | [`skills/apple-design-system/`](skills/apple-design-system/) | 按官方名称整理的组件、基础、模式、输入、技术与下载资源目录；Liquid Glass 总览见 `catalog/00-overview.md` | [mjmirza/apple-design-system](https://github.com/mjmirza/apple-design-system) | `LICENSE` 指向 OpenRoots ORA 2.3；README 写明代码 MIT、文档 CC BY 4.0。`NOTICE` 仍写 ORA 1.0，使用前请同时阅读 `LICENSE`、`NOTICE`、`CREDITS.md`。Apple 资源不在本目录再分发 |
| HIG Agent Skills | [`skills/HIGAgentSkills/`](skills/HIGAgentSkills/) | 157 篇经校对的 HIG 精炼参考，覆盖 iOS / iPadOS / macOS / tvOS / visionOS / watchOS，含 iPhone Duo 与 OS 27；入口 `SKILL.md`、`routing-index.md`、`/duo` 命令 | [justinwetch/HIGAgentSkills](https://github.com/justinwetch/HIGAgentSkills) | 代码与原创材料为 MIT（见 `LICENSE`、`NOTICE`）。精炼所依据的 HIG 与 Apple 技术讲座权利归 Apple |
| Apple Design Skills | [`skills/apple-skills/`](skills/apple-skills/) | 四个技能：`apple-ui`（跨平台工艺）、`ios`（iPhone / iPad）、`liquid-glass`（材质与动效）、`icon-composer`（应用图标）。当前对齐 iOS / iPadOS / macOS 27 | [al1h3n/apple-skills](https://github.com/al1h3n/apple-skills) | 上游仓库未附带 `LICENSE` 文件；再分发或商用前请向原作者确认授权 |
| Human Interface Guidelines | [`skills/Human-Interface-Guidelines/`](skills/Human-Interface-Guidelines/) | 从 Apple 官网抓取的 HIG Markdown 镜像：Getting started、Foundations、Components、Inputs、Patterns、Technologies | [realmaitreal/Human-Interface-Guidelines](https://github.com/realmaitreal/Human-Interface-Guidelines) | 上游未附带 `LICENSE`。内容为 Apple HIG 公开页面的镜像，权利归 Apple Inc.；请以 [developer.apple.com/design/human-interface-guidelines](https://developer.apple.com/design/human-interface-guidelines/) 为准 |

各子目录内的 `README.md`、`SKILL.md` 与参考文件仍是对应技能的权威说明。本页只做索引与速查。

## 苹果 UI 设计四大核心逻辑速查

以下四条来自 Apple 现行 HIG（含 Liquid Glass）以及本库中的技能笔记，供 Agent 快速对齐。细则、数值与例外以各技能文件和 Apple 官网为准。

### 1. 八大设计原则

Apple 在 HIG「Design principles」中重新提出八条原则，用来权衡取舍，而不是给出唯一做法：

| 原则 | 含义 |
|---|---|
| **Purpose（目的）** | 先明确对人最重要的事，把这些事做到出色 |
| **Agency（自主）** | 让人按自己的方式完成目标；保持知情，并便于从错误中恢复 |
| **Responsibility（责任）** | 以人的利益为先：安全、隐私、透明 |
| **Familiarity（熟悉）** | 建立在人们已理解的物理与数字模式上，并保持一致 |
| **Flexibility（灵活）** | 适应不同设备、交互方式与使用情境 |
| **Simplicity（简洁）** | 去掉多余元素，每个元素都要站得住 |
| **Craft（工艺）** | 关心每一个细节，把工作做扎实 |
| **Delight（愉悦）** | 让体验有恰当的情感，令人愿意反复使用 |

更早的 HIG 还常用 **Clarity（清晰）**、**Deference（谦让）**、**Depth（深度）** 描述界面：文字与控件清晰可读，UI 不与内容争抢，用层级与动效表达结构。现行八原则覆盖并延续了这些要求。

冲突时的优先级可记为：**可读性 > 层级 > 空间连续 > 克制 > 愉悦**。

### 2. Liquid Glass 双层分离架构

Apple 平台有两类材质：**Liquid Glass** 与 **Standard materials**。

- **功能层（functional layer）**：导航与控件（标签栏、侧边栏、工具栏、按钮、菜单、部分 sheet）使用 Liquid Glass，浮在内容之上。内容可从下方滚过、透出，同时保持控件可读。
- **内容层（content layer）**：正文、列表、媒体与背景使用标准材质，在内容内部做视觉区分。

硬性约定：

- **不要把 Liquid Glass 用在内容层。** 例外是内容层里短暂出现的交互控件（如滑块、开关），激活时可以呈现玻璃外观以强调可交互。
- **玻璃效果要省着用。** 系统组件会自动获得材质；自定义控件只给最重要的功能元素加玻璃，避免分散对内容的注意。
- **Regular** 用于多数系统组件，以及文字较多或背景可能影响可读性的表面（警告框、侧边栏、弹出框）。
- **Clear** 只用于叠在照片、视频等视觉丰富背景上的控件，必要时在背后加一层变暗。
- 颜色要克制：默认玻璃会吸收背后内容的颜色；强调色留给主操作（例如 Done），不要给一排控件全部上色。
- Liquid Glass 是透镜材质（边缘折射、边缘高光、随背景明暗自适应），不是大面积模糊加白色填充的 glassmorphism。同一堆叠里通常只保留一层玻璃。

### 3. 视觉层级与渐进式披露

- **一屏一件事。** 先用一句话写出「这个界面让谁对什么做什么」；需要「并且」时，拆成主次或两屏。
- **一个主操作、一种强调色。** 实色留给下一步该做的事，其余动作用安静的填充。
- **内容优先，控件退后。** 控件浮起且保持小尺寸；已经靠间距成组的内容，不必再套一层卡片框。
- **渐进式披露。** 首屏只放最常用的约 5–6 个选项，其余放进「更多…」、菜单或下一层；高级设置、长说明、致谢默认折叠。布局上可用披露三角、菜单、嵌套视图或可滚动分区，避免一次铺开全部选择。
- **注意力顺序：** 主内容 → 主操作 → 导航与上下文 → 次要操作 → 其余折叠信息。眯眼看截图时，主内容与主操作仍应最先被看到。

### 4. 反卡片化排版、间距与无障碍

**用间距分组，而不是到处画框。** 相关内容靠近，不相关内容拉开；同一组内部用 8 pt 节奏。分割线只出现在同一组的行与行之间，并内缩到文字起点。

常用间距阶梯：`4 · 8 · 12 · 16 · 24 · 32 · 48 · 64`。控件内边距约 8–12，一组控件之间 12–16，组与组之间 24–32。iPhone 边距约 16–20，iPad 约 20–24，macOS 窗口内容约 20。

**圆角同心：** 内圆角 ≈ 外圆角 − 内边距。小控件用胶囊或圆形。对齐边越少越好。

**触控与指针目标：** 触控热区不小于 44×44 pt（绘制形状可以更小，热区不能更小）。指针目标不小于 24 pt，建议 28 pt。

**无障碍（界面应直观、可感知、可适应）：**

- 支持更大字号：理想情况下文字可放大至少 200%（watchOS 至少 140%）；优先采用 Dynamic Type。
- 自定义字号遵循各平台默认与最小尺寸（iOS / iPadOS 默认 17 pt、最小 11 pt；macOS 默认 13 pt、最小 10 pt）。
- 对比度：小于 18 pt 的正文不低于 4.5:1；大号文字与图标不低于 3:1。同时检查浅色、深色与增强对比度。
- 信息不只依赖单一通道（颜色、声音或动画）；尊重「降低透明度」「增强对比度」等系统设置，玻璃在这些设置下会改变外观。
- 每个状态都要设计：默认、悬停、按下、焦点、禁用、加载、空、错误、离线。

## 在 AI Agent / Cursor 中引用

这些技能以 `SKILL.md` 为入口。Agent 应先读对应技能的 `SKILL.md`，再按其中的路由表打开具体参考，避免一次性加载全部语料。

### 在本仓库中直接引用

把本仓库克隆到项目旁或作为子模块后，在 Cursor 规则、`AGENTS.md` 或对话里写明路径，例如：

```text
做 Apple 风格界面评审时，先阅读 skills/apple-design-skill/SKILL.md，
并按需打开 skills/Human-Interface-Guidelines/ 与
skills/apple-skills/skills/liquid-glass/SKILL.md。
```

按任务选择入口：

| 任务 | 建议先读 |
|---|---|
| 对照 HIG 评审或改进界面 | `skills/apple-design-skill/SKILL.md` 或 `skills/HIGAgentSkills/SKILL.md` |
| 查组件官方名称与适用场景 | `skills/apple-design-system/catalog/` |
| 查 HIG 原文页面 | `skills/Human-Interface-Guidelines/` |
| 做跨平台 Apple 工艺、间距、字体、无障碍 | `skills/apple-skills/skills/apple-ui/SKILL.md` |
| iPhone / iPad 导航、组件、Dynamic Type | `skills/apple-skills/skills/ios/SKILL.md` |
| Liquid Glass 材质、分层、动效 | `skills/apple-skills/skills/liquid-glass/SKILL.md` |
| 应用图标与 Icon Composer | `skills/apple-skills/skills/icon-composer/SKILL.md` |
| 把现有 iOS 应用适配 iPhone Duo | `skills/HIGAgentSkills/SKILL.md` 与 `commands/duo.md` |

### 安装到 Agent 的技能目录

也可从上游安装，便于跟随原作者更新：

```bash
npx skills add dickwu/apple-design-skill
npx skills add al1h3n/apple-skills --all
```

Cursor 常见位置：项目内 `.cursor/skills/<skill-name>/`，或用户目录下的对应 skills 文件夹。安装后把该技能的 `SKILL.md` 及其引用的 `references/` 一并保留。

`HIGAgentSkills` 的普通问答走 `routing-index.md` 按主题加载；`/duo` 需要把 `commands/duo.md` 放到宿主的自定义命令目录。`apple-design-system` 的 `tools/fetch-assets.sh` 会从 Apple 服务器下载官方资源到本地，本仓库不托管这些资源。

### 使用时注意

- 引用指南时打开对应文件再引用，不要凭记忆改写 Apple 的条件与措辞强度。
- SF Pro、SF Compact、SF Mono、New York 仅可用于为 Apple 平台设计与做样机，不要嵌入 Web、Windows 或 Android 发行包。
- 各上游许可证彼此独立；本仓库根目录不另行授予超出上游文件的权利。

## 官方来源

- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles)
- [Materials / Liquid Glass](https://developer.apple.com/design/human-interface-guidelines/materials)
- [Apple Design Resources](https://developer.apple.com/design/resources/)
