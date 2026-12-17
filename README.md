# Bengali Rhyme Retrieval Research Paper

Modular Springer LNCS manuscript scaffold based on the `samplepaper.tex`.

## Project structure

```text
bengali-rhyme-paper/
├── main.tex
├── references.bib
├── sections/
│   ├── abstract.tex
│   ├── introduction.tex
│   ├── linguistic_background.tex
│   ├── related_work.tex
│   ├── proposed_method.tex
│   ├── evaluation_plan.tex
│   └── conclusion.tex
├── figures/
└── README.md
```

## How it works

- `main.tex` owns the document class, packages, title/authors, section order, and bibliography commands.
- Each file in `sections/` contains only the text belonging to that part of the manuscript. Do not put another `\\documentclass`, `\\begin{document}`, or `\\end{document}` in those files.
- `references.bib` stores references. Cite an entry with `\\cite{citationKey}`.
- Put diagrams and other image assets in `figures/`, then include them from a section using `\\includegraphics`.
- Compile **`main.tex`** from the project root. Do not compile a section file by itself.

## VS Code setup

1. Clone this repo.
2. Open the Folder in VS code or any other Editor of your Choice.
3. Make sure you have the following installed on your pc:-
```
laTEX - latexmk
Noto Serif Bengali (Font)
```
4. You can compile the PDF by opening a terminal on the root directory and running the following command.
```bash
latexmk -lualatex main.tex
```
The changes you made will be compileed into `main.pdf` in the root.


## Troubleshooting
- Make sure you are using XeLaTEX as your default recipe.
- Make Sure [MikTex](https://miktex.org/download) and [Noto Serif Bengali](https://github.com/google/fonts/tree/main/ofl/notoserifbengali?utm_source=chatgpt.com) are installed as fonts on your system.
- If the Bengali Fonts are not visible upon compilation, check the output logs, you might be compiling with the wrong recipe or may not have the font installed.
- Whenever writing something in Bangla use `{\banglafont <Your Text Here>}` notation.
