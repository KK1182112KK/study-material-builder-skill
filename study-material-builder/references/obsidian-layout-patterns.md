# Obsidian Layout Patterns

Use this reference when the note contract in `obsidian-note-spec.md` is not
specific enough to make the output readable on first open.

Design goals:

- keep the Reader source-first
- keep the Study Guide explanation-first
- maximize scanability with standard Obsidian features only
- avoid decorative structure that does not improve comprehension

## Allowed features

Use only standard Obsidian features:

- internal links
- embeds
- callouts
- tables
- Mermaid
- task lists or checklists
- collapsible callouts

Avoid plugin-specific syntax such as:

- Dataview
- tabs
- columns
- kanban blocks

## Reader layout pattern

Default Reader behavior for paginated sources:

- use one section per page unless several adjacent pages are genuinely the same
  uninterrupted concept
- give each page a meaningful content label, not just a bare page number
- place the source embed before commentary
- keep commentary short and navigational
- push long explanations into the Study Guide

Recommended section block:

```md
## Page N - {{section_name}}

-> [[{{study_guide_note}}#Page N - {{section_name}}|Study Guide: Page N]]

![[{{source_pdf}}#page=N]]

> [!tip] What to notice
> 1-3 short bullets on what matters on this page.

> [!info] Key terms / symbols / assumptions
> - only the terms needed to stay oriented in the source
> - if a key equation appears here, render it with `$...$` or `$$...$$`

> [!warning] Easy place to misread
> include only when the page invites a real misunderstanding

> [!note]+ My Notes - Page N
> - 
```

When to use other segment names:

- `Slide N` for slide decks or slide-like lecture PDFs
- `Item N` for mixed bundles without stable page numbering

What worked well in practice:

- contentful page titles make the Quick Navigation pane usable as a reading map
- one short `What to notice` block and one `Key terms / orientation` block are
  usually enough
- `Easy place to misread` warnings add value when they prevent a specific bad
  interpretation
- every extra line in the Reader should help the user decide where to look in
  the source

## Study Guide dashboard pattern

Place a dashboard near the top when the material has multiple sections.

Recommended ingredients:

- one-line statement of what the user should get from the material
- quick links to Reader, `Before You Start`, `Symbol Map`, and major sections
- recommended reading route
- progress checklist or section checklist
- optional Mermaid flow when the material is long, layered, or proof-heavy

What worked well in practice:

- Quick Links are most useful when they point to actual high-value anchors, not
  only the top of the note
- a `Recommended Route` makes the Study Guide feel guided instead of dumped
- a `Section Map` is especially valuable for proof-heavy or long papers
- a `Review Checklist` makes second-pass studying faster

Example skeleton:

````md
## Dashboard

> [!success] この資料で掴むこと
> 1-2文で、最終的に何が分かるようになるかを書く。

### Quick Links
- [[...|Reader]]
- [[...#Before You Start]]
- [[...#Symbol Map]]
- [[...#Section A]]

### Recommended Route
1. Before You Start
2. Reader の最初の数ページ
3. Study Guide の core section
4. Key Equations / Proof Tracker

```mermaid
flowchart LR
  A[Before You Start] --> B[Symbol Map]
  B --> C[Core concept]
  C --> D[Main result]
  D --> E[Review]
```
````

## Study Guide section pattern

The Study Guide should feel like a guided explanation, not a thin wrapper
around the source.

Recommended section block:

```md
## Page N - {{section_name}}

-> [[{{reader_note}}#Page N - {{section_name}}|Reader: Page N]]

### Section Focus
1-2 sentences on what this segment is doing.

### Assumed Knowledge
> [!abstract] Before this section
> - the minimum background the user needs
> - define any prerequisite term that would otherwise block understanding

### Main Explanation
Readable prose that walks through the section in source order without assuming
strong prior domain or math knowledge.

### Symbols and Equations in This Section
> [!info] Key equation or formal statement
> $$
> ...
> $$
>
> | Symbol | Meaning | Type / dimension | Notes |
> | --- | --- | --- | --- |
> | $x$ | ... | ... | ... |

### Why This Matters
- why this definition, theorem, or step is here
- how it connects to the previous section

If the section contains a proof, derivation, or ordered solution, add:

### Proof Roadmap
- Step 1: what the proof or solution starts from
- Step 2: the key transformation or lemma
- Step 3: how the target claim is closed

### Step-by-Step Proof or Solution
> [!example]- Step 1: State the immediate goal
> **Pause and predict:** what should we prove or transform first?
>
> **Move:** write the first equation, implication, or reduction here.
>
> **Why this is valid:** cite the definition, assumption, or prior result.
>
> **Symbols in play:**
> - $x$: ...
> - $A$: ...

### Common Confusions
- the most likely mistake or overgeneralization

### Check Questions
- [ ] one or more review questions

### Next Review Cue
One sentence telling the user what to revisit next time.
```

Recommended callout stack inside sections:

- `[!abstract]` prerequisite context or missing background knowledge
- `[!info]` definitions, notation, equations, symbol maps, or equation
  breakdowns
- `[!example]` source examples or clearly labeled explanatory examples
- `[!tip]` intuition, heuristics, or reading shortcuts
- `[!warning]` pitfalls and hidden assumptions
- `[!success]` takeaway or mini-conclusion
- `[!example]-` or `[!note]-` closed-by-default proof or solution steps

What worked well in practice:

- `Section Focus` should be crisp enough to scan in a few seconds
- `Assumed Knowledge` should activate only the minimum needed prior idea
- `Main Explanation` should stay linear and easy to follow instead of splitting
  into an artificial fixed-depth scaffold
- important equations should appear in rendered math before the prose depends on
  them
- symbol tables should make it obvious what each variable means without making
  the user hunt through earlier sections
- proof or solution roadmaps should make the full strategy visible before the
  reader opens individual steps
- each collapsed step should contain one meaningful move, not several jumps
- `Next Review Cue` should tell the user exactly where to return

## Math and symbol presentation pattern

When equations or formal notation matter, show them in a way that a reader can
scan and decode quickly.

Recommended block:

```md
### Symbols and Equations in This Section

> [!info] Key equation
> $$
> y = Ax + b
> $$
>
> | Symbol | Meaning | Type / dimension | Notes |
> | --- | --- | --- | --- |
> | $A$ | system matrix | $\mathbb{R}^{m \times n}$ | maps input to output |
> | $x$ | input vector | $\mathbb{R}^{n}$ | current state |
> | $b$ | bias term | $\mathbb{R}^{m}$ | constant offset |
```

What worked well in practice:

- show the equation before long prose explanations depend on it
- define every new symbol on first use, even if a global `Symbol Map` also
  exists
- restate critical symbols locally when the section would otherwise be hard to
  follow
- use tables when multiple symbols, indices, or dimensions interact
- never leave key math as unrendered ASCII when Obsidian math rendering would
  make it clearer

## Step-by-step proof pattern

Use this when the user should be able to reconstruct a proof, derivation, or
worked solution from memory.

Recommended block:

```md
### Proof Roadmap
- Step 1: reduce the claim to the core identity
- Step 2: apply the key lemma
- Step 3: simplify to the target bound

### Step-by-Step Proof or Solution

> [!example]- Step 1: Reduce to the core identity
> **Pause and predict:** what identity or definition should be applied first?
>
> **Move**
> $$
> f(x) - f(y) = \nabla f(\xi)^\top (x-y)
> $$
>
> **Why this is valid:** mean value theorem.
>
> | Symbol | Meaning | Notes |
> | --- | --- | --- |
> | $x, y$ | comparison points | points in the domain |
> | $\xi$ | intermediate point | lies between $x$ and $y$ |

> [!example]- Step 2: Apply the key lemma
> **Pause and predict:** which assumption turns the identity into a bound?
>
> **Move**
> Use Assumption 2 to bound $\|\nabla f(\xi)\|$.
>
> **Why this is valid:** Assumption 2 gives the needed Lipschitz control.
```

What worked well in practice:

- keep each step closed by default using `-` in the callout marker
- keep one inference, transformation, or lemma application per step
- put the recall prompt before the revealed reasoning
- include enough symbol explanation inside the step that the reader does not
  need to jump away to decode it
- use a short roadmap before the toggles so the learner can see the full proof
  arc
- if a proof has long algebra, split it into several steps instead of one
  oversized toggle

## Visual density rules

- avoid uninterrupted paragraphs longer than about 6-8 lines when a subheading,
  table, or callout would make the note easier to scan
- keep one main idea per callout
- use tables for symbol maps, notation maps, prerequisite summaries,
  compare/contrast summaries, and equation breakdowns
- use Mermaid for flow, dependency, proof order, or reading route, not for
  decoration
- use collapsible callouts for optional detours and proof steps so the main
  learning path stays visible
- if the source has no meaningful figure or table, say so rather than inventing
  one

## Mode-specific guidance

### Paper mode

- Reader should stay close to the paper and preserve page order
- Study Guide should surface claim / evidence / assumption structure
- name prerequisites before technical jumps in derivations or proofs
- use derivation checkpoints when equations matter
- when the paper includes a proof worth studying, prefer a Proof Roadmap plus
  default-collapsed proof steps over one long proof paragraph
- in theorem-heavy papers, quick links should prefer the core theorem page, the
  main application page, key equations, and the proof tracker
- if the paper has no meaningful figures or tables, say so and use theorem or
  example anchors instead
- keep `## Key Equations Explained`, `## Figure & Table Guide`,
  `## Proof Reconstruction Tracker`, and `## Q&A Log` stable

### Lecture mode

- Reader should preserve slide or page order and embed the lecture material
- Study Guide should turn compressed lecture bullets into prose explanations
- restate prerequisite math or terminology when slides assume it without saying
  it out loud
- use tables for definitions, formula maps, symbol maps, and compare/contrast
  summaries
- turn solved examples, derivations, and proof sketches into step-by-step
  collapsible walkthroughs when the order of moves matters
- add exercise links or trackers when the source includes worked problems

### Mixed-material mode

- start the Reader with a source inventory when more than one source is present
- normalize the Study Guide into one coherent reading route
- add short orientation blocks when the source switches format or vocabulary
- use `Item N` headings when pages or slides are inconsistent across sources

## Red flags

- Reader commentary becomes longer than the source guidance it is supposed to
  support
- Study Guide repeats raw source text instead of explaining it
- advanced sections assume prerequisite knowledge without naming it
- key symbols appear without explanation
- equations are paraphrased but not shown in rendered math
- proof-heavy sections dump the full derivation in one block with no roadmap or
  toggles
- layout depends on a plugin that may not be installed
- extra examples are presented as if they came from the source
- section names drift between Reader and Study Guide and break links
