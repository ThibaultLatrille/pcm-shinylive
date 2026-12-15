# pcm-shinylive

Browser edition of the **Master PCM 2027** practicals (TP1–TP5, student + correction),
running R in the browser via [Shinylive](https://shinylive.io/r/) (webR/WebAssembly) —
no server, no local R install.

**Live site:** https://thibaultlatrille.github.io/pcm-shinylive

## Structure

- `tpN.qmd` / `tpN-correction.qmd` — Quarto docs converted from the PCM notebooks
  (`Master - PCM - 2027/TP*`), with `{shinylive-r}` runnable blocks.
- `TP*/data`, `TP*/results*` — data files the TPs read (copied to the site root; notebook
  paths `/files/phylogeny_course/...` were rewritten to relative `TP*/...`).
- `_extensions/shinylive` — quarto-ext/shinylive.
- `_site/` — rendered site (git-ignored), deployed to the `gh-pages` branch.

## Rebuild & redeploy

Requires R with the `shinylive` package (`install.packages("shinylive")`) and Quarto.

```bash
SHINYLIVE_WASM_PACKAGES=0 quarto render   # -> _site/ ; 0 = packages install at runtime from repo.r-wasm.org
git checkout --orphan gh-pages && git rm -rf --cached . -q
git clean -fdxq -e _site && cp -r _site/. . && rm -rf _site
git add -A && git commit -m "Deploy" && git push --force origin gh-pages
git checkout main
```

GitHub Pages serves the root of `gh-pages`.

## Limitations

- Each `{shinylive-r}` block is a standalone app (the Quarto extension does not yet share
  state between blocks), so each block re-installs/re-loads its packages.
- TP2 calls the `phyml` binary and TP4/TP5 use PAML/ASTRAL (Java) — those steps fail
  in the browser; run them locally in R/RStudio. Everything else runs in-browser.
- R packages must exist as wasm builds in https://repo.r-wasm.org (ape, phytools,
  phangorn, geiger, nlme, caper, diversitree, corHMM, picante, OUwie are used).
- All state (files, installed packages) lives in the visitor's browser only.
