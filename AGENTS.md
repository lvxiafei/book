# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static content repository** containing programming study notes as PDF files (C, Go, Python). There is **no source code, build system, package manager, test suite, or linter** to run.

- **Contents**: Three PDF study notes and a `README.md`.
- **No dependencies**: No `package.json`, `requirements.txt`, `go.mod`, or any other dependency files exist.
- **No services to run**: There is no application, server, or database.
- **Viewing content**: PDFs can be served locally with `python3 -m http.server 8080 --directory /workspace` and viewed at `http://localhost:8080/`.
- **gh-pages branch**: A `gh-pages` branch exists with a simple static HTML page (GitHub Pages theme), but the main branch contains only PDFs.
