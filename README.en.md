# Resume Packaging Engine (resume-sample-replica)

> A universal resume packaging skill for AI agents: turn anyone's rough resume + real experience + target job into an interview-ready, JD-aligned resume — via real market research and rigorous, traceable packaging.
>
> 中文主说明：[README.md](./README.md)。Skill 指令、模板与参考细则均为中文（面向中文简历场景），跨工具通用。

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blue)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

# What It Does

This skill is a complete **"resume reverse-engineering and packaging engine"**, not a template filler. Given three inputs from anyone:

1. their current resume (even a terrible one),
2. their real internship / work / project experience (spoken or as materials),
3. a target role or JD (or just "the kind of job I want"),

it automatically runs:

```text
Collect input → Build runtime Profile → Research target JDs & top-tier resume
samples → Deconstruct JD requirements → Extract experience anchors →
Inference-based packaging → Role-specific rewriting → Apply standard layout
template → Logic / hiring / layout audits + mock-interview rehearsal → Deliver
→ Auto-generate a personalized interview study pack
```

**Goal: get the interview, and survive it.** Packaging is allowed — but every packaged claim must trace back to a real experience anchor and survive two rounds of interviewer follow-up.

**Bonus: a personalized interview study pack**, auto-generated right after resume delivery (overview + per-project one-pager / number-methodology table / deep-dive Q&A). The pack structure is assembled at runtime from three layers — universal skeleton + role-specific documents (product / engineer / data / algorithm / design / ops / sales / marketing) + JD-customized Q&A — so it adapts to any person and any role. The user studies it to master every project before the interview.

# How It Works

## 1. Runtime Profile (no hard-coded assumptions)

Every task starts by extracting a *Runtime Profile* from the user's input: target role, role family (product / engineer / data / algorithm / design / ops / sales / marketing), number of versions, page & word budgets, template, project ordering, packaging boundaries. Nothing is preset. A short profile summary is echoed back to the user for correction before generation.

## 2. Real market research

The skill researches 5–8 recent JDs (official career pages preferred) and 2–4 top-tier resume samples in the same track. JD keywords become the "translation vocabulary" used for packaging.

## 3. Experience anchors + inference chains (the core mechanism)

Every packaged bullet must follow a four-part inference chain:

```text
Anchor (what the person really did)
  → Inference (what the resume says)
    → Logical rationale (why the inference holds, industry-general logic)
      → Interview script (how to defend it when asked)
```

Five general inference patterns are built in: module-completeness (did A ⇒ necessarily did B), responsibility-extension (role ⇒ adjacent duties), magnitude-rationalization (process ⇒ defensible quantified results), terminology-translation (plain words ⇒ industry language), and value-elevation (what was done ⇒ business value).

**Quality line: can the candidate still explain it after two rounds of follow-up?** Anything that collapses gets rewritten or downgraded — never fabricated from nothing.

## 4. Triple audit + mock-interview rehearsal

Logic audit (inference chains hold, numbers have a tellable methodology, no contradictions), hiring audit (JD coverage and gaps), layout audit (template checklist), then a simulated 30-minute interview that produces the **packaging ledger** — the anchor → inference → rationale → interview script for every claim. The ledger ships with the resume as pre-interview preparation material.

## 5. Layout template & photo

Default template A: dense single-column. A **photo goes in the top-right corner** of the personal-info section: reuse the photo found in the user's uploaded materials if present; otherwise ask the user to provide one (a placeholder box is used until then).

## 6. Interview study pack (auto-generated)

Right after resume delivery, the skill auto-generates `面试教材/<role>/`: a `00_总览` (project weights, study path, unified talking points) plus per-project universal skeletons (one-pager / number-methodology table / deep-dive Q&A), role-specific documents chosen by role family, and Q&A groups customized from the target JD. Every project must answer "how does this relate to the target role". The pack is study material for the candidate, not for the interviewer.

# Repository Structure

```text
resume-packaging-skill/
├── README.md                          # main README (Chinese)
├── README.en.md                       # this file (English)
├── LICENSE                            # MIT
└── skills/
    └── resume-sample-replica/         # the skill, self-contained
        ├── SKILL.md                   # main instructions (13-step pipeline)
        ├── README.md                  # skill-level docs (Chinese)
        ├── references/
        │   ├── profile-schema.md      # Runtime Profile fields + role-family mapping
        │   ├── sample-replica-spec.md # Layout template A: dense single-column spec (incl. photo rule)
        │   ├── writing-packaging-rubric.md  # packaging, inference chains, audits
        │   ├── interview-pack-spec.md # interview study pack spec (3-layer runtime generation)
        │   └── domain-packs/
        │       └── ai-agent/          # optional domain pack: AI PM / Agent roles
        │           ├── role-matrix.md
        │           └── review-standard.md
        ├── examples/
        │   ├── ai-agent-profile.example.md      # example profile (anonymized, NOT a default)
        │   └── interview-pack-product-example.md # product-role pack config (example)
        └── templates/
            ├── runtime-profile-template.md  # per-task Profile form (incl. photo field)
            ├── package-ledger-template.md   # anchor & packaging ledger
            ├── jd-analysis-template.md      # JD decomposition table
            └── interview-pack-template.md   # interview pack per-project template
```

# Installation

The skill is a standard Agent Skill folder (`SKILL.md` with YAML frontmatter). Install by copying `skills/resume-sample-replica/` into your tool's skills directory.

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

Keep the `references/`, `templates/`, `examples/`, and `domain-packs/` subfolders intact — the skill loads them on demand.

# Usage

Just describe your situation in natural language:

```text
调用 resume-sample-replica / Use the resume-sample-replica skill.

I want to apply for <target role> (JD link: ...). Here is my messy old resume
and my real experience (......).

First build a runtime Profile and echo the summary; then research 5-8 target
JDs and 2-4 top-tier resume samples in the same track; extract my real
experience anchors; package them with rigorous inference chains to maximize
JD fit; apply the dense single-column template (photo in the top-right corner
— reuse one from my materials, or remind me to provide it) within the agreed
page/word budget; run logic/hiring/layout audits plus a mock-interview
rehearsal; deliver the Word file, Markdown, the packaging ledger, and
auto-generate my personalized interview study pack.
```

Trigger words that match this skill: 写简历、改简历、简历包装、简历优化、简历 Review、投递简历、JD 拆解、岗位匹配、项目经历改写、简历量化、面试教材、面试配套材料、面试准备、面试复习资料 (plus backend / data / ops / fresh-grad resume variants).

# Compatibility

- Frontmatter follows the Agent Skills convention (`name` + `description`); the extra `whenToUse` field is used by DSH and ignored by other tools.
- Skill instructions and references are written in Chinese, targeting Chinese-language resumes and job markets. The pipeline itself is role- and industry-agnostic.
- Word output is produced via the `office-docx` skill in tools that provide it; Markdown is always delivered.

# Disclaimer

The skill researches publicly available job postings and resume samples for benchmarking and wording guidance only; job posts may expire and must be re-verified against official career pages before applying. All packaged content must be based on the user's own real experience anchors, and the user is responsible for the final content of their resume.

# License

[MIT](./LICENSE) © uigiuf
