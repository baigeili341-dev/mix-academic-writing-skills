# Workflow Examples

These examples show how the bundled skills complement each other across stages without colliding.

---

## Example 1: English Manuscript (Narrative First → Humanizer Last)

### Raw AI Draft

> In recent years, coastal ecological monitoring has attracted increasing attention. Unfortunately, our
> method only achieves modest gains on urban pixels, though we conduct extensive experiments across a
> wide range of coastal zones. These results prove that our novel framework revolutionizes estuarine
> assessment and paves the way for a transformative paradigm.

### Pass 1 — `anti-defensive-writing-en` (Macro Narrative & Claim Focus)

- Removes self-undermining opener (*"Unfortunately, our method only achieves modest gains..."*) by
  narrowing the comparison scope to the target domain (intertidal & vegetated coastal zones) where
  the method actually delivers value.
- Cuts generic background opener and centers the storyline on the concrete gap and strongest result.

> Existing terrestrial ecological indices confound tidal water fluctuations with vegetation loss in
> estuarine belts. We evaluate our coastal-adapted framework across four estuarine sub-regions, where
> it proves substantially higher stability than conventional indices and establishes a reliable basis
> for coastal assessment.

### Pass 2 — `academic-humanizer` (Final English Copy-Edit & Verb Calibration)

- Preserves the settled narrative structure and claim scope from Pass 1.
- Downgrades over-claiming verbs (`proves`, `establishes`) to match empirical evidence, replaces
  vague magnitude (`substantially higher`) with attributed numbers/tables, and removes leftover
  formulaic phrasing.

> Terrestrial ecological indices confound tidal-water variation with vegetation loss in estuarine
> belts. Across four estuarine sub-regions, the coastal-adapted framework reduces inter-tidal index
> variance by 18–24% relative to the conventional RSEI baseline (Table 2), suggesting improved
> stability for coastal monitoring.

**Why both passes work together:** Pass 1 eliminates *false modesty*; Pass 2 eliminates *unearned
hype* and AI phrasing.

---

## Example 2: Chinese Core-Journal Manuscript (ZH Lane)

For Chinese manuscripts (`《生态学报》`/`《遥感技术与应用》` style), skip `academic-humanizer`
and combine:

1. `rules/academic-writing.md` — enforces evidence-bound verbs ("空间关联/变化"而非"驱动/证明有效"),
   zero extra spaces between Chinese and English/numbers, full-width parentheses, and no inline bold
   labels.
2. `anti-defensive-writing` — tightens the storyline around core findings and deletes defensive
   hedging or lab-log narration.
3. `academic-figure-skill` — generates publication-grade vector figures with consistent typography
   and colorblind-safe palettes.
4. `paper-self-review` — final pre-submission checklist before exporting to Word/LaTeX.

---

## Example 3: Reviewer Rebuttal (Two-Step Polish)

1. Use `review-response` to classify comments (major/minor/misunderstanding), map every change to
   exact manuscript sections/tables, and draft point-by-point replies.
2. For English submissions, run `academic-humanizer` on the drafted rebuttal text to strip generic
   AI politeness filler (*"Thank you for this insightful and pivotal comment..."*) while keeping a
   respectful, concise, evidence-cited tone.
