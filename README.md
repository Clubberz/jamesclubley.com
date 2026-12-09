# jamesclubley.com

Personal portfolio site, built with Jekyll and hosted on GitHub Pages.

## Put it online

1. On GitHub, create a new **public** repository (for example `clubberz/jamesclubley.com`).
2. Upload everything in this folder to the repository root (drag and drop works on the repo page, or use `git push`).
3. In the repo, go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then Save.
4. On the same page, under **Custom domain**, enter `jamesclubley.com` and save. (The `CNAME` file in this folder already contains it.)
5. At your domain registrar, set these DNS records:

   | Type  | Host | Value |
   |-------|------|-------|
   | A     | @    | 185.199.108.153 |
   | A     | @    | 185.199.109.153 |
   | A     | @    | 185.199.110.153 |
   | A     | @    | 185.199.111.153 |
   | CNAME | www  | clubberz.github.io |

   Delete any old A records or "parking" records for `@` first.
6. Once DNS has updated (minutes to a few hours), go back to **Settings > Pages** and tick **Enforce HTTPS**.

## Add a new post

Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`:

```markdown
---
title: "My New Project"
categories: [Formula SAE]        # one of: Formula SAE, Race Cars, Composites, Motorcycles
tags: [FSAE, CFD]
image: /assets/img/my-photo.jpg  # optional featured image
summary: "One or two sentences shown on the home page."
---

Write the post here in Markdown.

{% include figure.html src="/assets/img/another.jpg" caption="Caption text" %}
```

Put images in `assets/img/`. Add `thumb_fit: contain` for wide diagrams so the home page thumbnail isn't cropped, and `show_image: false` to hide the featured image at the top of the post.

To add a category, add it to `_data/categories.yml` and copy one of the folders in `category/`, changing the `slug`.

## Preview locally (optional)

```
gem install jekyll
jekyll serve
```

Then open http://localhost:4000.
