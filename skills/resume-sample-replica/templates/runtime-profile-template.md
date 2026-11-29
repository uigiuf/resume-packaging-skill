# 运行时 Profile 填写模板

> 每次任务开始时（Step 1）填一张并落盘到 `01_运行时Profile.md`。字段定义见 `references/profile-schema.md`。
> 凡用户未明确指定、采用缺省值的字段，必须标注 `（默认，可调整）`。

## 1. 任务与调研定位

- `target_role`（目标岗位）：
- `role_family`（岗位类型及主副视角）：
- `target_city`（目标城市，用于 Boss直聘 JD 调研）：
- `industry`（目标行业/赛道）：
- `experience_level`（经验段位：`应届/实习` / `1–3年社招` / `3年以上社招`）：
- `target_companies`（想投递/对标公司，可空）：
- `user_provided_jds`（用户已提供的主标靶 JD 数量及来源）：

## 2. 产出与版式配置

- `versions`（产出几份 + 每份定位）：
- `template`（版式模板，默认 `template-a` 高密度单栏）：
- `photo`（照片状态：`资料已提取(路径)` / `用户提供` / `待提供` / `不要照片`）：
- `pages`（目标页数：应届/0–3 年默认 1 页，3 年以上默认 2 页）：
- `word_budget`（正文字数口径）：
- `project_order`（经历与项目排序）：
- `module_order`（模块顺序）：

## 3. 能力重点与红线边界

- `narrative_anchor`（叙事主线，按 `role_family` 查映射表）：
- `fact_boundaries`（用户明确禁止写入的经历/表述）：
- `forbidden_terms`（额外禁用词；默认叠加 `writing-packaging-rubric.md` AI 腔黑名单）：
- `hard_skills`（Step 3 真实 JD 拆解后回填）：
- `soft_signals`（Step 3 真实 JD 拆解后回填）：

## 4. Gate 1 致命缺口检查（仅限 3 类才暂停追问）

- [ ] 是否有明确目标岗位或可从经历反推方向？
- [ ] 是否拿到了旧简历或真实经历/项目材料（非空且足够提取锚点）？
- [ ] 待确认项（仅列阻塞项或交付前需补充项，如照片）：

## 5. 回显给用户的极简摘要（进入 Step 2 前先发）

- **目标**：`<target_role>`（`<role_family>`），调研城市 `<target_city>`
- **段位与产出**：`<experience_level>`，`<versions>`，默认 `<pages>` 页（字数口径 `<word_budget>`）
- **版式与照片**：`<template>`，照片状态：`<photo>`
- **项目排序**：`<project_order>`
- **待确认 / 提醒**：`<无阻塞直接开干，或列出需补充的 3–5 个关键问题>`
