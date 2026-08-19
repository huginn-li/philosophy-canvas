# 哲思画布 · Philosophy Canvas

> 把一段还没有找到画面的文字，翻译成一张可确认的哲理漫画。

哲思画布是一个面向 AI Agent 的 Skill。它不把文字里的关键词直接变成插画，而是先判断一段文字的表达结构，再提炼核心哲理、寻找对比关系或视觉隐喻，最后输出可以交给 AI 绘图工具使用的提示词。

它适合处理：

- 感悟、随笔、读书笔记；
- 朋友圈文案和短内容；
- 想做成漫画配图、但还没有画面构思的抽象想法。

<p align="center">
  <img src="./assets/readme/hero-thought-to-image.png" width="100%" alt="一段未成形的想法，经理解后变成可确认的画面">
</p>

## 它解决什么问题

普通的“文字生成图片”容易抓住原文中最容易被画出来的词：

- 看到“雾”，就画一片雾；
- 看到“孤独”，就画一个人；
- 看到“重”，就给人物身上放一块石头。

画面可能不难看，但不一定理解了文字真正想表达的东西。

哲思画布把任务拆成两条路径：

- **逻辑结构型文字**：处理明确的对比、转折、因果或前后变化；
- **感性抽象型文字**：先捕捉核心感受，再寻找能够承载这种感受的视觉隐喻。

关键不是“画得更复杂”，而是让使用者在出图之前有机会判断：**这个构思真的接近我想说的吗？**

<p align="center">
  <img src="./assets/readme/comparison-literal-vs-meaning.png" width="100%" alt="同样是“雾”和“重”，关键词直译和真正理解感受不会得到同一种画面">
</p>

## 核心工作流

```text
原文
  ↓
判断文字类型
  ├─ 逻辑结构型：提取对比关系 → 判断对比类型
  └─ 感性抽象型：捕捉核心感受 → 寻找视觉隐喻
  ↓
构思人物、动作、空间和力量关系
  ↓
与用户确认构思
  ↓
输出 AI 绘图提示词
```

<p align="center">
  <img src="./assets/readme/workflow-from-text-to-prompt.png" width="100%" alt="从原文到绘图提示词，中间有判断、构思和确认三步">
</p>

### 必须先确认，再输出提示词

哲思画布不会拿到文字后直接生成最终提示词。

在第二步，它会先告诉你：

1. 原文属于哪一类，准备走哪条路径；
2. 提炼出的核心对比是什么；
3. 如果是感性抽象型，捕捉到的核心感受和视觉隐喻是什么；
4. 准备用几栏表现；
5. 每一栏画什么、标注什么文字。

你确认构思后，它才进入提示词输出阶段。如果理解偏了，可以在这里改，而不是等一张已经画错的图出来以后再修饰细节。

<p align="center">
  <img src="./assets/readme/confirmation-before-output.png" width="100%" alt="AI 给出候选构思，使用者保留确认、修改或推翻它的权利">
</p>

## 快速开始

### 方式一：使用 `npx skills`

需要先安装 [Node.js](https://nodejs.org/)。

在本仓库公开后，使用下面的命令安装到对应的 AI Agent：

```bash
# 查看仓库中可安装的 Skill
npx skills add huginn-li/philosophy-canvas --list

# 安装到 Claude Code，全局可用
npx skills add huginn-li/philosophy-canvas -g -a claude-code

# 安装到 Codex，全局可用
npx skills add huginn-li/philosophy-canvas -g -a codex
```

> 本项目仓库地址为 `huginn-li/philosophy-canvas`。

也可以直接使用完整 GitHub 地址：

```bash
npx skills add https://github.com/huginn-li/philosophy-canvas -g -a claude-code
```

`npx skills` 会读取仓库中的 `SKILL.md`，并将 `references/` 中的配套规则一起安装。默认安装到当前项目；加上 `-g` 后安装到用户级目录。

### 方式二：手动安装

如果你的 Agent 尚未接入 `npx skills`，可以把整个 `哲思画布` 目录复制到它的 Skills 目录中，并保持下面的结构：

```text
philosophy-canvas/
├── SKILL.md
└── references/
    ├── contrast-types.md
    ├── emotion-system.md
    ├── metaphor-library.md
    ├── prompt-format.md
    ├── quality-checklist.md
    ├── style-rules.md
    └── yellow-rules.md
```

不同 Agent 的 Skills 目录可能不同，请以对应 Agent 的文档为准。

## 使用示例

安装完成后，可以把一段文字和下面的指令一起交给 Agent：

```text
请使用哲思画布，把下面这段文字翻译成哲理漫画。

先判断它属于逻辑结构型还是感性抽象型，告诉我你提炼出的核心对比，或者捕捉到的核心感受与视觉隐喻。

先不要输出最终绘图提示词，等我确认构思后再继续。

文字：
很多人以为自己缺的是更多工具，后来才发现缺的是一条真正跑过的工作流程。
```

对于这段文字，哲思画布应该先识别出“更多工具”和“一条跑通的工作流程”之间的对比，而不是马上添加装饰性元素。

## 画面规则

哲思画布默认使用极简黑白黄的火柴人漫画风格，但颜色和元素都不是随意装饰：

- 每栏视觉元素不超过 3 个；
- 一张图只处理一个核心对比或一个核心感受；
- 复杂内容建议拆成多张图；
- 黄色必须承担语义，例如核心信息、关键转折或正向状态；
- 画面尽量自己说话，不用金句替代画面，也不额外说教；
- 如果找不到准确的视觉隐喻，要说明不确定，并提供候选方向，而不是硬凑一个隐喻。

## 它不做什么

哲思画布不是通用插画生成器，也不是自动替你解释人生的工具。它不会：

- 把长文的所有观点塞进一张图；
- 用一句看起来有深度的金句替代原文；
- 为了画面好看，给真实感受强行加上不存在的答案；
- 在没有确认的情况下，把 AI 的理解当成你的最终表达；
- 承诺第一次就理解准确，或承诺生成图片一定符合预期。

## 项目结构

```text
philosophy-canvas/
├── SKILL.md                         # Skill 主规则与工作流程
└── references/                      # 按需读取的详细规则
    ├── contrast-types.md            # 对比关系类型
    ├── emotion-system.md            # 火柴人情绪表达
    ├── metaphor-library.md          # 视觉隐喻转化库
    ├── prompt-format.md             # 绘图提示词格式
    ├── quality-checklist.md         # 输出前质量检查
    ├── style-rules.md               # 风格、配色和版式
    └── yellow-rules.md              # 黄色的语义使用规则
```

## 反馈与迭代

如果它理解偏了，可以用下面的格式反馈：

```text
【理解偏差反馈】
原文：
Skill 提炼的核心意思：
哪里不对：
我真正想表达的是：
```

哲思画布会优先关注两类问题：

1. 把原文里的词当成了意思，忽略了词背后的感受；
2. 找到了一个表面合理、但你明确认为不贴合的视觉隐喻。

目前本项目没有独立的自动化测试数据或效果统计，README 只说明设计机制和使用边界，不把未核验的体验写成结果承诺。

## 开源许可

本项目使用 [MIT License](LICENSE)。

如果你基于它做了修改，欢迎在项目说明中保留来源信息，也欢迎通过 Issue 分享你遇到的理解偏差和改进建议。
