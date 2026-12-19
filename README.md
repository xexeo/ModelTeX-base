![base-magic logo](logo.png)

# base-magic

Common core for the LaTeX diagram packages of the same family:

- [bpmnx](https://github.com/xexeo/bpmnx) — BPMN 2.0
- [uml-magic](https://github.com/xexeo/uml-magic) — UML 2.5.1

and the ones to come (E-R, DFD, IDEF family, EPC...).

It loads the family packages, keeps one place for the folder of diagram sources and gives
one command to include a figure that works the same for every family.

## Usage

```latex
\usepackage{base-magic}              % loads bpmnx and umlmagic, with colors
\usepackage[nouml]{base-magic}       % only bpmnx
\usepackage[nocolors]{base-magic}    % black and white

\setdiagramspath{Diagramas/}            % default
\diagram[0.8\linewidth]{bpmn-credito}   % inputs Diagramas/bpmn-credito.tex
\diagramfit[\linewidth]{...}            % shrink any material to a width (never enlarges)
```

Each file in the diagrams folder is the body of a `tikzpicture`, or an `umldiagram`
environment. Since a diagram is plain text, it is vector, diff-able, and takes the font of the document.

Requires `bpmnx` >= 1.0.1 (the 1.0.0 release fails with the TikZ `babel` library).

## Install

Copy `base-magic.sty` (and the `.sty`/`.code.tex`/`.lua` of `bpmnx` and `umlmagic`) into the project folder.

License: LPPL 1.3c or later. Author: Geraldo Xexéo (PESC/COPPE/UFRJ).

## Declaration of AI use

AI model: Claude Sonnet 5.5 (claude-sonnet-5-5), through Claude Code. Date: 2026-12-19.
Human author responsible: Geraldo Xexéo. Review by the human author: pending.
