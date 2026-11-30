# Syncin with BetMGM

A standalone, seven-page ADIO acquisition proposal and connected fan experience concept adapted for BetMGM.

**Website:** https://ronvigil-design.github.io/syncin-betmgm/

This public repository contains the complete website source and assets. GitHub Pages publishes the `gh-pages` branch. The separate Sites deployment remains unchanged.

To publish changes after committing them on `main`:

```sh
git subtree push --prefix dist origin gh-pages
```

## Run locally

No dependency installation or build is required:

```sh
python3 -m http.server 4173 --directory dist
```

Open http://localhost:4173.

## Files

- `dist/`: complete static website, scripts, styles, fonts, and BetMGM artwork.
- `.openai/hosting.json`: identity and static hosting configuration for the existing Sites website.
- `adaptation-sources.json`: original industry references retained from the source proposal.
- `BUILD-NOTES.txt`: adaptation notes.
- `verification/`: responsive checks, content verification, and homepage preview.

All seven pages and financial assumptions are retained from the source proposal. FanDuel / Flutter company examples remain explicitly attributed as industry context. These assumptions are not a BetMGM forecast. This is an independent concept, not a launched BetMGM integration.

The executive summary is available at `presentation.html` with a Print / Save as PDF control.
