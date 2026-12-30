<a href="https://douy.org/"><img src="./assets/coast.webp" width="100%" alt="collapsingsea — Making things I wish existed."></a>

<p align="center">Hi, I’m <strong>Chenxi</strong>. I build tools for my own work and little worlds you can step into.</p>

## Worlds you can visit

<table>
<tr>
<td width="50%" valign="top">

**[Tideline Moonlit · 月汐居](https://github.com/collapsingsea/tideline-moonlit)**

Slide open the glass door and follow the lights down to the sea. Look back at the warm glow of the windows.

[Walk to the sea →](https://douy.org/play/tideline/)

</td>
<td width="50%" valign="top">

**[Yixian · 一线](https://github.com/collapsingsea/yixian)**

An NPC knows just seven lines. Before her game shuts down, the programmer who wrote them takes her beyond its borders.

[Play the story →](https://douy.org/play/yixian/)

</td>
</tr>
</table>

<sub>Both run in a desktop browser. Yixian takes about eight minutes and is in Chinese.</sub>

## Tools I build

**[Senju · 千手](https://github.com/collapsingsea/senju)**  
Ask an agent a question, change its instructions, or stop a task while its tools are still running.

**[Yunchuang · 云窗](https://github.com/collapsingsea/yunchuang)**  
Open a wide dashboard in landscape and a reading list in portrait. Each site gets its own window, zoom, and layout on Android.

**[Mobile TUI Remote](https://github.com/collapsingsea/mobile-tui-remote)**  
Pick up a running Claude Code or shell session from your phone’s browser, with touch scrolling and text selection.

## Open source

[15 merged pull requests](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Acollapsingsea+-user%3Acollapsingsea) across **14 projects** · As of December 2026

- [gptme](https://github.com/gptme/gptme/pull/6292) — Pressing Enter to confirm a Chinese character no longer selects a file.
- [Supervision](https://github.com/roboflow/supervision/pull/3468) — Indexed PNGs keep their transparency in notebooks.
- [Pipenv](https://github.com/pypa/pipenv/pull/6936) — Editable paths with spaces survive a requirements export. Shipped in [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3).

<details>
<summary>All 15 merged fixes and a bug report</summary>

### A few bugs I worked on

- **gptme** · [#6292](https://github.com/gptme/gptme/pull/6292) — When typing Chinese in the WebUI, pressing Enter to confirm a character could select a file instead. The input method now gets the keystroke before file autocomplete. Covered by regression tests and verified in Chromium.
- **Supervision** · [#3468](https://github.com/roboflow/supervision/pull/3468) — Preserved transparency when displaying indexed PNGs in notebooks.
- **uiautomator2** · [#1292](https://github.com/openatx/uiautomator2/pull/1292) — Fixed a crash when Android returned a child element as a string ID and the client tried to read it as a dictionary.
- **Pipenv (PyPA)** — Fixed two export bugs in `pipenv requirements` and added regression tests for both.
  - [#6936](https://github.com/pypa/pipenv/pull/6936) — Quoted editable paths containing spaces so `pip install -r` reads the full path and any extras. Released in [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3).
  - [#6887](https://github.com/pypa/pipenv/pull/6887) — Kept platform-specific version pins when combining dependency groups. Released in [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1).

### Other merged fixes

| Project | What changed |
| --- | --- |
| [adbutils](https://github.com/openatx/adbutils/pull/223) | Read complete file metadata even when ADB sends it in several chunks. |
| [bpython](https://github.com/bpython/bpython/pull/1098) | Avoided rebuilding the entire history for each candidate in a forward search. |
| [Camelot](https://github.com/camelot-dev/camelot/pull/955) | Enabled PDF table extraction from pipes and HTTP responses that cannot seek. |
| [Chatbox](https://github.com/chatboxai/chatbox/pull/4235) | Kept paragraphs after multiline equations from being rendered as math. |
| [NiceGUI](https://github.com/zauberzeug/nicegui/pull/6717) | Kept horizontal and vertical lines visible when plot axes scale automatically. |
| [OpenAI PHP Client](https://github.com/openai-php/client/pull/903) | Accepted Base64-encoded embeddings while preserving the default array format. |
| [Piper](https://github.com/OHF-Voice/piper1-gpl/pull/493) | Used the configured default speaker when PyTorch inference receives no speaker ID. |
| [Pygments](https://github.com/pygments/pygments/pull/3740) | Stopped JSON5 block comments at the first closing delimiter so later code stays visible to the lexer. |
| [RapidFuzz](https://github.com/rapidfuzz/RapidFuzz/pull/556) | Stopped the Python Smith–Waterman search as soon as it reached the highest possible score. |
| [Urwid](https://github.com/urwid/urwid/pull/1942) | Hid the cursor when a terminal view shrinks to zero width or height. |

### Bug reports

**MTEB** — Reported and reproduced a retrieval evaluation bug that dropped one candidate at the largest cutoff when `skip_first_result=True`. The maintainers merged a fix. [Bug report #6093](https://github.com/embeddings-benchmark/mteb/issues/6093) · [Merged fix #6100](https://github.com/embeddings-benchmark/mteb/pull/6100)

I use AI coding agents to help investigate bugs, implement fixes, and run regression tests.

</details>

<br>

<img src="./assets/lighthouse.svg" width="100%" alt="A lighthouse on the coast at dusk">

<p align="center"><em>There’s still so much I want to make.</em> &nbsp; · &nbsp; <a href="https://douy.org/">douy.org</a></p>
