# Instructions for LLMs

Convert the supplied textbook images into accurate, clean LaTeX that matches this Persian mathematics textbook. The image is the source of truth; a successful compile alone does not mean the work is finished.

## Before editing

- **Never open or read Chapter 1.** Do not use it as a reference or include it in a test build.
- Read **Chapter 4** (`chapters/04 - chapter 4/main.tex`).
   This file is an aggregator, so inspect relevant section files when you need to understand a particular convention.
- Do not dump or study unrelated chapters or the whole repository.
- The global first-level enumerate label is Persian alphabetical.
  When the source requires numerical labels, override the label locally
  using `enumitem`. For example:
  `label=\arabic*-`.
  Never type automatically generated numbers manually.
- Use the existing `remark` environment for notes and explanations.
  It accepts an optional heading, such as `[سؤال]`, `[نکته]`, or
  `[توجه]`. Use the default heading when appropriate.
- Use the existing `example` environment for examples.
  Let its counter generate example numbers automatically.
  - When a diagram illustrates a particular explanation, formula, or
  question, keep them together as a visual unit.
- Prefer separate TikZ pictures for independent diagrams.
  Do not combine unrelated illustrations into one TikZ picture merely
  because they appear on the same source page.
- Use adjacent minipages when text and diagrams should appear side
  by side. Choose their widths according to the content and leave
  sufficient room for `\hfill`.
- In Persian RTL layouts, write minipages in their natural reading order. Typically, place the explanatory text first and its diagram second. Do not introduce an `LTR` environment unless the intended visual arrangement actually requires it. Do not introduce an `RTL` environment unless the intended visual arrangement is inside an `LTR` environment.
- Choose minipage vertical alignment deliberately:
  use `[c]` for vertically centered content and `[t]` for top alignment.
- Use `\centering` inside minipages containing diagrams.
- Preserve the association between each diagram and its corresponding
  text or formula. Do not omit labels, annotations, or mathematical
  details from the source.

## Transcription and LaTeX

- Transcribe the image faithfully: preserve wording, order, symbols, indices, signs, numbers, and diagram labels. Do not paraphrase, solve, complete, or silently correct the source.
- **Do not guess unclear handwriting.** Enlarge/crop it and compare with other occurrences on the page. If it is still uncertain, flag the exact part instead of guessing.
- Take special care with Persian and Latin digits. A handwritten **۶** can resemble **4** or **۴**; distinguish them from the strokes in the image, not from what the formula is expected to say. Apply the same care to signs, exponents, roots, fractions, and punctuation.
- Follow Chapter 2's conventions and reuse existing environments, macros, and packages. Use XeLaTeX and the project's Persian setup. Let LaTeX number examples and lists; never type automatic numbers manually.
- Return a chapter fragment only—not a new document preamble. Keep the result simple, readable, and consistent with the textbook.

## Diagrams and layout

- Use TikZ for editable diagrams. Reuse the palette in `preamble/colors.tex` (for example, `MPPrimary` and `MPSecondary`); do not introduce arbitrary colors or redefine global styles.
- Before finalizing TikZ coordinates or dimensions, **run Python calculations** for the relevant geometry, scale, aspect ratio, and placement. Use the calculated values in the diagram; do not invent measurements absent from the source.
- Match the source's reading order and approximate layout. Check alignment, proportions, label positions, line weights, spacing, and clipping at the final printed size.

## Required visual verification

Do not deliver LaTeX that has only been inspected in the editor. **Compile it, render the PDF, open the rendered pages, inspect them, and refine the source.** Execute these steps with the available terminal and image-viewing tools:

1. Create a temporary test wrapper using the same document class and preamble inputs as `main.tex`, but include **only the target chapter**. Do not include Chapter 1.
2. Compile with XeLaTeX (twice, or use `latexmk -xelatex`):
   ```bash
   xelatex -interaction=nonstopmode -halt-on-error -file-line-error -jobname=chapter-qa chapter-qa.tex
   xelatex -interaction=nonstopmode -halt-on-error -file-line-error -jobname=chapter-qa chapter-qa.tex
   ```
3. Read the log and resolve errors and relevant warnings. Render **every page** of the resulting PDF, for example:
   ```bash
   mkdir -p .qa-render
   pdftoppm -png -r 180 chapter-qa.pdf .qa-render/page
   ```
4. Open and visually inspect every rendered page. Compare it with the source image. Check Persian shaping and RTL/LTR order; every digit and mathematical symbol; text and diagram placement; label collisions; clipping; spacing; page breaks; and readability.
5. Fix problems and repeat the compile–render–inspect cycle. The final source edit must be followed by a fresh compile and visual inspection.

Use the tools actually available in the environment: a terminal to execute XeLaTeX and Python, a PDF renderer to create page images, and an image viewer or vision capability to inspect those images. **Do not claim to have compiled, rendered, or visually checked anything unless you actually did so.** If a required tool is unavailable, state exactly which verification step could not be completed; do not present it as verified.

## Deliver

Provide clean, ready-to-paste LaTeX with no unnecessary comments. Separately identify any unreadable source details and state whether compilation, full-page rendering, and final visual inspection were completed.
