# Anjaneya's portfolio

An original academic-style portfolio with a sidebar, project page, Markdown blog, responsive layout, and light/dark themes.

Upload the contents of this folder to the root of `anjaneya-shriv.github.io`. This version replaces the earlier al-folio starter. Remove that starter's Gemfile.lock, _config.yml, _pages, _projects, _data and _layouts before replacing with these files, so its old pages and dependencies do not conflict. Keep your own content backed up.

In Settings → Pages, select GitHub Actions. The Publish portfolio workflow builds the site.

## Add a post

Create `_posts/YYYY-MM-DD-title.md` with this front matter, followed by Markdown.

```yaml
---
title: Your title
nav: blog
description: A short description
---
```

Edit index.md for the bio and projects/index.md for projects. The initials are a placeholder for a future profile photo.

This repository is a project site. Its URL is https://anjaneya-shriv.github.io/anjaneya-shriv/ and `_config.yml` uses `baseurl: "/anjaneya-shriv"`.

## Paper write-ups and PDFs

Put a PDF in `assets/papers/`, such as `assets/papers/resnet-interpretation.pdf`. Create a post in `_posts/` with a date-prefixed filename, for example `2026-12-15-resnet-notes.md`:

```md
---
title: Understanding ResNet
nav: blog
category: Paper notes
description: My explanation of residual connections and the degradation problem.
pdf: /assets/papers/resnet-interpretation.pdf
---

Write an introduction here. Add headings, images, links and code as normal Markdown.

## What I learned

My explanation goes here.
```

The post appears as a preview in the blog index. Clicking it opens a reading page with the PDF link. Omit `pdf:` until the file exists. The PDF URL uses `relative_url` so it works at this repository's project-site address.
