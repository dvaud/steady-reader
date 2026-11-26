# Notes for coding agents

Steady is a local, voice-guided reader: a Flask server (`app.py`) plus one vanilla-JS page (`static/`). Read
`README.md` first. The user runs it on macOS and Windows, and it's developed here on Linux too.

## Commands

```bash
uv sync                                    # install (Python 3.10–3.13, managed by uv)
STEADY_DATA=$TMPDIR/steady NO_BROWSER=1 PORT=41799 uv run app.py   # run headless for testing
curl -s localhost:41799/api/library        # probe; /api/ping is the health check
uvx ruff check . && uvx ruff format --check .   # lint (no config yet: ruff defaults)
```

- **Always set `STEADY_DATA` to a scratch folder when you run it.** The default `data/` is the user's real library,
  bookmarks and voices. Never write to it, delete it or commit it (it's gitignored).
- `NO_BROWSER=1` stops it opening a browser. The default port 41737 may be in use by the user's own copy, so pick
  another `PORT`. Stop the server when you're done.
- First use of a voice downloads about 63 MB into `$STEADY_DATA/voices`. Avoid it in tests unless you need speech.
- There's no test suite. Check changes by running the server and using the API, or drive the page with
  `agent-browser` or Playwright (hold Space = read, so use key down/up events).

## Map

| path | what |
|---|---|
| `app.py` | Flask routes (`/api/*`), import jobs, idle exit, Windows self-update |
| `reader/extract.py` | PDF (PyMuPDF, OCR via Tesseract), DOCX (mammoth), HTML/URL (trafilatura), Markdown → paragraphs |
| `reader/tts.py` | Piper voices: download, cache, synthesis, word timings |
| `reader/langdetect.py` | picks a voice language |
| `static/app.js`, `index.html`, `style.css` | the whole reader UI (one large file, no build step) |
| `mac/` | Steady.app launcher, `make-app.sh`, `release.sh` |
| `Steady.bat`, `Steady.command` | Windows / macOS double-click starters |
| `integrations/` | Obsidian plugin and Raycast extension (their own `package.json`) |

## Rules

- Keep it local and offline after first setup. No new network calls or telemetry.
- Must keep working on macOS, Windows and Linux: use `pathlib`, and no shell-only tricks in Python.
- No frontend build step: `static/` is served as is.
- Version lives in `pyproject.toml`. `mac/release.sh` publishes releases, and only the user runs it.
- Keep `uv.lock` in sync (`uv lock`) when dependencies change.
