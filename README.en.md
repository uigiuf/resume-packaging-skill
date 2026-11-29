# Resume Packaging Engine (resume-sample-replica)

> A universal, gate-enforced resume packaging skill for AI agents — engineered so both frontier and lightweight models execute it deterministically step-by-step: live recent JD research (Boss直聘 prioritized, no resume-sample scraping), ledger-first four-part inference packaging, exact single-column layout specs (Word/Markdown), hard-fail audits + mock-interview rehearsal, and an auto-generated interview study pack.
>
> 中文主说明：[README.md](./README.md). Skill instructions, templates, and references are written in Chinese for the Chinese job market.

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blue)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

# What It Does

Given three inputs from any candidate:
1. Their current resume (even a rough one),
2. Their real internship / work / project experience (spoken or local materials),
3. Their target role & city (plus optional target JD),

the skill runs a **5-phase, 4-gate pipeline**:

```text
Phase A: Collect inputs → Build Runtime Profile (GATE 1)
Phase B: Live recent JD research (Boss直聘 first, NO resume-sample scraping, GATE 2 anti-hallucination gate) → Cross-JD frequency analysis
Phase C: Extract experience anchors → Build four-part Packaging Ledger first (GATE 3 ledger-before-prose gate)
Phase D: Role-tailored rewriting & anti-AI-cliché cleanup → Exact Template A layout (Word/Markdown) → 100-pt + 6 Hard-Fail Audit & 30-min mock-interview rehearsal (GATE 4 rework gate) → Deliver
Phase E: Auto-generate a personalized Interview Study Pack synced 100% with the Packaging Ledger
```

**Single goal: maximize interview invitations and ensure every claim survives two rounds of interviewer follow-up.**

# Core Mechanisms

## 1. Runtime Profile + Experience-Based Page Defaults
Nothing is hard-coded. Each task starts with a Runtime Profile summary echoed to the user: **fresh grads / 0–3 years default to 1 full page (85–98% filled); 3+ years default to 2 pages (page 2 ≥ 75% filled — zero sparse trailing pages)**.

## 2. Anti-Hallucination Live JD Research (Boss直聘 First, No Resume Samples)
- **Drops noisy "resume sample research"** completely and focuses 100% on 5–8 recent real JDs.
- **3-Tier Acquisition & Fallback Protocol**: User's target JD (primary benchmark) → Tier 1 Boss直聘 recent postings → Tier 2 official career pages & public job boards when hitting login/anti-bot walls (never bypass CAPTCHAs) → Tier 3 **hard STOP** if fewer than 3 real JDs are obtained (never fabricate JDs from memory; ask the user to paste 3–5 Boss直聘 JDs).
- **Evidence Gate (GATE 2)**: Every recorded JD must include company, role, platform, real URL (or "user-provided"), date, and ≥2 verbatim excerpts, followed by cross-JD keyword frequency analysis (6–10 P0 target keywords).

## 3. Ledger-First Four-Part Inference Chains + Unified 3-Tier Number Tags
Every packaged claim must pass GATE 3 in `03_经历锚点与包装台账.md` before writing resume prose:

```text
Anchor (real action) → Inference (resume wording) → Logical rationale (no leaps) → Interview script (defends 2 follow-up rounds)
```

All numbers across the ledger and interview pack use three consistent tags: `[实证]` (verified), `[推断-已备口径]` (reasonable estimate with methodology for user confirmation), and `[待用户补数]` (cannot be estimated; never fabricated).

## 4. Exact, Executable Layout Spec (Template A: Dense Single-Column + Photo)
Eliminates ambiguous layout advice with concrete DOCX parameters covering all 6 modules (borderless 2-column header with 25×35mm top-right photo or placeholder box, education, categorized skills, single- vs. multi-track work/internship layout, project experience, optional open-source/awards), exact margins/fonts/pt sizes/line spacing, true Word bottom-border section lines (no manual `━━━`), right-aligned tab stops for dates, and zero decorative emojis. Prefers `office-docx` when installed and falls back cleanly to `python-docx`.

## 5. Anti-AI-Cliché Cleanup + 6 Hard-Fail Audit Gates + 30-Min Rehearsal
Includes an explicit blacklist of hollow AI clichés with concrete rewrites, a 100-point rubric, 6 Hard-Fail conditions (fabricated entities, broken inference chains, ungrounded numbers, AI clichés/copied JD skills, broken pagination/layout, skipped JD research), and mandatory rework whenever score < 85 or any Hard Fail triggers.

## 6. Auto-Generated Interview Study Pack
Automatically produces `面试教材/<role>/` after resume delivery: overview + per-project one-pager, number-methodology table, role-specific docs, and JD-customized four-layer Q&A, 100% synced with the Packaging Ledger.

# Repository Structure

```text
resume-packaging-skill/
├── README.md                          # Main README (Chinese)
├── README.en.md                       # This file
├── LICENSE                            # MIT
└── skills/
    └── resume-sample-replica/         # Self-contained skill folder
        ├── SKILL.md                   # Main instructions (5 phases, 11 steps, 4 gates)
        ├── README.md                  # Skill-level docs (Chinese)
        ├── references/
        │   ├── profile-schema.md      # Runtime Profile schema, page defaults, role skeletons
        │   ├── sample-replica-spec.md # Exact Template A layout & DOCX spec
        │   ├── writing-packaging-rubric.md  # Inference patterns, number tags, anti-AI blacklist, audits
        │   ├── interview-pack-spec.md # 3-layer interview study pack spec
        │   └── domain-packs/
        │       └── ai-agent/          # Optional reference pack (never replaces live JD research)
        ├── examples/
        │   ├── ai-agent-profile.example.md
        │   └── interview-pack-product-example.md
        └── templates/
            ├── runtime-profile-template.md
            ├── jd-analysis-template.md
            ├── package-ledger-template.md
            └── interview-pack-template.md
```

# Installation

Copy `skills/resume-sample-replica/` into your agent tool's skills directory (keeping all subfolders intact):

```bash
git clone https://github.com/uigiuf/resume-packaging-skill.git
# Claude Code:   mkdir -p ~/.claude/skills && cp -R resume-packaging-skill/skills/resume-sample-replica ~/.claude/skills/
# Codex:         mkdir -p ~/.codex/skills  && cp -R resume-packaging-skill/skills/resume-sample-replica ~/.codex/skills/
# DSH:           mkdir -p ~/.dsh/skills    && cp -R resume-packaging-skill/skills/resume-sample-replica ~/.dsh/skills/
```

# Disclaimer

Live JD research is solely for capability benchmarking and wording calibration; verify live posting status on official career pages before applying. All packaged content must stay anchored to the user's real experience, and the user owns final responsibility for their resume.

# License

[MIT](./LICENSE) © uigiuf
