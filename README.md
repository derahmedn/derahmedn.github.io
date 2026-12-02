# derahmedn.github.io

Personal technical blog built with [Hugo](https://gohugo.io) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed to GitHub Pages at https://derahmedn.github.io.

## Write a post

```bash
hugo new content posts/my-post-title.md
```

New posts start with `draft = true`, so they stay off the live site until that line is changed to `draft = false`.

Front matter options:
- `tags = ['embedded', 'c']` groups posts on the Tags page.
- `summary = '...'` sets the preview text on the post list.
- `math = true` loads KaTeX. Write inline math as `$x^2$` or `\(x^2\)` and display math as `$$...$$` or `\[...\]`.

Images: put them next to the post using a page bundle (`content/posts/my-post/index.md` plus `content/posts/my-post/figure.png`) and reference them as `![alt text](figure.png)`.

## Preview locally

```bash
hugo server -D
```

Open http://localhost:1313. `-D` includes drafts; they only show locally.

## Publish

```bash
git add . && git commit -m "Add post: My post title" && git push
```

GitHub Actions builds and deploys the site on every push to `main` (see `.github/workflows/hugo.yml`). Progress is visible in the repository's Actions tab.

## Fresh clone

The theme is a git submodule:

```bash
git clone --recurse-submodules https://github.com/derahmedn/derahmedn.github.io.git
```
