# Resume Packaging Engine（通用简历包装引擎）

一套**通用、强约束、弱模型也能逐行执行**的简历包装 Skill：不绑定任何用户、岗位或赛道。

任何人提供「原始简历 + 实习/工作/项目经历 + 目标岗位（或 JD）」，引擎按 5 个阶段 + 4 道硬门禁逐行执行：

```text
Phase A：收集输入 → 建运行时 Profile（GATE 1 开工闸门）
Phase B：近期真实 JD 调研（优先 Boss直聘，不调研简历样例，GATE 2 防脑补门禁）→ 跨 JD 频次拆解
Phase C：全量提取经历锚点 → 先建四段式包装台账与三类数字标签（GATE 3 先台账后正文门禁）
Phase D：岗位化改写与反 AI 味清洗 → 精确版式模板 A（Word/Markdown）→ 100 分制 + 6 条一票否决审计与 30 分钟追问预演（GATE 4 返工门禁）→ 交付
Phase E：自动生成与台账 100% 同步的专属面试教材（供用户自学背诵）
```

## 核心机制

- **真实市场调研防脑补（只扒近期真实 JD，不调研简历样例）**：优先通过 Boss直聘及目标公司招聘官网抓 5–8 份近期真实 JD，强制落盘「真实 URL + 抓取日期 + 原文摘录」证据表；联网/反爬受阻时自动降级官网或其他公开平台，若仍不足 3 份则硬性暂停请用户粘贴 JD，**绝不凭记忆编造**；
- **先台账、后正文（四段式推断链）**：每条包装走「锚点 → 推断 → 逻辑理由 → 面试口径」，数字统一打 `[实证]` / `[推断-已备口径]` / `[待用户补数]` 三类标签，确保追问两轮讲得圆；
- **精确可执行的版式模板 A**：完整明确 6 大模块（个人信息左文右照、教育、技能、单/多业务工作经历、项目经历、开源/荣誉）、精确页边距/字体/字号/行距/底边框横线与 1 页/2 页防尾页稀疏铁律；优先 `office-docx`，无插件自动回退 `python-docx`；
- **反 AI 味与一票否决审计**：内置 AI 腔黑名单替换表、100 分制招聘审计、6 条一票否决（Hard Fail）和 30 分钟三轮模拟追问预演，总分 < 85 或触发任一 Hard Fail 强制返工；
- **专属面试教材自动生成**：交付简历后自动产出 `面试教材/<岗位简称>/`，口径与包装台账 100% 同步。

## 目录

```text
resume-sample-replica/
├── SKILL.md                              # 主指令（5 阶段 11 步流水线 + 4 道硬门禁）
├── README.md                             # 本文件
├── references/
│   ├── profile-schema.md                 # 运行时 Profile 字段、动态页数规则与岗位叙事骨架
│   ├── sample-replica-spec.md            # 模板 A：精确全模块排版与 DOCX 参数规范
│   ├── writing-packaging-rubric.md       # 五种推断模式、三类数字标签、AI 腔黑名单与审计门禁
│   ├── interview-pack-spec.md            # 面试教材三层运行时生成规范（Step 11）
│   └── domain-packs/
│       └── ai-agent/                     # 可选赛道辅助参考（严禁替代实时调研）
│           ├── role-matrix.md
│           └── review-standard.md
├── examples/
│   ├── ai-agent-profile.example.md       # 示例 Profile（仅参考，非默认）
│   └── interview-pack-product-example.md # product 岗面试教材示例（仅参考，非默认）
└── templates/
    ├── runtime-profile-template.md       # 运行时 Profile 模板
    ├── jd-analysis-template.md           # 真实 JD 采集证据表 + 跨 JD 高频词拆解模板
    ├── package-ledger-template.md        # 经历锚点与四段式包装台账模板
    └── interview-pack-template.md        # 面试教材逐项目模板
```

## 安装

将整个 `resume-sample-replica/` 文件夹放入支持 Agent Skills 的工具的 Skills 目录，保持所有子目录完整。例如：

```text
~/.claude/skills/resume-sample-replica/SKILL.md
~/.codex/skills/resume-sample-replica/SKILL.md
~/.dsh/skills/resume-sample-replica/SKILL.md
```

## 调用提示词（通用版）

```text
调用 resume-sample-replica。

我要投 <目标城市> 的 <目标岗位>（如有指定 JD 可粘贴链接或原文），下面是我现在的旧简历和真实经历（……）。
请按 Skill 逐阶段严格执行：
1. 建运行时 Profile 并回显摘要；
2. 优先在 Boss直聘（受限时补抓招聘官网/公开平台）调研 5–8 份近期真实 JD，落盘带 URL 与原文摘录的证据表，提炼 P0 必打关键词；
3. 提取真实经历锚点，先建四段式包装台账并标注数字标签，再做岗位化改写与反 AI 味清洗；
4. 严格按模板 A 精确排版参数输出 Word 与 Markdown（右上角放照片，无则占位提醒）；
5. 完成一票否决审计与 30 分钟追问预演后交付，并自动生成与台账同步的专属面试教材。
```

- 仅做诊断：「用 resume-sample-replica 帮我 Review 一下这份简历，先别重写」
- 单独生成面试教材：「用 resume-sample-replica 生成面试教材 / 面试复习资料」
