# event-study-blog

Replication archive for *Event Study*, a Substack blog on causal inference with panel data: <https://yiqingxu.substack.com>.

## What's here

Each post that uses code or data gets a folder under `posts/`:

```
posts/
  YYYY-MM-DD-slug/
    README.md        # post summary + link to the Substack post
    analysis.R       # or .qmd / .py
    data/
    figs/
shared/
  refs.bib           # accumulating bibliography
  utils/             # helpers reused across posts
```

## What's not here

Post text. Substack is the canonical store for prose; this repo is the reproducibility scaffold only.

## License

Code: MIT (see `LICENSE`). Data: per-post, see each `posts/<slug>/README.md`.

## Companion project

Quarto textbook *Notes on Causal Panel Methods* (currently private): <https://github.com/xuyiqing/panel-notes>.
