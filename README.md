# KeynoteVibecoding

A vibe-coded presentation, authored in plain Markdown and rendered with [Marp](https://marp.app/).

The slides live in [slides/presentation.md](slides/presentation.md) — a single, human-readable Markdown file. Edit it like you would any other Markdown document.

## Setup

```bash
npm install
```

## Develop (live preview)

```bash
npm run dev
```

Open the URL Marp prints (default `http://localhost:8080`). Saves to `slides/presentation.md` reload automatically.

## Build

```bash
npm run build       # → dist/presentation.html
npm run build:pdf   # → dist/presentation.pdf
npm run build:pptx  # → dist/presentation.pptx
```

## Authoring

- Slides are separated by `---` (a Markdown horizontal rule).
- The first fenced YAML block configures Marp (theme, paginate, custom CSS).
- Per-slide directives use `<!-- _class: lead -->` style HTML comments.
- See the [Marp Markdown reference](https://marpit.marp.app/markdown) for the full syntax.
