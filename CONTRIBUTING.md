# Contributing to ARA 2835 — Historian of Castles

Thank you for improving this local-first, trilingual (EN/PT/ES) historian of castles. Contributions in any of the three languages are welcome; machine-assisted drafts are fine if a human checks names, dates and terms such as keep, curtain wall and machicolation.

## Ground rules
- **Local-first:** the agent must keep working from `index.html` with no account, no tracking and no network calls for core features. Notes stay in the browser.
- **i18n parity:** every user-visible string added in one language must land in EN, PT and ES in the same change. Keep `README.md`, `README.pt-BR.md` and `README.es.md` in step, and mirror guide changes across `docs/guide.md` sections.
- **Evidence over legend:** castle claims need a source type (chronicle, charter, account roll, archaeology). Mark tradition and disputed dates as such.
- **Small, focused commits** with messages in the imperative ("Add siege timeline to guide").

## Before you push
1. Run the test suite: `node tests/run.mjs` (Node 20, matching CI). It must pass with no new warnings.
2. Open `index.html` locally and switch through EN/PT/ES, checking for missing labels or overflowing text.
3. If you touched workflows, confirm CI (`.github/workflows/ci.yml`) and Pages (`.github/workflows/pages.yml`) still parse and that Pages deploys from GitHub Actions.
4. Update `CHANGELOG.md` under Unreleased.

## Reporting problems
Include the castle name, language, browser, what you expected, what happened, and — for historical errors — the source that contradicts the agent. Screenshots help for layout issues; never include personal data from your local notes.

## Português
Rode `node tests/run.mjs` antes de enviar, mantenha paridade EN/PT/ES em toda string visível e preserve o funcionamento local-first sem conta nem rastreamento. Afirmações sobre castelos precisam indicar o tipo de fonte e marcar lendas e datas disputadas.

## Español
Ejecute `node tests/run.mjs` antes de enviar, mantenga la paridad EN/PT/ES en todo texto visible y preserve el funcionamiento local-first sin cuenta ni rastreo. Las afirmaciones sobre castillos deben indicar el tipo de fuente y marcar leyendas y fechas discutidas.
