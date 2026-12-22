# categorical-logic-and-type-theory-solutions

[![deploy](https://github.com/artemmavrin/categorical-logic-and-type-theory-solutions/actions/workflows/deploy.yml/badge.svg)](https://artemmavrin.github.io/categorical-logic-and-type-theory-solutions/solutions.pdf)
![GitHub last commit](https://img.shields.io/github/last-commit/artemmavrin/categorical-logic-and-type-theory-solutions)

Solutions to the exercises in _Categorical Logic and Type Theory_ by Bart Jacobs. [See solutions here](https://artemmavrin.github.io/categorical-logic-and-type-theory-solutions/solutions.pdf).

## Use of AI assistants

The mathematical solutions are human-authored. The purpose of working through the exercises is to develop mathematical understanding.

AI assistants may help with LaTeX development, document maintenance, editing and critical review of human-written arguments. They must not generate exercise solutions or proofs. See [AGENTS.md](AGENTS.md) for the repository's agent instructions.

## Development

Run `latexmk` from the repository root. It uses LuaLaTeX and Biber to build `solutions.pdf` from `solutions.tex`.

### Commands

| Command               | Description                                           |
|-----------------------|-------------------------------------------------------|
| `latexmk`             | Build the document                                    |
| `latexmk -pvc`        | Build the document and continuously watch for changes |
| `latexmk -C`          | Clean the build artifacts                             |

### Project files

- `solutions.cls` defines the page layout, exercise discovery, numbering, environments and reference commands.
- `notation.sty` defines mathematical notation and diagram-related symbols.
- `preamble.tex` loads the notation package and sets the title, revision information and bibliography source.
- `refs.bib` contains the bibliography.

### Exercise files

For Exercise A.B.C, the relevant files are

```text
chapters/A/
├── main.tex                   # \chapter{…}
└── sections/B/
    ├── main.tex               # \section{…}
    └── exercises/C.tex        # Exercise A.B.C and its solution
```

In the `solutions.tex` entry point, `\GenerateSolutions` reads the chapter, section and exercise numbers from the path. **Pad single digits with a leading zero.** Gaps are fine, so you can add an exercise without adding the preceding ones. **A missing `main.tex` silently skips the entire chapter or section.** For a new chapter or section, create its heading file as shown above. No changes to `solutions.tex` are needed.

A minimal exercise file looks like this.

```latex
\begin{exercise}
…
\end{exercise}

\begin{solution}
…
\end{solution}
```

For a second proof, add an `altsolution` after the first solution. For Roman-numbered parts, use `\part` inside `parts` to generate labels automatically. Pass the lowercase Roman numeral to `partsolution` or `altpartsolution`.

```latex
\begin{exercise}
…
\begin{parts}
\part …
\part …
\end{parts}
\end{exercise}

\begin{partsolution}{i}
…
\end{partsolution}

\begin{partsolution}{ii}
…
\end{partsolution}
```

### Cross-references

The class generates labels for chapters, sections, exercises and Roman-numbered parts. Use unpadded numbers in references.

| Command                   | Result             |
|---------------------------|--------------------|
| `\chref{1}`               | Chapter 1          |
| `\cref{section:1.1}`      | Section 1.1        |
| `\exref{1}{1}{6}`         | Exercise 1.1.6     |
| `\partref{1}{1}{4}{ii}`   | (ii)               |
| `\expartref{1}{1}{4}{ii}` | Exercise 1.1.4(ii) |

For a lettered list inside an exercise or theorem-like environment, use `enumerate` and put a `\label` after each `\item` you want to reference. For example, [Exercise 1.1.6](chapters/01/sections/01/exercises/06.tex) uses `\ref{ex:1.1.6.a}` for the short form “(a)”. From another exercise, use `\cref{ex:1.1.6.a}` for “Exercise 1.1.6(a)”. This works for first-level items and uses the enclosing statement's name, as in “Lemma 1.1.6.1(b)”. Items in lists inside `solution`, `altsolution`, `partsolution`, `altpartsolution` or `proof` have no enclosing statement, so `\cref` prints only “Item (a)”.
