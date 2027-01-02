# LaTeX templates

<p align="center">
  <img src=".github/assets/banner.webp" alt="LaTeX templates: a panda with a big stamp, next to three printed pages" width="880">
</p>

<p align="center">
  <a href="https://github.com/1995parham-teaching/latex-templates/actions/workflows/build.yaml"><img src="https://img.shields.io/github/actions/workflow/status/1995parham-teaching/latex-templates/build.yaml?branch=main&style=flat-square&label=ci" alt="ci"></a>
  <a href="teaching-base.sty"><img src="https://img.shields.io/badge/TeX_Live-2023%2B-3b82f6?style=flat-square" alt="XeLaTeX"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-f59e0b?style=flat-square" alt="license"></a>
  <a href="https://github.com/1995parham-teaching/latex-templates"><img src="https://img.shields.io/github/stars/1995parham-teaching/latex-templates?style=flat-square&color=a855f7" alt="stars"></a>
</p>

The shared look of my course documents in Persian: assignments, exams and take-home projects. The repositories of the courses all take it from here, so a fix is made once.

- 🎨 **One palette** and one accent colour, which each course can change.
- 🔤 **The fonts are included**: Vazirmatn for Persian, Neuton and Roboto for Latin.
- 💡 **Boxes** for a note, a hint and a bonus.
- 🏷️ **Marks** that print as a badge, and that an exam can collect into a grading table.
- 🙈 **Answers in the same file**, which print only when you ask for them.
- 🖨️ **Made for paper**: code has a line beside it and no dark background, and each page says what it belongs to.

<p align="center">
  <img src=".github/assets/example.webp" alt="A page with a heading, a mark, a listing and the four boxes" width="640">
</p>

## 🚀 Quick start

[`example/example.tex`](example/example.tex) is the page above. Build it with TeX Live, or in a container when you don't have it:

```bash
make example
docker run --rm -v "$PWD":/w -w /w texlive/texlive:latest make example
```

`build/` then has the page for the students, `example.pdf`, and the one with the answer, `example-answers.pdf`.

## 📦 Use it in a course

1. Put this repository into yours as a `git subtree`, under `latex/`:

   ```bash
   git subtree add --prefix latex \
     https://github.com/1995parham-teaching/latex-templates.git main --squash
   ```

2. Load it in your class, which then adds only its own cover page:

   ```latex
   \LoadClass[]{article}
   \RequirePackage[latin=Roboto]{teaching-base}
   ```

3. Let the build find both your repository and `latex/`. When `latexmk` runs from `src/`:

   ```make
   TEXINPUTS_ROOT := ..:../latex:
   ```

4. Later, take a newer version:

   ```bash
   git subtree pull --prefix latex \
     https://github.com/1995parham-teaching/latex-templates.git main --squash
   ```

```mermaid
flowchart LR
    T[latex-templates]:::base -->|git subtree| A[ie-assignments]:::ie
    T -->|git subtree| C[is-assignment]:::is
    T -->|git subtree| D[is-exam]:::is
    classDef base fill:#1d4ed8,stroke:#1e3a8a,color:#fff
    classDef ie fill:#0f766e,stroke:#134e4a,color:#fff
    classDef is fill:#7e22ce,stroke:#581c87,color:#fff
```

## 🔧 Options

| Option | Default | Meaning |
| --- | --- | --- |
| `latin` | `Neuton` | The Latin font, a family in `fonts/` |
| `persian` | `Vazirmatn` | The Persian font, a family in `fonts/` |
| `fontpath` | `../latex/fonts/` | Where the fonts are, seen from the folder of the build |
| `accent` | `2457C5` | The accent colour, as six hex digits |

## ✍️ What you can write

| In the document | What you get |
| --- | --- |
| `\قسمت{…}` | A heading in the accent colour, with a thin line under it |
| `\نمره{۱٫۵}` | The mark of a question |
| `\begin{نکته}` | A note |
| `\begin{راهنمایی}` | A hint |
| `\begin{امتیازی}` | A bonus task |
| `\begin{پاسخ}` | The answer, hidden unless `\showanswers` is defined before the class loads |
| `\runninghead{…}`, `\runningfoot{…}` | The two texts at the top of each page |

Use the colours `tbaccent`, `tbmuted` and `tbink`, and don't define others in a document.

<details>
<summary><b>Traps that cost me time</b></summary>

- **Put a listing inside `\begin{latin}`.** Without it the code is laid out from right to left.
- **Indent a listing with spaces.** XeLaTeX prints a tab as `^^I`.
- **Write a fraction with the Persian separator**, `۱٫۵`. With a dot, the two digits change places.
- **Don't load `array`**, or a package that loads it, such as `colortbl`. In TeX Live 2026 it breaks every table together with `bidi`.
- **Colour a cover page with `\textcolor{tbaccent}{…}`.** The form `{\color{tbaccent}…}` gives black inside a right-to-left box.
- **`\lr{}` changes to the Latin font**, so Persian digits in it disappear.
- **`xepersian` is the last package to load**, and the fonts are set after it.
- **TeX Live 2023 is the oldest that works**, because the option `localize` had another spelling before.

</details>

## 📄 License

[Apache-2.0](LICENSE) © Parham Alvani. The fonts keep their own licenses, which are beside them in [`fonts/`](fonts/): the OFL for Vazirmatn and Neuton, and Apache-2.0 for Roboto. The illustration in the banner was made with an image model.
