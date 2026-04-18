# Source Modes

Use this reference to select the correct study-package mode before drafting
notes.

## Mode selection

Choose `paper` when:

- the source is a research paper PDF, DOI page, or article
- the user says "deep read", "read this paper", or wants proof-oriented notes

Choose `lecture` when:

- the source is lecture slides, lecture notes, or a course PDF
- the user wants a lecture study bundle, exercise tracker, or concept review

Choose `mixed-material` when:

- the source package mixes slides, screenshots, diagrams, pasted notes, or
  multiple handouts
- the user mainly wants linked Reader and Study Guide notes from combined class
  materials

## Common rules

- Propose the target vault path, filenames, and short outline before writing.
- Preserve source order in the Reader note.
- Make the Reader source-first and source-preserving.
- For paginated material, default to page-by-page embeds in the Reader.
- Make the Study Guide explanation-first and readable enough to carry most
  review on its own.
- When proofs, derivations, or worked solutions matter for understanding, use
  step-by-step collapsible walkthroughs in the Study Guide or Proof Sheets.
- Use only standard Obsidian features. See
  [obsidian-layout-patterns.md](obsidian-layout-patterns.md) for layout
  patterns.
- Keep major technical terms in English.
- Mark uncertainty explicitly instead of inventing missing details.
- Run the hallucination check only after the full note package has been drafted.

## Paper mode

Default vault root:

- `/mnt/c/Obsidian/My brain sync/`

Primary goal:

- Deeply read the paper until the claims, assumptions, derivations, and figures
  make sense, while keeping the original paper directly readable in the Reader
  and the main explanations consolidated in the Study Guide.

Required outputs:

- Paper hub note
- Paper Reader note
- Study Guide note

Conditional outputs:

- Proof Sheet notes when the paper contains proofs or derivation steps worth
  reconstructing
- Concept cards only for recurring reusable ideas
- Extra examples or concrete cases only when:
  - the paper itself includes them, or
  - the close-reading pass shows they are needed for understanding, in which
    case they must be labeled as explanatory additions rather than paper claims

Claudian-compatible paths:

- `papers/{year}/{Author}{Year}_{keyword}.md` for the Paper Hub
- `papers/{year}/{Author}{Year}_reader.md` for the Paper Reader
- `papers/{year}/{Author}{Year}_study-guide.md` for the Study Guide
- `proofs/{Author}{Year}_thm{N}.md` for Proof Sheets when they exist

Recommended contents:

- title, authors, year, venue, DOI, and local PDF path
- main contribution in plain language
- equation list with variable definitions
- figure and table notes
- open questions and unclear derivations
- page-by-page PDF embeds in the Reader
- explanation sections in the Study Guide that mirror the Reader order
- proof roadmaps and step-by-step proof toggles when a theorem or derivation is
  central to the paper

Required compatibility details:

- Paper Hub should keep a `source_paper` field or equivalent explicit source
  reference.
- Study Guide should include `## Q&A Log`.
- Study Guide should include `## Proof Reconstruction Tracker`.
- Study Guide should include `## Key Equations Explained`.
- Study Guide should include `## Figure & Table Guide`.
- Reader should preserve source anchors, default to page-by-page PDF embeds,
  and include a notes workspace per page or section.
- Study Guide should mirror Reader headings and explain the paper well enough
  that the user can review most sections without reopening the raw PDF.

## Lecture mode

Default vault root:

- `/mnt/c/Obsidian/My brain sync/`

Core outputs:

- Lecture hub note
- Reader note
- Study Guide note
- Exercise sheet or exercise tracker
- Concept cards for reusable lecture ideas

Recommended contents:

- topic summary and lecture scope
- page-by-page or slide-by-slide source embeds in the Reader
- main equations with variable definitions
- figure or slide observations
- exercise prompts, status, and unresolved questions
- prose explanations that unpack compressed slide bullets
- prerequisite reminders, common mistakes, and section takeaways
- step-by-step solution toggles for worked examples, derivations, or proof
  sketches when the order of moves matters

## Mixed-material mode

Default vault root:

- `/mnt/c/Obsidian/My brain sync/`

Core outputs:

- Reader note
- Study Guide note

Optional outputs:

- lightweight hub note when multiple files need one entry point
- concept cards when the user asks for long-term review support

Recommended contents:

- source inventory
- section-by-section reading flow
- embeds or source blocks for each page, slide, image, or item when possible
- beginner-friendly explanations
- review checklist and follow-up questions
- a normalized explanation flow that bridges the different source types
- step-by-step collapsible walkthroughs only for items that behave like proofs,
  derivations, or ordered solutions
