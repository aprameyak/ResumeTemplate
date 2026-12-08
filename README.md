# ResumeTemplate

A reusable starter template for building a one-page resume using LaTeX.

## Features

- Letter-size, 11pt, single-column layout with tight margins so the resume fits on one page
- Header with name, phone, email and LinkedIn, GitHub and portfolio links
- Placeholder sections for Education, Experience, Projects and Skills
- Helper macros that keep entries consistent: `\resumeSubheading`, `\resumeProjectHeading` and `\resumeItem`
- Unicode-friendly PDF text, so copied or extracted text maps to the correct characters
- A `Makefile` with targets for building, cleaning, watching and checking for required packages

## Tech Stack

- **Language:** LaTeX
- **Framework:** None, built on the `article` document class
- **Libraries:** `hyperref`, `fontawesome5`, `tabularx`, `titlesec`, `enumitem`, `multicol`, `geometry`
- **Tools:** `pdflatex` and GNU Make

## Getting Started

1. Click **Use this template** to create a new repository.
2. Install a LaTeX distribution that includes `pdflatex` (TeX Live, MacTeX or MiKTeX). Run `make check` to see whether the required packages are installed, and `make install-packages` to install them with `tlmgr`.
3. No environment variables are needed. Replace the placeholders in `RESUME.tex`, starting with the name and contact links in the `HEADING` block and then the entries under each section.
4. Run `make` to build `RESUME.pdf`. Use `make view` to open it on macOS, or `make watch` to rebuild on every change (Linux, needs `inotifywait`).

## License

MIT. See [LICENSE.md](LICENSE.md).
