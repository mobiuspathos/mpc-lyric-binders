# mpc-lyric-binders

Two tools for Mission Peak Choir that turn pasted lyrics into printable pages:
- **Binder Maker:** letter-size binder pages, one song per page.
- **Booklet Maker:** the Holiday Caroling booklet, in booklet, print and phone versions.

`README.md` has the typing rules, layout rules, printing and testing details. Read it before changing how either tool behaves.

## Main files
| Path | What it is |
|---|---|
| `src/template.html` | Binder Maker source |
| `src/booklet.html` | Booklet Maker source |
| `src/lyrics-core.js` | Lyrics reader shared by both |
| `src/fonts/` | Fonts and their license. Leave unmodified |
| `scripts/build.js` | Builds the two tools from `src/` |
| `scripts/render-pdf.js`, `scripts/render-booklet.js` | Make PDFs without opening Chrome |
| `scripts/convert-legacy.js` | Converts the old song file format |
| `tests/` | Automated tests |
| `examples/` | Song text. `caroling-booklet.txt` is also built into Booklet Maker as its starting text |
| `compose.yaml`, `Dockerfile`, `docker/nginx.conf` | Docker setup |

## Generated: do not hand-edit
- `binder-maker.html`, `booklet-maker.html`: built from `src/` and `examples/caroling-booklet.txt`. They are in git, so commit them with their sources.
- `binder.pdf`, `booklet-pdfs/`, `test-results/`: local output, not in git.

## Run, build, test
Start Docker Desktop, then run these in this folder. If `docker` is not found, it is in `~/.docker/bin`.

```bash
docker compose run --rm test
docker compose run --rm build-html
docker compose run --rm pdf examples/holiday-caroling.txt binder.pdf
docker compose run --rm booklet-pdf examples/caroling-booklet.txt booklet-pdfs
docker compose up -d web
docker compose down
```

- `test` rebuilds the two HTML files first, then should end with "60 passed".
- `web` serves http://localhost:8080 (booklet: `/booklet-maker.html`) and rebuilds when `src/` changes. `down` stops it.

## Working rules (both Claude Code and Antigravity)
- Start: read this file and only the newest note in `handoff-notes/`.
- Plain language, short replies. Cody is not technical.
- Ask before sending, publishing, deleting, spending or committing. Pushing counts as publishing.
- No secrets in files.
- Use Docker rather than installing things on the Mac.
- Run the tests after any change. If you change a rule on purpose, update its test too.
- Keep the Playwright version the same in `package.json` and `Dockerfile`.
- Only add lyrics Cody has the right to print, such as public-domain carols.
- When Cody approves a commit: run `git solo cm`, then `git duet-commit`.
- Neither app sees the other's chats. Before stopping, write a dated note in `handoff-notes/` (done, waiting on Cody, next step).
