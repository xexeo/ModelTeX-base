![modeltex-base logo](logo.png)

# modeltex-base

Common core of the ModelTeX family of LaTeX diagram packages ([modeltex-bpmn](https://github.com/xexeo/ModelTeX-bpmn), [modeltex-uml](https://github.com/xexeo/ModelTeX-uml), [modeltex-er](https://github.com/xexeo/ModelTeX-er), modeltex-dfd, modeltex-idef, modeltex-pertcpm, modeltex-aris, modeltex-organogram, modeltex-archimate).

The core supports declared diagram views alongside the existing immediate TikZ helpers. The general-purpose authoring package `modeltex-basic` is generated from the same literate source.

| Shared component | Responsibility |
| --- | --- |
| Figure helpers | `\setdiagramspath`, `\diagram`, and `\diagramfit` include and fit diagram material. |
| View collector | Registers local IDs, queues drawing callbacks, and validates references and group membership before drawing. |
| View geometry | Resolves named ports, fits nested groups, and runs a layout callback before rendering. |
| Renderer types | Map typed nodes and edges to TikZ callbacks. The core provides `box` and `arrow`. |
| Drawing primitives | `\modeltexMake`, `\modeltexNode`, and `\modeltexLink` provide node styling, anchors, four routing modes, and shared labels. |

The notation packages own their domain rules and visual conventions. See the [user and implementation manual](docs/manual.pdf), the [compiled gallery](docs/gallery), and the [official OMG Diagram Definition references](refs/OMG-DD-1.1.md).

## Usage

```latex
\usepackage{modeltex-basic}

\begin{basicdiagram}
  \BasicNode{request}{Request}
  \BasicNode[at={(4,0)}]{review}{Review}
  \BasicEdge{submit}{request.e}{review.w}{submit}
\end{basicdiagram}
```

Load `modeltex-base` directly to use the typed view commands or the immediate TikZ helpers. The [minimal and complex LaTeX examples](docs/gallery) both use the core package by itself.

## Build and verify

`modeltex-base.dtx` is the source of both runtime packages, the typeset manual, the examples, and the standalone test suite. `modeltex-base.ins` extracts the runtime and test files through separate DocStrip guards.

```shell
pdflatex -halt-on-error modeltex-base.ins
pdflatex -halt-on-error modeltex-base-tests.tex
lualatex -halt-on-error modeltex-base-tests.tex
pdflatex -halt-on-error modeltex-base.dtx
pdflatex -halt-on-error modeltex-base.dtx
```

The manual also compiles with LuaLaTeX. Its verification chapter explains the expected negative cases and their diagnostics.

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

Original implementation: Claude Sonnet 5.5 (claude-sonnet-5-5), through Claude Code. Date: 2026-12-19.
Declared-view architecture, implementation, tests and documentation: Codex (GPT-6), 2026-12-20.

Human author responsible: Geraldo Xexéo. Review by the human author: pending.

License: LPPL 1.3c or later. Author: Geraldo Xexéo (PESC/COPPE/UFRJ).
