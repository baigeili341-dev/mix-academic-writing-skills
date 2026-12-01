<div align="center">

# Mix Academic Writing Skills

**An integrated, conflict-free academic writing, figure creation, narrative framing, humanizing, and review skill suite for Antigravity, Codex, and Claude Code.**

[![license](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-2f8f57?style=flat-square)](LICENSE)
&nbsp;![version](https://img.shields.io/badge/version-1.0.0-2f8f57?style=flat-square)
&nbsp;![skills](https://img.shields.io/badge/skills-9_skills_+_1_rule-1c1a15?style=flat-square)
&nbsp;![compatible](https://img.shields.io/badge/compatible-Antigravity_%7C_Codex_%7C_Claude_Code-555?style=flat-square)
&nbsp;[![中文](https://img.shields.io/badge/README-中文版-1f6feb?style=flat-square)](README_ZH.md)

</div>

---

## Why this bundle exists

Academic writing skills on GitHub solve different slices of the manuscript lifecycle, and installing them side-by-side often causes trigger collisions or opposing edits:

- **Drafting skills** (`scientific-writing`, `research-paper-writer`) build IMRAD / IEEE / ACM skeletons.
- **Narrative skills** (`anti-defensive-writing`, `anti-defensive-writing-en`) restructure the story like a press conference and remove self-undermining prose.
- **Polishing skills** (`academic-humanizer`) strip English AI tells and dial back over-claiming verbs (`prove` → `show empirically`) while preserving structure, numbers, and citations.
- **Figure & review skills** (`academic-figure-skill`, `paper-self-review`, `peer-review`, `review-response`) handle publication-grade plots, pre-submission checks, and rebuttals.

This repository packages all **9 complementary skills + 1 baseline rule** into a single staged pipeline with scoped triggers so each skill handles its own stage without fighting the others.

---

## Staged workflow (no-conflict design)

```text
Stage 1: Draft        ──▶  scientific-writing / research-paper-writer
Stage 2: Figures      ──▶  academic-figure-skill
Stage 3: Narrative    ──▶  anti-defensive-writing (ZH) / anti-defensive-writing-en (EN)
Stage 4: Final Polish ──▶  academic-humanizer (EN prose & NSF/NIH proposals ONLY)
Stage 5: Review       ──▶  paper-self-review / peer-review
Stage 6: Rebuttal     ──▶  review-response
Always-on Baseline    ──▶  rules/academic-writing.md (evidence boundary, ZH style, Word/OMML)
```

### How complementary skills avoid conflict

1. **`anti-defensive-writing(-en)` vs. `academic-humanizer`:**
   - Run `anti-defensive-writing(-en)` **first** to lock in the macro narrative and remove false modesty (*"unfortunately"*, *"merely"*, *"limited improvement"*).
   - Run `academic-humanizer` **last** on English text only, to remove unearned hype (*"prove"*, *"revolutionize"*, *"paves the way"*) and English AI tells (*"delve"*, *"underscore"*, em-dashes, overlong sentences) without touching structure, numbers, or citations.
   - `academic-humanizer`'s trigger description in this repo is pre-scoped so it does **not** fire on Chinese manuscripts or macro restructuring.
2. **Chinese vs. English lane:**
   - **Chinese manuscripts**: `rules/academic-writing.md` + `anti-defensive-writing` + `academic-figure-skill` + `paper-self-review` / `review-response`.
   - **English manuscripts & NSF/NIH grants**: full pipeline including `academic-humanizer` as the final copy-editing pass.

---

## What's included

| Stage | Name | Path | Scope |
| :--- | :--- | :--- | :--- |
| Baseline | **academic-writing** | [`rules/academic-writing.md`](rules/academic-writing.md) | Evidence boundaries, Chinese core-journal prose style, typography, Word/OMML safety |
| 1. Draft | **scientific-writing** | [`skills/scientific-writing/SKILL.md`](skills/scientific-writing/SKILL.md) | IMRAD full-paragraph scientific drafting, citations, reporting guidelines (CONSORT/STROBE/PRISMA) |
| 1. Draft | **research-paper-writer** | [`skills/research-paper-writer/SKILL.md`](skills/research-paper-writer/SKILL.md) | Formal IEEE / ACM conference & journal paper drafting |
| 2. Figures | **academic-figure-skill** | [`skills/academic-figure-skill/SKILL.md`](skills/academic-figure-skill/SKILL.md) | Nature/Cell/Science publication-grade scientific figures (29 plot types, 4-pass QA, vector PDF) |
| 3. Narrative | **anti-defensive-writing** | [`skills/anti-defensive-writing/SKILL.md`](skills/anti-defensive-writing/SKILL.md) | Chinese macro narrative framing — eliminate defensive writing & experiment-diary prose |
| 3. Narrative | **anti-defensive-writing-en** | [`skills/anti-defensive-writing-en/SKILL.md`](skills/anti-defensive-writing-en/SKILL.md) | English macro narrative framing — press-conference storyline & claim focus |
| 4. Polish | **academic-humanizer** | [`skills/academic-humanizer/SKILL.md`](skills/academic-humanizer/SKILL.md) | Final-pass English AI-tell removal, claim↔evidence verb calibration, voice matching, NSF/NIH grants |
| 5. Review | **paper-self-review** | [`skills/paper-self-review/SKILL.md`](skills/paper-self-review/SKILL.md) | Pre-submission quality assurance checklist & readiness verdict |
| 5. Review | **peer-review** | [`skills/peer-review/SKILL.md`](skills/peer-review/SKILL.md) | Structured manuscript & grant peer review |
| 6. Rebuttal | **review-response** | [`skills/review-response/SKILL.md`](skills/review-response/SKILL.md) | Reviewer comment classification & point-by-point rebuttal drafting |

More concrete end-to-end walkthroughs are in [`examples/workflow-examples.md`](examples/workflow-examples.md).

---

## Install

### Option A: Antigravity (as a global plugin)

```bash
git clone https://github.com/baigeili341-dev/mix-academic-writing-skills.git ~/.gemini/config/plugins/mix-academic-writing-skills
# Optional: install the always-on baseline rule
cp ~/.gemini/config/plugins/mix-academic-writing-skills/rules/academic-writing.md ~/.gemini/config/rules/academic-writing.md
```

### Option B: Antigravity / Codex / Claude Code (as individual global skills)

Clone anywhere, then copy the `skills/*` folders you want into your agent's global skills directory:

- **Antigravity**: `~/.gemini/config/skills/`
- **Codex**: `~/.codex/skills/`
- **Claude Code**: `~/.claude/skills/`

**PowerShell (Windows):**

```powershell
git clone https://github.com/baigeili341-dev/mix-academic-writing-skills.git
Copy-Item .\mix-academic-writing-skills\skills\* -Destination "$HOME\.gemini\config\skills\" -Recurse -Force
Copy-Item .\mix-academic-writing-skills\skills\* -Destination "$HOME\.codex\skills\" -Recurse -Force
Copy-Item .\mix-academic-writing-skills\rules\academic-writing.md -Destination "$HOME\.gemini\config\rules\" -Force
```

**macOS / Linux:**

```bash
git clone https://github.com/baigeili341-dev/mix-academic-writing-skills.git
cp -r mix-academic-writing-skills/skills/* ~/.claude/skills/
```

---

## Usage

Invoke the skill matching your current stage:

```text
# 1. Structure & macro narrative (EN)
/anti-defensive-writing-en
Rewrite my Abstract and Introduction around our strongest finding.

# 2. Final English sentence-level polish (after narrative is fixed)
/academic-humanizer
Polish Section 3 and 4; match my voice from prior_paper.pdf; target venue: Remote Sensing of Environment.

# 3. Publication-grade figure
/academic-figure-skill
Build a multi-panel trend & ablation figure for Nature-style two-column layout.

# 4. Pre-submission audit
/paper-self-review
Check manuscript_final.md for completeness and reviewer attack surfaces.
```

---

## Ethics and disclosure

These skills are drafting, structuring, visualization, and copy-editing aids. They must never be used to fabricate data, alter numbers/citations, or evade journal AI-disclosure policies. Always verify every numerical result, statistical test, and citation against primary sources and follow the disclosure policy of your target venue.

---

## Acknowledgments & Licenses

This repository integrates and adapts upstream open-source skills alongside custom writing rules. Each bundled skill preserves its original license inside its folder:

- **[AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)** (MIT) — English academic prose humanizer & NSF/NIH proposal mode.
- **academic-figure-skill** (Apache-2.0) — Publication-grade scientific figure pipeline and QA checks.
- **scientific-writing** (MIT, K-Dense Inc.) — IMRAD scientific drafting & reporting guidelines.
- **anti-defensive-writing / anti-defensive-writing-en** — Press-conference narrative framing for Chinese and English manuscripts.
- **research-paper-writer, paper-self-review, peer-review, review-response** — Drafting, self-review, peer-review, and rebuttal workflows.

Repository glue, workflow documentation, and `rules/academic-writing.md` are licensed under [MIT](LICENSE).
