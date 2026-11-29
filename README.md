# 通用简历包装引擎（resume-sample-replica）

> 面向 AI Agent 的通用简历包装 Skill：无论强模型还是轻量模型，都能按硬门禁逐行执行——抓取近期真实 JD（优先 Boss直聘）、先建四段式包装台账再改写、套用精确参数的高密度单栏模板、经一票否决审计与面试追问预演后交付，并自动生成专属面试教材。
>
> English version: [README.en.md](./README.en.md)

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blue)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

# 它能做什么

不是模板套版器，也不是凭空瞎编的润色器，而是一套**带硬门禁的「简历逆向工程、包装与面试准备引擎」**。输入三样东西：

1. 现在的简历（再烂也行）；
2. 真实的实习/工作/项目经历（口述或本地材料）；
3. 想投的目标岗位与城市（以及可选的目标 JD）。

引擎按 **5 阶段 + 4 道硬门禁**自动逐行执行：

```text
Phase A：收集输入 → 建运行时 Profile（GATE 1 开工闸门）
Phase B：近期真实 JD 调研（优先 Boss直聘，不调研简历样例，GATE 2 防脑补门禁）→ 跨 JD 频次拆解
Phase C：全量提取经历锚点 → 先建四段式包装台账（GATE 3 先台账后正文门禁）
Phase D：岗位化改写与反 AI 味清洗 → 套用精确版式模板 A（Word/Markdown）→ 一票否决审计 + 30 分钟追问预演（GATE 4 返工门禁）→ 交付
Phase E：自动生成与台账 100% 同步的专属面试教材（供用户自学背诵）
```

**唯一目标：最大化面试邀约率，并保证进入面试后扛住两轮深挖。**

# 核心机制

## 1. 运行时 Profile + 经验段位自动判定
不写死任何岗位、页数或排序。每次任务先抽运行时 Profile 并回显摘要：**应届 / 0–3 年默认 1 页（占满 85%–98%），3 年以上默认 2 页（第 2 页 ≥ 75%，绝不留稀疏尾页）**。仅当缺少致命信息时暂停一次追问，其余带默认值直接推进。

## 2. 防脑补真实市场调研（只扒近期真实 JD，优先 Boss直聘）
- **砍掉无用的「调研简历样例」**，100% 聚焦 5–8 份近期真实 JD；
- **三级采集降级协议**：用户提供主标靶 JD → Tier 1 优先检索/抓取 Boss直聘近期真实岗位 → Tier 2 遇登录墙/反爬/正文截断时，立即补抓目标公司招聘官网及其他公开招聘平台（严禁绕过验证码）→ Tier 3 无联网或有效真实 JD < 3 份时**硬性暂停**，请用户粘贴 Boss直聘 JD 文本/截图，**严禁凭记忆编造**；
- **证据落盘门禁（GATE 2）**：每份收录 JD 必须填写公司、岗位、来源平台、真实 URL、日期与 ≥ 2 句原文摘录，并做跨 JD 高频词统计，产出 6–10 个 P0 必打关键词。

## 3. 先台账、后正文：四段式推断链 + 三类数字标签
每条拟写入简历的包装点必须先在 `03_经历锚点与包装台账.md` 跑通四段式（GATE 3）：

```text
锚点（真实做过什么）→ 推断（简历怎么写）→ 逻辑理由（行业因果链，不跳步）→ 面试口径（追问两轮怎么答）
```

内置五种通用推断模式（含正反例边界）与全链路统一的**三类数字标签**：
- `[实证]`：来自真实资料/日志/口述的数字；
- `[推断-已备口径]`：合理量级估算 + 完整估算逻辑，交付时提醒用户核对；
- `[待用户补数]`：无法合理推算的业务体量数字，严禁拍脑袋填数。

## 4. 精确可执行的版式模板 A（高密度单栏 + 右上角照片）
彻底消除模糊排版描述，明确到可直接写代码执行的精确参数：
- **全 6 大模块完整规范**：个人信息（左文右照 2 列无边框表 + 25×35mm 居中裁剪或占位框 + 无照模式）、教育背景（1–2 行）、专业技能（3–5 分类行，禁"精通"与照抄 JD）、工作/实习经历（明确区分「实习/单业务线」vs「多业务线」）、项目经历、开源/荣誉（可选）；
- **精确 DOCX 参数**：A4、页边距、字体字号、固定行距、Word 段落底边框横线（严禁手打 `━━━`）、制表位右对齐日期、悬挂缩进实心方块 `▪`、严禁装饰性 Emoji；
- **零外部插件死链**：优先使用 `office-docx` 等内置技能，未安装时自动用 `python-docx` 生成并支持 LibreOffice 转图视觉校验。

## 5. 反 AI 味清洗 + 一票否决审计 + 30 分钟追问预演
- 内置 **AI 腔黑名单与替换表**（清理「深度赋能」「全链路闭环」「显著提升」「助力业务高质量发展」等一眼假的套话）；
- **100 分制五维审计 + 6 条一票否决项（Hard Fail）**：触发任一 Hard Fail（虚假主体、断链穿帮、悬空数字、AI 腔/照抄 JD、版面破损、跳过真实调研）或总分 < 85 分，**强制返工**，绝不带病交付。

## 6. 专属面试教材（交付后自动生成，与台账 100% 同步）
简历交付后自动产出 `面试教材/<岗位简称>/`：00_总览（项目权重、考前三步学习路径、全局统一口径）+ 每项目「一页纸 / 数字口径表 / 深挖问答」通用骨架 + 按 `role_family` 动态生成的岗位专属件 + 按目标 JD 定制的四层追问。口径与数字标签 100% 继承包装台账。

# 目录结构

```text
resume-packaging-skill/
├── README.md                          # 本文件（中文主说明）
├── README.en.md                       # English version
├── LICENSE                            # MIT
└── skills/
    └── resume-sample-replica/         # skill 本体（自包含）
        ├── SKILL.md                   # 主指令（5 阶段 11 步流水线 + 4 道硬门禁）
        ├── README.md                  # skill 级说明（中文）
        ├── references/
        │   ├── profile-schema.md      # 运行时 Profile 字段、动态页数规则与岗位叙事骨架
        │   ├── sample-replica-spec.md # 模板 A：精确全模块排版与 DOCX 参数规范
        │   ├── writing-packaging-rubric.md  # 五种推断模式、三类数字标签、AI 腔黑名单与审计门禁
        │   ├── interview-pack-spec.md # 面试教材三层运行时生成规范
        │   └── domain-packs/
        │       └── ai-agent/          # 可选赛道辅助参考（严禁替代实时调研）
        ├── examples/
        │   ├── ai-agent-profile.example.md      # 示例 Profile（仅参考，非默认）
        │   └── interview-pack-product-example.md # 面试教材 product 岗示例
        └── templates/
            ├── runtime-profile-template.md  # 运行时 Profile 模板
            ├── jd-analysis-template.md      # 真实 JD 采集证据表 + 跨 JD 高频词拆解模板
            ├── package-ledger-template.md   # 经历锚点与四段式包装台账模板
            └── interview-pack-template.md   # 面试教材逐项目模板
```

# 安装

本仓库为标准 Agent Skill（`SKILL.md` + YAML frontmatter），将 `skills/resume-sample-replica/` 复制到对应工具的 skills 目录即可。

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

请保持 `references/`、`templates/`、`examples/` 子目录完整。

# 使用

自然语言描述即可：

```text
调用 resume-sample-replica。

我要投 <目标城市> 的 <目标岗位>（可选：目标 JD 链接/原文），下面是我的旧简历和真实经历（……）。
请按 Skill 逐阶段严格执行：先建运行时 Profile 并回显摘要，优先在 Boss直聘（受限时补抓招聘官网）调研 5–8 份近期真实 JD 并落盘证据表，提取真实经历锚点先建包装台账再改写，按模板 A 精确排版参数交付 Word/Markdown 与台账，完成审计与面试追问预演后自动生成专属面试教材。
```

- 仅做诊断：「帮我用 resume-sample-replica Review 这份简历，先别重写」
- 单独生成面试教材：「用 resume-sample-replica 生成面试教材 / 面试复习资料」

# 兼容性

- frontmatter 遵循 Agent Skills 约定（`name` + `description`）；`whenToUse` 供 DSH 使用，其他工具自动忽略；
- 面向中文求职市场，流程与岗位/行业无关，兼顾强模型与轻量级模型的可执行性；
- Word 生成优先使用宿主环境的 `office-docx` 类技能，未安装时自动回退 `python-docx`，Markdown 始终交付。

# 免责声明

本 skill 调研公开招聘 JD 仅用于岗位能力对标与措辞参考；岗位状态以官方招聘页为准。所有包装内容均须基于使用者真实经历锚点，使用者对简历最终内容负责。

# License

[MIT](./LICENSE) © uigiuf
