![base-magic logo](logo.png)

# base-magic

Common core of the *-magic* family of LaTeX diagram packages ([bpmnx](https://github.com/xexeo/bpmnx), [uml-magic](https://github.com/xexeo/uml-magic), [er-magic](https://github.com/xexeo/er-magic), dfd-magic, idef-magic, pertcpm-magic, aris-magic, organograma-magic, archmate-magic).

`base-magic` **does not load any diagram package**. It holds only what many of them do the same way, factored out once:

- **Figures**: the folder of figure sources (`\diagramspath`, `\setdiagramspath`), `\diagram[width]{name}` and `\diagramfit[width]{material}`, which shrink a figure to the text width and never enlarge it.
- **Nodes and links**: `\bmagicNode` (a box with its name in the middle) and `\bmagicLink` (an arrow with optional text), with the routes `straight` (default of most packages), `curved` (the DFD default) and orthogonal (`hv`, `vh`). A package chooses its default with `\bmagicDefaultRoute`.
- **Text of an arrow**: the keys `label pos` (n, s, e, w, ne, nw, se, sw), `label at` (0 to 1 along the arrow), `label align` (center, left, right, up, down) and `label rotate`, installed in any key family with `\bmagicLabelInstall`. The text never has a background.

Each package of the family has an easy language and a TikZ language; the TikZ-level parts that are common live here.

## Usage

```latex
\usepackage{base-magic}
\usepackage[colors]{bpmnx}     % any family package is loaded by you, separately

\diagram[0.8\linewidth]{bpmn-credito}   % inputs Diagramas/bpmn-credito.tex
```

## Source

Everything comes from `base-magic.dtx` (literate program); `base-magic.ins` is written by hand. `latex base-magic.ins` generates `base-magic.sty`; `lualatex base-magic.dtx` typesets the manual. Works with pdfLaTeX and LuaLaTeX.

## Declaration of AI use

AI model: Claude Sonnet 5.5 (claude-sonnet-5-5), through Claude Code. Date: 2026-12-19.
Human author responsible: Geraldo Xexéo. Review by the human author: pending.

License: LPPL 1.3c or later. Author: Geraldo Xexéo (PESC/COPPE/UFRJ).
