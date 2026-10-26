# ResumeTemplate

A one-page LaTeX resume template. Fill in `RESUME.tex` with your own details and run `make` to get `RESUME.pdf`.

## Features

- Letter-size, 11pt, single-column layout with tight margins to fit on one page.
- Header with name, phone, email, and LinkedIn, GitHub, and portfolio links (via `hyperref`).
- Placeholder sections for Education, Experience, Projects, and Skills.
- Small helper macros so entries stay consistent: `\resumeSubheading`, `\resumeProjectHeading`, `\resumeItem`.
- `\pdfgentounicode=1` with `glyphtounicode`, so text copied or extracted from the PDF maps to the correct characters.
- A `Makefile` for building, cleaning, and checking for required packages.

## Quick start

You need a LaTeX distribution with `pdflatex` (TeX Live, MacTeX, or MiKTeX).

```bash
git clone https://github.com/aprameyak/ResumeTemplate.git
cd ResumeTemplate
make            # runs pdflatex and writes RESUME.pdf
```

Without `make`, run `pdflatex RESUME.tex` directly.

## Make targets

| Target | What it does |
| --- | --- |
| `make` / `make all` | Compile `RESUME.tex` with `pdflatex` |
| `make full` | Run `pdflatex` twice |
| `make xelatex` | Compile with `xelatex` instead |
| `make view` | Compile, then open the PDF with `open` (macOS) |
| `make view-linux` | Compile, then open the PDF with `xdg-open` (Linux) |
| `make watch` | Recompile whenever `RESUME.tex` changes (needs `inotifywait` from inotify-tools, Linux only) |
| `make clean` | Delete `.aux`, `.log`, `.out`, and other build files |
| `make clean-all` | `clean`, plus delete `RESUME.pdf` |
| `make check` | Report whether `fontawesome5`, `geometry`, `hyperref`, and `tabularx` are installed |
| `make install-packages` | Install the needed packages with `tlmgr` (TeX Live) |
| `make count` | Estimate the word count (needs `detex`) |
| `make backup` | Copy `RESUME.tex` to `backups/` with a timestamp |
| `make help` | List targets |

Note: `make help` lists the install target as `install-pkgs`, but the real target name is `install-packages`.

`make` only rebuilds when `RESUME.tex` is newer than `RESUME.pdf`. Use `make full` or delete the PDF to force a rebuild.

## Editing the template

Replace the placeholders in `RESUME.tex`: "Full Name Here" and the contact links in the `HEADING` block, then the entries under each section. An experience or education entry looks like this:

```latex
\resumeSubheading
  {Company Name}{Start -- End}
  {Job Title}{City, State}
  \resumeItemListStart
    \resumeItem{What you did and the result.}
  \resumeItemListEnd
```

Projects use `\resumeProjectHeading{name and stack}{dates}` followed by the same item list. To add a section, add `\section{Name}` and wrap entries in `\resumeSubHeadingListStart` and `\resumeSubHeadingListEnd`.

## How it works

Everything is in `RESUME.tex`. The preamble loads the packages (`titlesec`, `enumitem`, `tabularx`, `fontawesome5`, `multicol`, `geometry`, and others), sets margins, styles section titles as small caps with a rule underneath, and defines the macros above. The document body is the header followed by the four sections. `Makefile` wraps the compile and cleanup commands.

## Contributing

Issues and pull requests are welcome, for example layout fixes or new optional sections. Please check that `make` still produces a one-page PDF.

## License

MIT, see [LICENSE.md](LICENSE.md).
