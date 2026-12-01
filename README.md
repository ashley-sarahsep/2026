# 2026, so far

A one-page, slide-style look at what I built in 2026. Plain HTML, no build step.

## Publish it on GitHub Pages

1. Create a new public repo (for example `2026`).
2. Upload `index.html` and the `images` folder to the root of the repo.
3. Go to **Settings > Pages**, set the source to **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The page goes live at `https://ashley-sarahsep.github.io/<repo-name>/` within a minute or two.

## Editing

- All the text is in `index.html`. Each slide is a `<section class="slide">`.
- Screenshots live in `images/`. Swap a file and keep the same name, or update the `src`.
- Every external link has `target="_blank"`, so it opens in a new tab.
- Keyboard: arrow keys, Page Up/Down, Space, Home and End move between slides. On phones it scrolls normally.
