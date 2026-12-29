# The Math of LLMs

Keep learner-facing text in English. This repository contains public course materials. Keep lesson drafts, answer keys, credentials and model weights out of commits.

## Interactive demos

The catalog reads `docs/demos.json` and `docs/modules.json`. Demo pages live under `docs/mNN/<slug>/` and share components in `docs/kit/`. Preserve existing demo URLs because lessons link directly to them. Use relative paths so the site works under `/math-of-llms/`.

## Check changes

Run `python -m http.server 8000 --bind 127.0.0.1 --directory docs` from the repository root. Open http://127.0.0.1:8000/ and follow the catalog links to the changed demos. Check the initial values, controls and browser console. When editing a shared component, check every demo that imports it.

Only the course author updates lessons on Stepik.
