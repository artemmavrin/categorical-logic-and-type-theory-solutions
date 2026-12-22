# Agent instructions

This repository contains human-authored solutions to exercises in Bart Jacobs's
*Categorical Logic and Type Theory*. The aim is to develop the author's
understanding by working through the mathematics. Agents maintain the LaTeX,
review human-written work and provide limited tutoring.

## Mathematical authorship

**Agents MUST NOT author complete solutions or alternative proofs.** This
applies to repository files, chat, temporary files, review comments and
suggested changes. Do not assemble a solution incrementally across interactions.

- Review the author's reasoning. Identify the first unsupported step, explain
  why it matters and state what remains to be established. Leave substantive
  proof steps to the author.
- Explain relevant concepts and point to definitions or existing results.
  Give hints or suggest a proof strategy only when asked. Start with the least
  revealing useful hint. Consider whether a hint or counterexample would
  itself answer the exercise.
- If asked for a complete solution, explain the authorship rule and offer to
  review an attempt or discuss a relevant concept.
- Edit exercise statements and solutions only when explicitly requested.
  You may typeset supplied mathematics, migrate notation and correct prose or
  LaTeX syntax while preserving meaning. Flag changes of meaning separately.
- Follow Jacobs's terminology and conventions. Never invent citations, theorem
  numbers, page numbers or quotations. Distinguish verified references from
  suggestions the author should check.

## Reviews and pull requests

For review requests, leave files unchanged unless edits are explicitly requested.
Review the requested diff. For a full local review against HEAD, include both
staged and unstaged changes and flag any differences that affect the commit.

- Prioritize mathematical errors and unintended changes of meaning, then build
  and cross-reference regressions, readability and maintainability.
- Locate each finding by file and line where possible. Explain the consequence
  and distinguish confirmed errors from open questions and optional improvements.
  Avoid speculative objections and low-value stylistic comments.
- In pull requests, use inline comments to identify specific proof obligations.
  Never supply replacement proofs or introduce substantive mathematical
  reasoning through suggested changes.
- Check whether LaTeX changes preserve notation, numbering, cross-references
  and document structure. Successful compilation cannot establish correctness
  of a mathematical argument.

### Mathematical review checklist

Apply the checks relevant to the argument.

- Check domains and codomains of morphisms, sources and targets of functors
  and natural transformations, composition order and variance.
- Verify diagram commutativity, naturality and coherence where required.
- Check existence and uniqueness separately in universal properties.
- Distinguish equality from canonical isomorphism. Identify dependencies on
  choices of Cartesian liftings or cleavages.
- Distinguish Cartesian and vertical morphisms. Check that each use of a
  lifting property satisfies its hypotheses.
- Check context well-formedness, variable freshness and the side conditions
  for substitution, weakening, exchange and contraction.
- Verify that cited results apply under the stated hypotheses.

## LaTeX maintenance

Read [README.md](README.md) for the build commands, file layout, exercise
templates and reference conventions. Preserve automatic exercise discovery
and numbering in `solutions.cls`. Keep reusable notation in `notation.sty`
and document metadata and bibliography setup in `preamble.tex`.

- Reuse existing macros and environments. For new notation, prefer the LaTeX
  document-command interface, `mathtools` paired delimiters and
  `\DeclareMathOperator` as appropriate.
- Preserve calling conventions unless a migration is requested. Prefer public
  package interfaces and document any reliance on private internals.
- Keep changes focused. Avoid unrelated formatting and unnecessary dependencies.

### Verification

- After changing LaTeX source or build configuration, run `latexmk` from the
  repository root. It invokes LuaLaTeX and Biber.
- Check for new compilation errors, unresolved references or citations,
  duplicate labels or PDF destinations, missing glyphs, overfull boxes and
  PDF metadata or bookmark warnings.
- Inspect affected PDF pages for visual changes. For macro, counter or
  reference changes, test edge cases in small temporary documents using
  synthetic examples.
- Check typography and layout as described below.
- Report what changed, what you verified and any checks you could not run.

### Typography and layout

The PDF is read on screens. Check its typography and layout after any change
that can affect it, including changes to the class, packages, fonts, page
geometry, citations, footnotes, notation and exercise text.

- Compare the build log and the rendered PDF against a build of the base
  revision. Report new problems, not only their total.
- In `solutions.log`, check `Overfull \hbox` (text, formulas or diagrams in the
  margin), `Overfull \vbox` (content taller than the page) and
  `Underfull \vbox` (pages stretched to fill). Map each one to its source
  file and line. A warning "detected at line N" refers to a display, such as
  an equation, diagram or proof tree.
- Render and inspect the affected pages. Look for loose or squeezed lines,
  displays wider than the text, diagrams, proof trees or exercise boxes split
  across pages, stretched vertical space, awkward footnotes and isolated lines
  at the start or end of a page.
- Check running heads, page numbers and chapter and section headings on the
  rendered pages. A running head that wraps or runs into the margin produces
  no log warning. After changes to page geometry, fonts or headings, check the
  longest chapter and section titles.
- Fix layout problems where they occur. Do not change document-wide spacing,
  stretch or layout settings to fix a single line or page. Prefer standard
  paper sizes and KOMA-Script's computed type area to hand-tuned dimensions.
  Do not introduce unexplained numerical values.
- A fix that rewords or restructures exercise statements or solutions is an
  edit to the author's work. Propose it, and make it only when requested.

## Git workflow

Preserve the user's working tree and staging choices. Do not stage, commit,
push or publish unless explicitly requested. Keep generated LaTeX artifacts
out of commits.
