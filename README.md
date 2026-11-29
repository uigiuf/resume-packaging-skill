# 通用简历包装引擎（resume-sample-replica）

> 面向 AI Agent 的通用简历包装 Skill：任何人只要提供旧简历 + 真实经历 + 目标岗位，AI 就会调研真实 JD、提取经历锚点、做逻辑严密的推断包装，产出面试导向的高贴合简历。
>
> English version: [README.en.md](./README.en.md)

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blue)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

# 它能做什么

不是模板套版器，而是一套完整的「简历逆向工程与包装引擎」。输入三样东西：

1. 现在的简历（再烂也行）；
2. 真实的实习/工作/项目经历（口述或材料）；
3. 想投的岗位或 JD（或者「我想找什么样的工作」）。

自动执行：

```text
收集输入 → 建运行时 Profile → 调研对标 JD 与优质简历样例
→ 拆解 JD → 提取经历锚点 → 通用推断包装 → 岗位化改写
→ 套用标准模板 → 逻辑/招聘/排版审计 + 面试追问预演 → 交付简历
→ 自动生成专属面试教材（供用户自学掌握项目、应对追问）
```

**目标：拿到面试，并在面试中讲得圆。** 包装被允许——但每一条包装都必须能回溯到真实经历锚点，且扛得住面试官两轮追问。

**配套：专属面试教材**——简历交付后自动生成一套面试教材（总览 + 每项目一页纸 / 数字口径表 / 深挖问答），结构按「通用骨架 + 岗位专属件 + JD 定制」三层运行时生成：不同人、不同岗位，教材不同。教材给用户自学用，快速掌握每个项目、应对追问。

# 核心机制

## 1. 运行时 Profile（不写死任何假设）

每次任务先抽取运行时 Profile：目标岗位、岗位类型（产品/研发/数据/算法/设计/运营/销售/市场）、版本数、页数字数、模板、项目排序、包装边界。生成前先回显摘要给用户纠偏。

## 2. 真实市场调研

调研 5–8 个近期真实 JD（优先官方招聘页）+ 2–4 份同赛道优质简历样例。JD 关键词成为包装的「翻译词汇表」。

## 3. 经历锚点 + 推断链（核心机制）

每条包装走四段式推断链：

```text
锚点（真实做过什么）→ 推断（简历上写什么）→ 逻辑理由（为什么成立）→ 面试口径（被追问怎么答）
```

内置五种通用推断模式：模块完整性（做了 A 必然做 B）、职责扩展（岗位→上下游环节）、量级合理化（过程→有口径的量化结果）、术语翻译（土话→行业语言）、价值升维（做了什么→业务价值）。

**质量线：面试追问两轮仍能自圆其说。** 讲不圆的回退重写，绝不凭空捏造。

## 4. 三重审计 + 面试追问预演

逻辑审计（推断链成立、数字有口径、无矛盾）、招聘审计（JD 命中与差距）、排版审计（模板验收清单），再模拟 30 分钟面试追问预演，产出**包装台账**（每条包装的推断依据与面试口径），随简历一起交付，是拿面试后的保命材料。

## 5. 版式模板（含照片）

默认模板 A：高密度单栏。个人信息区**右上角放照片**：用户原始资料里有照片就用那张；没有则请用户提供，未提供前放占位框不视为最终版。

## 6. 专属面试教材（自动生成）

简历交付后自动生成 `面试教材/<岗位>/`：00_总览（项目权重、学习路径、全局口径）+ 每项目「一页纸 / 数字口径表 / 深挖问答」通用骨架，岗位专属件按岗位类型（产品/研发/数据/算法/设计/运营/销售/市场）动态生成，问答分组与问题按目标 JD 定制，每个项目必答「与目标岗位的关系」。用户自学即可快速掌握项目、应对面试追问。

# 目录结构

```text
resume-packaging-skill/
├── README.md                          # 本文件（中文主说明）
├── README.en.md                       # English version
├── LICENSE                            # MIT
└── skills/
    └── resume-sample-replica/         # skill 本体（自包含）
        ├── SKILL.md                   # 主指令（13 步流水线）
        ├── README.md                  # skill 级说明（中文）
        ├── references/
        │   ├── profile-schema.md      # 运行时 Profile 字段 + 岗位类型映射
        │   ├── sample-replica-spec.md # 模板 A：高密度单栏复刻细则（含照片规范）
        │   ├── writing-packaging-rubric.md  # 包装、推断链与审计标准
        │   ├── interview-pack-spec.md # 面试教材生成规范（三层运行时生成）
        │   └── domain-packs/
        │       └── ai-agent/          # 可选领域包：AI 产品/Agent 赛道
        ├── examples/
        │   ├── ai-agent-profile.example.md      # 示例 Profile（已匿名化，非默认配置）
        │   └── interview-pack-product-example.md # 面试教材 product 岗参考配置（示例）
        └── templates/
            ├── runtime-profile-template.md  # 每任务 Profile 模板（含照片字段）
            ├── package-ledger-template.md   # 经历锚点与包装台账
            ├── jd-analysis-template.md      # JD 拆解表
            └── interview-pack-template.md   # 面试教材逐项目模板
```

# 安装

skill 是标准 Agent Skill 文件夹（`SKILL.md` + YAML frontmatter），把 `skills/resume-sample-replica/` 复制到对应工具的 skills 目录即可。

### Claude Code / Claude.ai

```bash
git clone https://github.com/uigiuf/resume-packaging-skill.git
mkdir -p ~/.claude/skills
cp -R resume-packaging-skill/skills/resume-sample-replica ~/.claude/skills/
```

### Codex

```bash
git clone https://github.com/uigiuf/resume-packaging-skill.git
mkdir -p ~/.codex/skills
cp -R resume-packaging-skill/skills/resume-sample-replica ~/.codex/skills/
```

### DeepSeek Harness (DSH)

```bash
git clone https://github.com/uigiuf/resume-packaging-skill.git
mkdir -p ~/.dsh/skills
cp -R resume-packaging-skill/skills/resume-sample-replica ~/.dsh/skills/
```

保持 `references/`、`templates/`、`examples/`、`domain-packs/` 子目录完整，skill 按需加载它们。

# 使用

自然语言描述即可：

```text
调用 resume-sample-replica。

我要投 <目标岗位>（JD 链接：……），下面是我的旧简历和真实经历（……）。
请先建立运行时 Profile 并回显摘要，再调研 5–8 个对标 JD 和 2–4 份同赛道优质
简历样例，提取我经历中的真实锚点，用通用推断做严密包装，最大化贴合目标 JD，
套用高密度单栏模板（右上角放照片，资料里有就用，没有请提醒我提供），控制在
约定页数与字数内，做完逻辑/招聘/排版审计和面试追问预演后，交付 Word、
Markdown 和包装台账，并自动生成专属面试教材。
```

触发词：写简历、改简历、简历包装、简历优化、简历 Review、投递简历、JD 拆解、岗位匹配、项目经历改写、简历量化、面试教材、面试配套材料、面试准备、面试复习资料，以及后端/数据/运营/应届生等各类简历。

# 兼容性

- frontmatter 遵循 Agent Skills 约定（`name` + `description`）；额外字段 `whenToUse` 供 DSH 使用，其他工具会忽略；
- 指令与细则为中文，面向中文简历与求职市场；流水线本身与岗位、行业无关；
- Word 交付通过工具的 `office-docx` skill 生成，Markdown 始终交付。

# 免责声明

本 skill 调研公开 JD 与简历样例仅用于对标与措辞参考；岗位可能已下线，投递前需回官方招聘页核验。所有包装内容必须基于使用者自己的真实经历锚点，使用者对简历最终内容负责。

# License

[MIT](./LICENSE) © uigiuf
