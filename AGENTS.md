# Edukors Slides Editor: instructions for AI agents

Desktop editor for HTML presentations: Electron, React and TypeScript on
[Edukors Common](https://github.com/mgarlabx/edukors_common_ux), which provides the window, files, settings and assistant.

## Commands

Node.js 22.12 or later, npm and git.

```sh
npm ci
npm run build -- --no-bump
npm start                      # opens what was built in dist/; data in .local-data/
npm run typecheck
npm test                       # unit and integration tests
npm run test:common            # the editor in Common's shell, headless Chrome
npm run test:inheritance       # slide masters and layouts, headless Chrome
npm run test:e2e               # the real app, with hidden windows
```

`scripts/build.mjs` without `--no-bump` writes today's date as the version in `package.json`.

## Where things are

| Path | What |
| --- | --- |
| `src/main/` | Electron process: files, exports, fonts |
| `src/common/` | The editor's page inside Common's shell; the assistant's tools |
| `src/shared/` | Document model, slide rendering, canvas, exported player, questions, PPTX |
| `src/ui/` | Interface parts and texts (`i18n.ts`: `pt`, `en`, `es`, `zh`, `hi`) |
| `server/poll/` | Server for interactive questions (PHP and MySQL, self-hosted) |

## Rules

- **Save writes only `.eslx`.** `.esf` and `.pptx` files open as imports, and the originals are never written.
- **An exported HTML is one self-contained file** that opens offline. It keeps running for years after the export: changes
  to `server/poll/` must keep answering presentations already exported.
- Slides run in isolated `esf-frame:` frames, away from the editor's APIs. Do not loosen the CSP.
- Every interface text goes in the five languages of `src/ui/i18n.ts`. A key missing in `zh` or `hi` appears in English.
- Default templates stay neutral: no logos, brand names, slogans or URLs.
- Follow the surrounding style: compact, few comments. Do not reformat existing code.
- Tests use the AI library's fake provider, never a real account.
- `poll.config.php` holds the server's passwords and is not versioned; only `poll.config.example.php` is.
- What belongs to every app is changed in Edukors Common, never in `node_modules`.
- **Pushing a `v*` tag publishes a release at once and sends it to the Microsoft Store.** Tags and hand-run workflows only
  at the maintainer's explicit request.

## Read before changing

| Subject | Document |
| --- | --- |
| What the app does | `README.md` |
| Contributing | `CONTRIBUTING.md` |
| Interactive questions server | `server/poll/README.md` |
| Connections the app makes | `PRIVACY.md` (update it if they change) |
| History of changes | `CHANGELOG.md` |
