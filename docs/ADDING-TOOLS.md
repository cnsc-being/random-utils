# Adding tools

Use one folder per utility in `tools/`. Each tool should be independently launchable from its own `index.html` and should not rely on the landing page's JavaScript or CSS.

## Checklist

- [ ] Create `tools/<slug>/index.html`.
- [ ] Keep dependencies local to that tool where practical.
- [ ] Use relative paths so the page works beneath `/random-utils/`.
- [ ] Add one metadata entry to the `tools` array in `tools.json` (the homepage card is generated automatically).
- [ ] Update the tools table in `README.md`.
- [ ] Add attribution/data-source notes if the tool uses external data.
- [ ] Test desktop and mobile layouts.
- [ ] Verify the deployed URL after pushing.

## Naming convention

Use short lowercase kebab-case folder names, for example `emoji-atlas`, `json-formatter`, and `unit-converter`.
