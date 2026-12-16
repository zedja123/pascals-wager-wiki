# CLAUDE.md - Pascal's Wager wiki

- Generated static site (GitHub Pages: https://zedja123.github.io/pascals-wager-wiki/). It documents the base game, not the mod.
- Don't hand-edit the HTML. Sources are `wiki/articles/**/*.md` in the private PWTeamMod repo; build with `python tools/wiki_site.py` there (output `build/wiki_site/`), lint with `tools/wiki_lint.py`, then copy the output here.
- Article format: first line `<!--wiki {"title", "category", "summary", "infobox"} -->`, then Markdown with `[[wiki links]]`.
- Facts come from the datamine (game tables and code); check numbers against the data kit before changing them.
- Text is our own summary; no copied game text, art or mod spoilers. Not affiliated with TipsWorks.
- Plain hyphens and straight quotes; no emojis.
