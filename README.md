# Random Utils ✳

A growing collection of small, useful, browser-based utilities. The project is intentionally simple: static HTML, CSS and JavaScript, with no build step or backend required.

**Live site:** once GitHub Pages is enabled, it will be available at `https://<username>.github.io/random-utils/`.

## Tools

| Tool | What it does | Path |
|---|---|---|
| 😀 Emoji Atlas | Search emojis by character, name or meaning; view explanations, keywords and example messages. | [`tools/emoji-atlas/`](tools/emoji-atlas/) |

## Run locally

No dependencies are required. Clone the repository and open `index.html`, or run a local static server from the repository root:

```bash
git clone https://github.com/cnsc-being/random-utils.git
cd random-utils
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Add a new utility

Keep every tool self-contained in its own folder under `tools/`.

1. Create `tools/<tool-name>/index.html` (plus local CSS, JS or data files if needed).
2. Make sure the tool works when served from a subpath such as `/random-utils/tools/<tool-name>/`.
3. Add one metadata object to `tools.json`. The homepage automatically builds its tool cards from this registry.
4. Add a row to the Tools table above so the README stays discoverable.
5. Test locally, then commit and push.

### Suggested folder pattern

```text
tools/
  emoji-atlas/
    index.html
  unit-converter/
    index.html
  json-formatter/
    index.html
```

For a larger tool, keep its implementation and assets together:

```text
tools/<tool-name>/
  index.html
  styles.css
  app.js
  data/
  assets/
  README.md
```

## Repository structure

```text
random-utils/
├── index.html              # Public landing page / tool directory
├── README.md               # Project overview and contribution guide
├── tools.json              # Single registry used to populate the homepage
├── LICENSE                 # Project license
├── .nojekyll               # Tell GitHub Pages not to run Jekyll
├── .github/
│   └── workflows/
│       └── pages.yml       # Deploy to GitHub Pages on push
├── assets/                 # Shared site-level assets (logo, icons, etc.)
├── docs/                   # Project notes and future planning
└── tools/
    └── emoji-atlas/
        └── index.html      # Standalone Emoji Atlas tool
```

## Deployment with GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the source.
4. Push to `main` (or run the workflow manually). The workflow publishes the repository root.

Every tool is a static page, so it can be hosted under its own URL without a framework or server-side runtime.

## Design principles

- Small, focused utilities that do one thing well.
- No user accounts or tracking by default.
- Prefer static client-side implementations.
- Keep tools independent so one tool's dependencies do not affect another.
- Use accessible labels, responsive layouts and clear empty/error states.

## License

See [`LICENSE`](LICENSE). Individual tools may include their own attribution or data-source notices; keep those notices with the relevant tool.
