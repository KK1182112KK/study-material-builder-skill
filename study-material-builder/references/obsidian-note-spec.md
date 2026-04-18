# Obsidian Note Spec

Use this file as the contract for generated note structure.
Use [obsidian-layout-patterns.md](obsidian-layout-patterns.md) for concrete
layout blocks and scanability patterns.

## Core notes

Every study package must include:

- a Reader note aligned to the source flow and anchored directly in the source
- a Study Guide note aligned to the same sections and written as the main
  explanation surface

Mode-specific extras such as hub notes, concept cards, proof scaffolds, or
exercise trackers are defined in `references/source-modes.md`.

Core intent:

- Reader is source-first. It should make the original material easy to read
  inside Obsidian and keep the user anchored to the source.
- Study Guide is explanation-first. It should help the user understand and
  review the material without constantly re-parsing the raw source, especially
  when the user does not yet have strong domain-specific or mathematical
  background.

## Paper Hub contract

Paper mode should also produce a Paper Hub note.

Suggested frontmatter:

```yaml
---
type: paper-hub
title: "{{paper_title}}"
authors: ["{{author_1}}"]
year: "{{year}}"
source_paper: "{{pdf_path}}"
reader_note: "[[{{reader_note}}]]"
study_guide: "[[{{study_guide_note}}]]"
tags: [study-material-builder, paper-hub]
---
```

Recommended sections:

1. `# {{paper_title}}`
2. `## One-Sentence Summary`
3. `## Problem Setting`
4. `## Main Assumptions`
5. `## Notation Table`
6. `## Main Results`
7. `## Related Concepts`
8. `## Claude Q&A ログ`

Keep `source_paper` explicit so Claudian-style commands can locate the original
PDF reliably.

## Proof Sheet contract

When paper mode creates proof notes, use one Proof Sheet per theorem, lemma, or
corollary that needs reconstruction.

Recommended sections:

1. `# {{theorem_name}}`
2. `## Statement`
3. `## Assumptions`
4. `## Proof Skeleton`
5. `## Step-by-Step Proof`
6. `## 証明の骨格（自分の言葉で）`
7. `## ギャップ・つまずき`
8. `## Memorization Prompts`
9. `## Claude との議論`
10. `## 学んだテクニック`
11. `## 検証`

Proof Sheet contract:

- Use `## Proof Skeleton` for the shortest high-level roadmap only.
- Put the actual proof body in `## Step-by-Step Proof`.
- Break the proof into one inference, transformation, or lemma use per step when
  practical.
- Render each step as a collapsible callout that is closed by default so the
  user can test recall before revealing the next move.
- Each step should include:
  - the goal of the step
  - the relevant equation or logical move in Obsidian math syntax when needed
  - the meaning of any newly introduced symbol
  - why the move is valid
  - a short "predict before opening" or equivalent recall prompt
- Use `## Memorization Prompts` for short prompts that help the user rehearse
  the key idea, missing lemma, or next move without reopening the full proof.

## Reader template

```yaml
---
type: study-reader
topic: "{{topic}}"
source_bundle: "{{source_bundle_name}}"
study_guide: "[[{{study_guide_note}}]]"
tags: [study-material-builder, reader]
date_created: "{{date}}"
---
```

Required sections in order:

1. `# {{topic}} - Reader`
2. `## How to Use This Note`
3. `## Quick Navigation` when the source has multiple pages or sections
4. One repeated section per source segment:
   - `## Page N - {{section_name}}`, `## Slide N - {{section_name}}`, or
     `## Item N - {{section_name}}`
   - backlink to the matching Study Guide section
   - source embed first when possible
   - `What to notice` guidance
   - only the key terms, symbols, assumptions, or navigation cues needed to
     stay oriented in the source
   - optional ambiguity or misread warning when the source invites it
   - notes workspace

Reader contract:

- Keep the source visually primary. Long explanations belong in the Study Guide.
- For paginated material such as PDFs, default to page-by-page embeds using
  `![[...#page=N]]`.
- For slide decks, default to slide-by-slide or page-by-page embeds.
- For mixed bundles without stable pages, preserve source order with `Item N`
  sections and a clear source inventory.
- Prefer informative section titles such as `Page 3 - Theorem 2.2 and Proof
  Start` over bare labels such as `Page 3`.
- Use exact or near-exact section names that the Study Guide can mirror.
- `[!note]+` should be the persistent notes workspace so follow-up workflows
  can attach user notes cleanly.
- Keep Reader commentary sparse, navigational, and source-anchored. If a block
  is doing real explanation work rather than orientation work, move it to the
  Study Guide.
- Do not turn the Reader into a prerequisite-teaching note. If a concept needs
  real explanation, route that work to the Study Guide.
- If the Reader reproduces an equation to keep the user oriented, render it
  with Obsidian math syntax using `$...$` or `$$...$$`.
- Quick Navigation should read like a meaningful reading map, not a raw page
  index.

Preferred Reader callout stack:

- `[!tip]` what to look for before reading the segment
- `[!info]` key terms, symbols, assumptions, or orientation cues
- `[!warning]` ambiguity or common misread when needed
- `[!note]+` notes workspace
- `[!quote]` only when a short source excerpt is genuinely useful

For paper mode, prefer claim / evidence / assumption cues over solve-checklist
language, and include derivation checkpoints when equations matter.

## Study Guide template

```yaml
---
type: study-guide
topic: "{{topic}}"
source_bundle: "{{source_bundle_name}}"
reader_note: "[[{{reader_note}}]]"
tags: [study-material-builder, study-guide]
status: "in-progress"
date_started: "{{date}}"
---
```

Required sections in order:

1. `# {{topic}} - Study Guide`
2. `## How to Use This Note`
3. `## Dashboard`
   - one `[!success]` framing callout that states what the user should get from
     this material
   - quick links to Reader, Hub, and high-value anchors such as core theorem,
     main application, key equations, or proof tracker when relevant
   - a recommended reading route
   - a progress checklist or section checklist
   - an optional Mermaid section map when the material is large enough to need
     one
4. `## Before You Start`
   - the minimum prerequisite ideas, notation, or background needed before the
     main sections
   - a short "how to re-enter this material if you forgot it" path
   - likely sticking points and where to review them first
5. `## Symbol Map`
   - the package-level symbols, names, meanings, types or dimensions, and
     first-use anchors that the user will need across multiple sections
6. Repeated sections matching the Reader order:
   - `## Page N - {{section_name}}`, `## Slide N - {{section_name}}`, or
     `## Item N - {{section_name}}`
   - link to the matching Reader section
   - `Section Focus`
   - `Assumed Knowledge`
   - `Main Explanation`
   - `Symbols and Equations in This Section`
   - conditional `Proof Roadmap`
   - conditional `Step-by-Step Proof or Solution`
   - `Why This Matters`
   - `Common Confusions`
   - `Check Questions`
   - `Next Review Cue`
7. Mode-specific footer sections

Study Guide contract:

- Treat the Study Guide as the primary explanation surface, not as a thin set
  of reading prompts.
- Assume the reader may have weak domain background, weak math background, or
  both. Explain the path through the material so they can keep moving.
- The user should be able to review most concepts from the Study Guide alone,
  then jump back to the Reader when they want to inspect the raw source.
- Before introducing a hard step, name the minimum prerequisite knowledge
  needed to follow it.
- Explain new symbols on first use and keep a package-level `## Symbol Map`
  near the top of the note.
- Convert bullet-heavy or compressed source material into readable prose while
  staying faithful to the source.
- Present important equations in Obsidian-compatible LaTeX math syntax and
  explain what each symbol means nearby or through the `## Symbol Map`.
- When a proof, derivation, or worked solution matters for understanding,
  present the logic step by step rather than as one dense paragraph.
- Use collapsible callouts for proof or solution steps so the user can hide the
  answer, try the next move, and then reveal it.
- When adding an explanatory aid that is not a direct source claim, label it
  clearly as an explanatory aid.
- Make the dashboard genuinely useful on first open: it should help the user
  decide where to start, where the core result lives, and what to revisit.
- Use callouts, tables, and Mermaid to make the reading path visible rather
  than decorative.
- Keep `Section Focus` short, keep one main idea per block when practical, and
  make `Next Review Cue` concrete enough that the user knows exactly where to
  resume.

Recommended Study Guide callout usage:

- `[!success]` one-line takeaway or dashboard framing
- `[!abstract]` background or prerequisite context
- `[!info]` formulas, definitions, or notation tables
- `[!example]` worked logic, source examples, or clearly labeled explanatory
  examples
- `[!tip]` intuition, shortcuts, or reading heuristics
- `[!warning]` pitfalls, hidden assumptions, or likely confusions

### Dashboard contract

Every Study Guide should include a dashboard section near the top with:

- at least one top-level cross-link to the Reader
- quick links to `## Before You Start` and `## Symbol Map`
- a short "how to read this package" summary
- a high-signal quick-link cluster to the most important anchors in the note
- a reading route, checklist, or section map
- optional Mermaid flow or dependency map when the material is long or layered

### Section explanation contract

Each major concept or section explanation should:

- assume the reader may not yet know the domain or math background needed to
  follow the section
- name the minimum prerequisite idea before leaning on it
- present the main formal statement or equation in Obsidian math syntax when it
  matters for understanding
- explain each new symbol locally or link back to `## Symbol Map`
- distinguish direct source claims from explanatory aids
- tell the user where to go next if they stop here

### Step-by-step proof contract

Use this when the section contains a proof, derivation, or worked solution that
the user should be able to reconstruct.

- Start with `### Proof Roadmap` or `### Solution Roadmap` giving a 3-7 step
  overview in plain language.
- Follow with `### Step-by-Step Proof or Solution`.
- Each step should use a collapsible callout that is closed by default.
- Each step should expose only one major move at a time.
- Each step should include enough symbol explanation that the user can decode
  the move without hunting through unrelated sections.
- Each step should include a short recall-oriented prompt such as
  "Pause and predict the next move" before the revealed reasoning.
- Use this contract for:
  - theorem, lemma, proposition, and corollary proofs
  - derivations where the algebraic or logical path matters
  - worked problems or example solutions where the order of moves matters
- Do not use this contract for sections that only need intuitive explanation or
  short commentary.

### Optional section rule

`Worked Example or Concrete Case` is optional.

- Do not include it by default for paper mode.
- Include it for paper mode only when the source paper already uses an example
  or when the reading pass shows that understanding would otherwise stall.
- For lecture and mixed-material mode, include it when the definition, slide, or
  derivation would otherwise remain too abstract.
- If you add one that is not directly from the source, label it clearly as an
  explanatory aid.
- When the worked example is functioning as a real solution path, prefer the
  step-by-step proof or solution contract over a single prose block.

## Mode-specific footer sections

### Paper mode footer sections

Paper-mode Study Guides should include:

1. `## Key Equations Explained`
2. `## Figure & Table Guide`
3. `## Proof Reconstruction Tracker`
4. `## Q&A Log`

These names should remain stable for Claudian command compatibility.

If the paper has no meaningful figures or tables, state that explicitly inside
`## Figure & Table Guide` and use theorem, derivation, or example anchors
instead of inventing visual structure.

### Lecture and mixed-material footer sections

Lecture and mixed-material Study Guides should include:

1. `## Q and A Log`
2. `## Pitfalls and Common Mistakes`
3. `## Check Questions`

When formulas or visuals are central to the material, lecture and mixed-material
Study Guides should also add:

- `## Key Equations Explained`
- `## Figure & Table Guide`

## Linking contract

- Create bidirectional links between matching Reader and Study Guide sections.
- Keep section names text-identical when practical.
- Add at least one top-level cross-link in each note header.

## Language and terminology

- Write explanations in the user's preferred language.
- Keep critical technical terms in English.
- When translation is helpful, use `localized term (English term)` on first use.

## Presentation contract

- Use standard Obsidian features only:
  - internal links
  - embeds
  - callouts
  - tables
  - Mermaid
  - task lists or checklists
  - collapsible callouts
- Do not rely on plugin-specific syntax such as Dataview, tabs, columns, or
  kanban blocks.
- Use callouts to create clear hierarchy and scanability rather than long walls
  of text.
- Use tables for notation maps, equation breakdowns, or comparison summaries
  when that is clearer than prose.
- Use Mermaid only when it clarifies flow, dependency, or reading order.
- Use collapsible callouts for proof steps, derivation steps, and solution steps
  that the user should try to recall before revealing.

## Math rendering

- Use inline math `$...$` for short expressions, variable names in context, or
  compact comparisons.
- Use block math `$$...$$` for definitions, theorem statements, update rules,
  key equations, and derivations that the user needs to reason about.
- If the source math is image-based or too compressed to read comfortably,
  transcribe it into LaTeX rather than leaving it as plain ASCII or screenshot
  only.
- For every important equation, explain each symbol nearby with a table, list,
  or explicit link back to `## Symbol Map`.
- Do not wrap equations in backticks or code formatting.
- Do not reduce a necessary equation to prose only when the rendered equation
  is part of the understanding task.

## File naming

- Default names:
  - `{{topic}} - Reader.md`
  - `{{topic}} - Study Guide.md`
- If a name collides, append ` - YYYY-MM-DD` before `.md`.

## Final verification

Run this only after the entire note package is drafted and cross-linked.

Before saving:

- confirm Reader and Study Guide both exist
- confirm section order matches across both notes
- confirm Reader embeds the source first for paginated material
- confirm the Study Guide dashboard exists and points to the Reader cleanly
- confirm the Study Guide includes `## Before You Start` and `## Symbol Map`
- confirm Reader page or slide titles are informative enough to support quick
  scanning from the outline pane
- confirm the dashboard includes both quick links and a practical reading route
- confirm key equations render in Obsidian math mode
- confirm new symbols do not appear unexplained
- confirm prerequisite gaps are surfaced before advanced sections
- confirm proof-heavy sections include a roadmap before detailed steps
- confirm proof or solution steps are broken into default-collapsed callouts
- confirm each proof step includes a recall prompt and a valid explanation of
  why the move works
- confirm links resolve to the intended note and heading names
- confirm unsupported or weakly sourced claims were rewritten or removed
- confirm plugin-only syntax was not introduced
- confirm paper-mode compatibility sections still exist when the source mode is
  `paper`
