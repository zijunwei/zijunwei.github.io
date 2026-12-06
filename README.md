# zijunwei.github.io

Personal site built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed to GitHub Pages by GitHub Actions.

## Everyday commands

```bash
hugo server -D                              # local preview at http://localhost:1313 (includes drafts)
hugo new content posts/my-deep-dive.md      # new blog post (starts as draft)
```

Remove `draft: true` from a post's front matter to publish it, then commit and push to `main`; the site rebuilds in about a minute.

## Layout

| Path | What |
|---|---|
| `hugo.yaml` | Site config: title, menu, icon links |
| `content/_index.md` | Home page: icon links and the Updates list (newest first) |
| `content/posts/` | Blog posts (deep dives) |
| `content/search.md`, `content/archives.md` | Search and Archive pages; not in the menu, reachable at `/search/` and `/archives/` (tags at `/tags/`) |
| `layouts/` | Small additions: KaTeX math rendering, `social-icons` shortcode |
| `themes/PaperMod/` | Theme (git submodule — don't edit; override in `layouts/` instead) |
| `.github/workflows/deploy.yml` | Build and deploy to GitHub Pages |

## Writing

- Math: `$inline$` and `$$block$$` (LaTeX, rendered at build time).
- Raw HTML / small interactive widgets can be embedded directly in Markdown.
- Images: put them next to the post using a page bundle (`content/posts/my-post/index.md` + `my-post/fig.png`).

## Maintenance

- Update the theme: `git submodule update --remote themes/PaperMod`
- Keep `HUGO_VERSION` in `.github/workflows/deploy.yml` in sync with `hugo version`.
