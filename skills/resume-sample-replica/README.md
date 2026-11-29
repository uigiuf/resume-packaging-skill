# Resume Packaging Engine（通用简历包装引擎）

一套**通用**的简历包装 Skill：不绑定任何用户、岗位或赛道。

任何人提供「原始简历 + 实习/工作/项目经历 + 想投的对标岗位（或 JD）」，
引擎自动完成：

``` text
收集输入 → 建运行时 Profile → 调研对标 JD 与优质简历样例
→ 拆解 JD → 提取经历锚点 → 通用推断包装 → 岗位化改写
→ 套用标准模板 → 逻辑/招聘/排版审计 + 面试追问预演 → 交付简历
→ 自动生成专属面试教材（供用户自学掌握项目、应对追问）
```

## 核心理念

- **目标**：拿到面试机会，并在面试中讲得圆；
- **包装允许**：简历可以包装，包装从真实经历出发，靠行业通用逻辑做严密推断；
- **质量线**：每一条包装都必须能回溯到真实经历锚点，且面试追问两轮仍能自圆其说；
- **交付包装台账**：每条推断的「锚点 → 推断 → 逻辑理由 → 面试口径」随简历一起给候选人；
- **面试教材自动生成**：简历交付后自动编一套专属面试教材，按「通用骨架 + 岗位专属件 + JD 定制」三层运行时生成，不同人不同岗位教材不同，供用户自学快速掌握项目。

## 三层架构

1. **引擎层（通用，不变）**：13 步工作流、推断链规范、包装台账、三重审计 + 面试追问预演、面试教材生成——与岗位方向无关；
2. **运行时 Profile（每任务动态）**：目标岗位、岗位类型、版本数、字数、模板、项目排序、照片、包装边界，全部从用户输入抽取，不写死；
3. **可插拔领域包 + 模板**：AI Agent 只是第一个领域包；高密度单栏只是默认模板 A，均可替换。

## 目录

``` text
resume-sample-replica/
├── SKILL.md                              # 通用引擎主指令（13 步工作流）
├── README.md
├── references/
│   ├── profile-schema.md                 # 运行时 Profile 字段定义 + 岗位类型映射
│   ├── sample-replica-spec.md            # 模板 A：高密度单栏复刻细则（含右上角照片规范）
│   ├── writing-packaging-rubric.md       # 包装、推断链与审计标准
│   ├── interview-pack-spec.md            # 面试教材生成规范（三层运行时生成）
│   └── domain-packs/
│       └── ai-agent/                     # 领域包 1：AI 产品/Agent 赛道（可选引用）
│           ├── role-matrix.md
│           └── review-standard.md
├── examples/
│   ├── ai-agent-profile.example.md       # 某用户历史配置示例（已匿名化，仅参考，非默认）
│   └── interview-pack-product-example.md # 面试教材 product 岗参考配置（示例，非默认）
└── templates/
    ├── runtime-profile-template.md       # 每任务必填的 Profile 模板（含照片字段）
    ├── package-ledger-template.md        # 经历锚点与包装台账
    ├── jd-analysis-template.md           # JD 拆解表
    └── interview-pack-template.md        # 面试教材逐项目模板（通用骨架 + 岗位专属件）
```

## 安装

将整个文件夹放入支持 Agent Skills 的工具的 Skills 目录，保留各子目录。例如：

``` text
~/.codex/skills/resume-sample-replica/SKILL.md
~/.codex/skills/resume-sample-replica/references/...
```

## 调用提示词（通用版）

``` text
调用 resume-sample-replica。

我要投 <目标岗位>（附 JD 链接/原文：……），下面是我不成型的简历和经历（……）。
请先建立运行时 Profile 并回显摘要，再调研 5–8 个对标 JD 和 2–4 份同赛道优质简历样例，
拆解岗位要求，提取我经历中的真实锚点，用通用推断做严密包装，最大化贴合目标 JD，
套用高密度单栏模板（右上角放照片，资料里有就用，没有请提醒我提供），
控制在约定页数与字数内，做完逻辑/招聘/排版审计和面试追问预演后，
交付 Word、Markdown 和包装台账，并自动生成专属面试教材。
```

单独生成面试教材：「生成面试教材 / 面试配套材料 / 面试复习资料」。

## 版本边界

- 默认模板 A 的复刻依据是两张简历截图，无法确认的字体、字号、页边距以合理推算补齐；
- 领域包与其中的 JD 样本是岗位要求证据，不是候选人能力证据；
- 每次具体投递仍需核验最新 JD 与岗位状态；
- 示例 Profile 与示例教材配置（examples/）仅作参考，不作为任何新任务的默认配置。
