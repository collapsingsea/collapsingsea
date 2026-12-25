## Open-source contributions

- **MTEB** — Reported and reproduced a retrieval evaluation bug that dropped one candidate at the largest cutoff when `skip_first_result=True`. The maintainers merged a fix. [Bug report #6093](https://github.com/embeddings-benchmark/mteb/issues/6093) · [Merged fix #6100](https://github.com/embeddings-benchmark/mteb/pull/6100)
- **Pipenv (PyPA)** — Two merged fixes to `pipenv requirements`, both AI-assisted and covered by regression tests.
  - [#6936](https://github.com/pypa/pipenv/pull/6936) — Quoted paths with spaces in editable requirements so `pip install -r` reads the full path and any requested extras. Included in [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3).
  - [#6887](https://github.com/pypa/pipenv/pull/6887) — Preserved platform-specific version pins when combining dependency groups. Released in [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1).
- **gptme** — Fixed a WebUI keyboard event ordering bug that let file autocomplete intercept keystrokes during IME composition (including Chinese input). AI-assisted fix with regression tests and Chromium verification. [Merged PR #6292](https://github.com/gptme/gptme/pull/6292).
