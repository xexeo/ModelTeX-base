![modeltex-base logo](logo.png)

# modeltex-base

Common core of the ModelTeX family of LaTeX diagram packages ([modeltex-bpmn](https://github.com/xexeo/ModelTeX-bpmn), [modeltex-uml](https://github.com/xexeo/ModelTeX-uml), [modeltex-er](https://github.com/xexeo/ModelTeX-er), modeltex-dfd, modeltex-idef, modeltex-pertcpm, modeltex-aris, modeltex-organogram, modeltex-archimate).

`modeltex-base` **does not load any diagram package**. It holds only what many of them do the same way, factored out once:

- **Figures**: the folder of figure sources (`\diagramspath`, `\setdiagramspath`), `\diagram[width]{name}` and `\diagramfit[width]{material}`, which shrink a figure to the text width and never enlarge it.
- **Nodes and links**: `\modeltexNode` (a box with its name in the middle) and `\modeltexLink` (an arrow with optional text), with the routes `straight` (default of most packages), `curved` (the DFD default) and orthogonal (`hv`, `vh`). A package chooses its default with `\modeltexDefaultRoute`.
- **Text of an arrow**: the keys `label pos` (n, s, e, w, ne, nw, se, sw), `label at` (0 to 1 along the arrow), `label align` (center, left, right, up, down) and `label rotate`, installed in any key family with `\modeltexLabelInstall`. The text never has a background.

Each package of the family has an easy language and a TikZ language; the TikZ-level parts that are common live here.

## Usage

```latex
\usepackage{modeltex-base}
\usepackage[colors]{modeltex-bpmn}     % any family package is loaded by you, separately

\diagram[0.8\linewidth]{bpmn-credito}   % inputs Diagramas/bpmn-credito.tex
```

## Source

Everything comes from `modeltex-base.dtx` (literate program); `modeltex-base.ins` is written by hand. `latex modeltex-base.ins` generates `modeltex-base.sty`; `lualatex modeltex-base.dtx` typesets the manual. Works with pdfLaTeX and LuaLaTeX.

## Roadmap to 1.0

Version plan for this package (each step is a tagged release; the version number grows by 0.0.1 for fixes between steps):

- **0.4**: shared icon-drawing helpers (key, foreign key, attribute, not-null) used by every package
- **0.5**: shared colour themes and the common `colors` option
- **0.6**: babel-safe text helpers and a documented anchor API (`id.west`)
- **0.7**: test matrix: pdfLaTeX and LuaLaTeX, TeX Live and MiKTeX
- **0.8**: complete manual with an example per command
- **0.9**: API freeze, CTAN candidate
- **1.0**: stable release

## Declaration of AI use

AI model: Claude Sonnet 5.5 (claude-sonnet-5-5), through Claude Code. Date: 2026-12-19.
Human author responsible: Geraldo Xexéo. Review by the human author: pending.

License: LPPL 1.3c or later. Author: Geraldo Xexéo (PESC/COPPE/UFRJ).
