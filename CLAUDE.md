# MonkeyTypePortable: notes for Claude

Build, test and release recipes, decisions and gotchas, kept in the repo so every computer has them.

Monkeytype Portable lives at `%USERPROFILE%\Music\Claude\Projects\MonkeyTypePortable`. Started 2026-10-18; v1.0.0 delivered. The user asked for a monkeytype recreation that is local, offline and portable, built with the REA (reverse-engineer-anything) skill.

- The installed PWA (Brave app id `picebhhlijnlefeleilfbanaghjlkkna`) caches only icons and the manifest, so the real app was captured once from monkeytype.com via REA `capture_browser_scenario` (Brave headless). Findings are in `docs\REVERSE-ENGINEERING.md`. Raw extracted data (themes.json, word lists, quotes, default config) is in `captured\`, and `tools\build-data.py` turns it into `web\data\*.js`.
- `web\` is a plain HTML/CSS/JS app (core, words, test, result, pages, commandline, app .js). It loads data via script tags, so it also works from file://. Preview with the `.claude\launch.json` entry `monkeytype-portable-web` (python http.server 8765 serving `Projects\MonkeyTypePortable\web`).
- Shell: `src\MonkeyTypePortable` (WPF net8.0-windows + WebView2 1.0.2903.40). It embeds `web\**` and serves it on `https://app.monkeytype.portable/`, and blocks every other request. Data is in `MonkeyType-Data\` next to the exe (the WebView2 profile holds localStorage).
- Publish with `.\publish.ps1` → `dist\MonkeyType.exe` (~64 MB). Smoke test: copy the exe to a scratch folder and run `--smoke`, which writes `MonkeyType-Data\smoke.txt` (theme, word and quote counts, blocked requests should be 0). Visual check: PrintWindow capture with SetThreadDpiAwarenessContext(-4). Never leave test data in `dist\`.

**Why:** feedback-driven iteration like portasnap-project and filehub-project; this avoids re-deriving the capture, stack and test recipe.
**How to apply:** edit `web\` (no rebuild is needed to preview in the browser), then republish and run the smoke test; see user-testing-preference.
