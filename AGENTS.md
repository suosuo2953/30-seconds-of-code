# 30 seconds of code

A curated collection of useful JavaScript snippets. This is a static documentation/content project — no backend services, databases, or Docker required.

## Cursor Cloud specific instructions

### Project overview

- Snippets live as individual `.md` files in `snippets/`
- Build scripts in `scripts/` generate `README.md` and `docs/index.html` from snippets
- Tag metadata is stored in the flat-file `tag_database`

### Available npm scripts

| Command | Purpose |
|---|---|
| `npm run builder` | Regenerates `README.md` from snippets and `tag_database` |
| `npm run webber` | Regenerates `docs/index.html` (the static website) |
| `npm run tagger` | Updates `tag_database` and logs tag statistics |
| `npm run linter` | Lints all snippet JS code via `semistandard --fix` |

### Running the dev server

The `npm start` script in `package.json` references a nonexistent `build-list` script and `./build` directory. To serve the site locally, run:

```sh
npx live-server ./docs --port=8080 --no-browser
```

This serves `docs/index.html` (the built website) on port 8080.

### Key gotchas

- The linter script (`npm run linter`) creates temporary `.temp.js` files in the workspace root while running. These are cleaned up automatically but may appear briefly.
- After modifying any snippet in `snippets/`, you must run both `npm run builder` and `npm run webber` to regenerate the outputs.
- The `punycode` deprecation warning from `npm run webber` is harmless (comes from `markdown-it` dependency).
- `README.md` is auto-generated — do not edit it directly; modify snippet files or `static-parts/` instead.
