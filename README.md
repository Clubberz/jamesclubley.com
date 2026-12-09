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

## Add or edit a project

Each project is one file in `_projects/`. Copy an existing one and change the top section:

```yaml
---
title: Short, plain title
group: featured        # featured, fsae, or other (sets where it shows on the home page)
order: 5               # position within its group
team: Rice Racing FSAE
when: Spring 2027
result: "One or two sentences with the outcome and a number."
role: What you personally did.
team_size: Who else was involved
tools: Software and methods used
status: Where it stands now
image: /assets/img/my-image.jpg   # optional
thumb_light: true                 # set for images with a white background
---
```

Then write the body in Markdown under "The problem", "What I did", "Results" and "What's next". Add images with:

```
{% include figure.html src="/assets/img/photo.jpg" caption="Caption" light=true size="md" %}
```

Put images in `assets/img/`. To update the resume, replace `assets/docs/James_Clubley_Resume.pdf` with a new file of the same name.

## Preview locally (optional)

```
gem install jekyll
jekyll serve
```

Then open http://localhost:4000.
