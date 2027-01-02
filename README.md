# Internet Engineering assignments

<p align="center">
  <img src=".github/assets/banner.webp" alt="Internet Engineering assignments: a panda on a stack of papers plugs a browser window into a server" width="880">
</p>

<p align="center">
  <a href="https://github.com/1995parham-teaching/ie-assignments/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/1995parham-teaching/ie-assignments/build.yml?branch=main&style=flat-square&label=ci" alt="ci"></a>
  <a href="https://github.com/1995parham-teaching/ie-assignments/releases/tag/latest"><img src="https://img.shields.io/badge/PDFs-latest-22c55e?style=flat-square" alt="PDFs"></a>
  <a href="Makefile"><img src="https://img.shields.io/badge/TeX_Live-2023%2B-3b82f6?style=flat-square" alt="TeX Live 2023+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-f59e0b?style=flat-square" alt="license"></a>
  <a href="https://github.com/1995parham-teaching/ie-assignments"><img src="https://img.shields.io/github/stars/1995parham-teaching/ie-assignments?style=flat-square&color=a855f7" alt="stars"></a>
</p>

The homework of the Internet Engineering course, as taught by me or Dr. Bakhshi. Students learn how the web works by building parts of it. The sheets are in Persian.

- 📄 **Only want to read?** Every sheet is a PDF in the [latest release](https://github.com/1995parham-teaching/ie-assignments/releases/tag/latest).
- 🧩 **One project over two homeworks**: first the dashboard of an HTTP monitor, then the server behind it.
- 🤝 **One contract for both**: an [OpenAPI file](src/frontend-http-monitor/http-monitor.yaml) says what the two sides promise each other.

## 📚 The assignments

| Assignment | What you do |
| --- | --- |
| 🌿 [`git`](src/git) | Theory and real situations: history, staging, conflicts and undoing changes |
| 🌐 [`http`](src/http) | Theory: versions, state, and the limits of clients and servers |
| 🔐 [`http-hands-on`](src/http-hands-on) | Build a reverse proxy that checks a JWT |
| 📊 [`frontend-http-monitor`](src/frontend-http-monitor) | Build the dashboard in plain HTML, CSS and JavaScript, against a mock server |
| 🚨 [`backend-http-monitor`](src/backend-http-monitor) | Build its server, with JWT, scheduled checks and alerts |
| 💊 [`backend-morpheus`](src/backend-morpheus) | Build a Go server with a database and a second API. Not used this term |

```mermaid
flowchart LR
    C[http-monitor.yaml<br>the contract]:::api
    F[Homework 3<br>dashboard]:::front -->|follows| C
    B[Homework 4<br>server]:::back -->|implements| C
    F -.->|first| M[Mock server]:::mock
    F ==>|in the end| B
    classDef api fill:#7c3aed,stroke:#4c1d95,color:#fff
    classDef front fill:#c2410c,stroke:#7c2d12,color:#fff
    classDef back fill:#0369a1,stroke:#0c4a6e,color:#fff
    classDef mock fill:#475569,stroke:#1e293b,color:#fff
```

[PLAN.md](PLAN.md) has the state and the deadline of each one this term.

## 👥 Teaching assistants

**Fall 2026 (پاییز ۱۴۰۵)**

- Amirhossein Motaghian ([@amirhossein2831](https://github.com/amirhossein2831))
- Mohammad Hossein Shahbazi ([@mohammad8186](https://github.com/mohammad8186))
- Sina Karimi ([@lazyboy81](https://github.com/lazyboy81))

## 🛠️ Build it yourself

With Docker, which is also what CI runs:

```bash
docker run --rm -v "$PWD":/work -w /work texlive/texlive:latest make
```

Or with your own TeX Live, 2023 or newer:

```bash
make                  # every assignment, into build/
make build/http.pdf   # only one
make list             # what there is
make clean
```

<details>
<summary><b>Install TeX Live</b></summary>

| Platform | Command |
| --- | --- |
| macOS | `brew install --cask mactex-no-gui` |
| Debian and Ubuntu | `apt install texlive-full latexmk python3-pygments` |
| Arch | `pacman -S texlive texlive-langarabic texlive-latexextra python-pygments` |
| Any | [`install-tl`](https://tug.org/texlive/acquire-netinstall.html) with `scheme-full` |

A small installation also needs `tlmgr install xepersian minted fvextra`. [Pygments](https://pygments.org) colours the code.

</details>

## ✍️ Write an assignment

Make `src/<name>/main.tex`, and `make` finds it by itself:

```latex
\documentclass{../assignment}

\عنوان{یک عنوان خوب}
\ترم{پاییز ۱۴۰۵}
\مهلت{۳۰ آبان ۱۴۰۵}

\begin{document}

\عنوان‌ساز

\فهرست‌مطالب

\قوانین

\پایان‌ساز

\end{document}
```

`\قوانین` prints the rules of the course. [CONTRIBUTING.md](CONTRIBUTING.md) has all the commands, and how a pull request goes.

## 🎨 The shared look

The colours, the fonts and the boxes come from [latex-templates](https://github.com/1995parham-teaching/latex-templates), as a `git subtree` under `latex/`. `assignment.cls` adds only what belongs to this course. To take a newer version:

```bash
git subtree pull --prefix latex \
  https://github.com/1995parham-teaching/latex-templates.git main --squash
```

## 📄 License

[GPL-3.0](LICENSE). The illustration in the banner was made with an image model.
