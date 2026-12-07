# Fieldnotes

A small, customizable blog built with Jekyll. Write posts in Markdown and publish the site with GitHub Pages Actions.

## Make it yours

- Change the site name, description, and URL in `_config.yml`.
- Edit the homepage in `index.md` and the About page in `about.md`.
- Adjust colors, typography, and spacing near the top of `assets/css/style.css`.
- Replace or remove the sample post in `_posts`.

## Add a blog post

Create a Markdown file in `_posts` named `YYYY-MM-DD-your-title.md`, for example `2026-12-08-first-update.md`:

```markdown
---
layout: post
title: "Your post title"
date: 2026-12-08
description: "A short summary shown in the post list."
---

Write your post here using Markdown.
```

Commit and push the file to `main`; the workflow in `.github/workflows/pages.yml` will build and deploy the site.

## Publish on GitHub Pages

1. Push this project to a GitHub repository.
2. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**.
3. Push a change to `main`, or manually run **Deploy to GitHub Pages** from the **Actions** tab.

For a project site, GitHub Pages serves the site under `https://<username>.github.io/<repository>/`. Set `baseurl: "/<repository>"` in `_config.yml` for that case. For a user or organization site at `https://<username>.github.io/`, leave `baseurl` empty.
