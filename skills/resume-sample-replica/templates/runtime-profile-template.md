# 运行时 Profile 填写模板

> 每次任务开始时填一张。字段定义见 `references/profile-schema.md`。
> 标注「(默认，可调整)」的字段表示用户未明确、使用缺省值，不得当作已确认约束。

## 任务 Profile

- target_role（目标岗位）：
- role_family（岗位类型）：
- industry（行业/赛道）：
- target_companies（想对标的大厂/公司，可空）：

## 产出配置

- versions（几份 + 每份定位）：
- template（版式模板，默认 template-a）：
- photo（照片：资料中有/用户提供/待提供）：
- pages（页数上限，默认 2）：
- word_budget（字数口径）：
- project_order（项目排序）：
- module_order（模块顺序）：

## 事实与边界

- fact_boundaries（事实边界 / 不得写入的数字或表述）：
- forbidden_terms（禁用词）：
- hard_skills（必须体现的技能）：
- soft_signals（加分项信号）：
- narrative_anchor（叙事主线，由 role_family 查映射表）：

## 待确认项（仅列影响真实性的关键项）

- [ ]
- [ ]

## 回显给用户的摘要（生成正文前先发）

- 目标：<target_role>，<role_family> 类型
- 产出：<versions>
- 版式：<template>，<pages> 页，字数口径 <word_budget>
- 照片：<photo 状态>
- 项目排序：<project_order>
- 待确认：<关键事实缺口>
