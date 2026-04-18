---
name: study-material-builder
description: >
  Build structured Obsidian study packages with source-embedded Reader notes
  and fully explained, highly scannable Study Guides from paper PDFs, lecture
  PDFs, PPT slides, screenshots, diagrams, or pasted notes. Use when the user
  wants to deeply study source materials end to end inside Obsidian,
  especially when they want the original material preserved page by page in
  the Reader and a complete explanation-first Study Guide.
---

# Goal

Create reusable Obsidian study packages where the Reader preserves the original
source flow with embeds and the Study Guide explains the material clearly
enough that even a user without strong domain-specific or mathematical
background can follow the learning path, understand the symbols and
prerequisites, and resume learning without reopening the raw source for every
question.

# Trigger Examples

- "Deep read this paper PDF and build an Obsidian Reader with the pages embedded plus a full Study Guide."
- "Turn these lecture slides into a page-by-page Reader and a highly readable Study Guide."
- "Build linked Obsidian notes from this paper so I can read the original PDF on one side and explanations on the other."
- "Make a study package from these mixed class materials with the source embedded and the guide easy to scan."

# Non-Goals

- "Solve this homework sheet and give me final answers."
- "Implement and validate the paper end to end."
- "Give me a quick three-bullet summary with no note package."
- "Rewrite the source as a standalone article detached from the source structure."

# Workflow

1. Inspect the source bundle and classify it with
   [references/source-modes.md](references/source-modes.md) as `paper`,
   `lecture`, or `mixed-material`.
2. Propose the target vault path, filenames, and output outline before writing
   notes.
3. Before drafting notes, extract the minimum prerequisite knowledge, the core
   symbols, the equations that must be rendered, and the likely confusion
   points a non-specialist reader would need in order to follow the material.
4. Build the Reader first using the contract in
   [references/obsidian-note-spec.md](references/obsidian-note-spec.md) and the
   layout patterns in
   [references/obsidian-layout-patterns.md](references/obsidian-layout-patterns.md).
   For paginated documents, default to page-by-page embeds and keep Reader
   guidance sparse, source-anchored, and navigational.
5. Build the Study Guide second, matching the Reader section-for-section while
   making the explanations complete enough to stand on their own for most
   review and revision. Use the Study Guide contract's `Dashboard`,
   `Before You Start`, and `Symbol Map` to create a visible path back into the
   material.
6. In the Study Guide, explain symbols on first use, include the minimum
   prerequisite background before technical jumps, and render math with
   Obsidian-compatible LaTeX: inline `$...$`, block `$$...$$`.
7. When a proof, derivation, or worked solution matters for understanding,
   break it into a step-by-step sequence. Use collapsible callouts for each
   step so the user can pause, predict the next move, and open the step only
   after attempting recall.
8. Add mode-specific outputs such as Paper Hub notes, proof scaffolds, concept
   cards, or exercise tracking only after the core Reader and Study Guide are
   drafted.
9. Run a readability and visual pass on both notes before finalizing:
   tighten section titles, keep Reader guidance sparse, make the `Dashboard`,
   `Before You Start`, and `Symbol Map` do real navigation work, prefer
   tables, callouts, and Mermaid when they clarify the path through the
   material, and remove commentary that does not improve reading, explanation,
   or review.
10. Preserve source order, source fidelity, and technical terminology while
   writing guidance in the user's preferred language. Label explanatory aids
   clearly when they are not direct source claims, and keep critical technical
   terms in English on first introduction.
11. Run one final render-minded check across the completed note set: section
    alignment, embeds, bidirectional links, stable footer names, source
    fidelity, collision-safe filenames, math rendering, symbol coverage,
    prerequisite coverage, and proof-step toggle behavior.

# Bundled Resources

## Scripts

- No bundled scripts.

## References

- [references/obsidian-note-spec.md](references/obsidian-note-spec.md): Reader
  and Study Guide structure, linking, callouts, Claudian-compatible paper
  sections, and validation rules.
- [references/obsidian-layout-patterns.md](references/obsidian-layout-patterns.md):
  scan-friendly Reader and Study Guide layout patterns using standard Obsidian
  features only.
- [references/source-modes.md](references/source-modes.md): mode selection,
  default vault paths, and mode-specific outputs.

## Assets

- No bundled assets.

# Validation

Triggering checks:

- Should trigger on paper, lecture, or mixed-material requests that ask for
  deep study notes, a source-preserving Reader, page-by-page embeds, or an
  explanation-first Study Guide.
- Should trigger on paraphrases such as "make this easy to study in Obsidian"
  or "let me read the source and explanations side by side."
- Should not trigger on homework solving, manuscript drafting, paper
  reproduction, or quick-summary-only requests.

Concrete triggering tests:

- Should trigger:
  - "Deep read this paper and make an Obsidian Reader with the PDF pages embedded."
  - "Turn this lecture PDF into a Reader plus a complete Study Guide."
  - "Build a study package from these mixed notes and screenshots so I can scan it quickly."
- Should not trigger:
  - "Solve this assignment and only give final answers."
  - "Implement the method from this paper and benchmark it."
  - "Give me a short summary of this article in three bullets."

Functional checks:

- The output includes a Reader note and a Study Guide note with working
  bidirectional links and text-identical section names when practical.
- The Reader preserves source flow and uses embeds as the primary anchor for
  paginated material.
- The Reader's page or slide titles are informative enough that Quick
  Navigation acts as a reading map rather than a bare page list.
- The Study Guide begins with a `Dashboard`, `Before You Start`, and
  `Symbol Map` that give a practical re-entry path for a non-specialist reader.
- The Study Guide mirrors the Reader order and explains the material clearly
  enough that a user with weak domain or math background can review most
  sections without reopening the raw source.
- Each major section states the minimum prerequisite knowledge, explains new
  symbols, and renders important equations in Obsidian math mode rather than
  only paraphrasing them in prose.
- Proofs, derivations, and worked solutions are broken into step-by-step blocks
  rather than hidden inside long paragraphs.
- Each proof or solution step uses a collapsible callout that supports
  self-testing before reveal.
- The Study Guide dashboard includes high-value quick links, a recommended
  route, and a visible progress or section map rather than a decorative
  header.
- The mode-specific outputs match the source type rather than forcing the same
  package onto every material set.
- In paper mode, the notes preserve Claudian-compatible structures such as Paper
  Hub, Study Guide, Q&A Log, and Proof Reconstruction Tracker.
- The updated package does not depend on a fixed explanation-depth scaffold.
- The final notes stay faithful to the provided materials, mark uncertain
  claims explicitly, and avoid unsupported plugin-only syntax.

Real-task validation:

- Validate the updated workflow on at least one paper PDF and one lecture PDF.
- For each validation task, confirm that:
  - the Reader uses page-by-page embeds where appropriate
  - the Reader's Quick Navigation is meaningful because headings reflect actual
    content, not only page numbers
  - the Study Guide has a dashboard, `Before You Start`, `Symbol Map`,
    section-by-section explanations, and clear scan hierarchy
  - the dashboard provides a practical re-entry path through quick links and a
    recommended route
  - important equations render cleanly in Obsidian math mode
  - new symbols are explained locally or in the `Symbol Map`
  - prerequisite gaps are surfaced before advanced sections instead of being
    silently assumed
  - proof-heavy sections include a proof roadmap plus step-by-step toggles
  - each proof or solution step includes a prompt that encourages the user to
    predict the next move before opening it
  - links between Reader and Study Guide resolve cleanly
- Compare the result against an older or more minimal package to confirm that
  source accessibility and scanability improved.

Success looks like the user being able to resume studying from the generated
vault notes alone, with the Reader acting as the source-preserving reading pane
and the Study Guide acting as the explanation-first revision pane even for a
reader without strong prior mathematical background.

# Notes

- Default vault roots and optional outputs vary by mode; see
  [references/source-modes.md](references/source-modes.md).
- Prefer standard Obsidian features only: links, embeds, callouts, tables,
  Mermaid, task lists, and collapsible callouts.
- Do not rely on plugin-specific syntax such as Dataview, tabs, columns, or
  kanban blocks.
- If the task is primarily assignment solving, use `homework` instead.
- If the task is primarily implementation or numerical verification, use
  `paper-reproducer` instead.
