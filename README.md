# CTI-OSINT-PUBLIC Portfolio

This is a minimal portfolio website built with Jekyll and hosted on GitHub Pages.

## Quick Start

The site is automatically deployed to GitHub Pages. To view it:

1. Enable GitHub Pages in repository settings:
   - Go to **Settings** → **Pages**
   - Source: `main` branch
   - Theme: jekyll-theme-minimal (optional, already configured in _config.yml)

2. Your site will be available at: `https://DK-CTI-Hub.github.io/CTI-OSINT-PUBLIC/`

## Structure

```
├── _config.yml          # Jekyll configuration
├── index.md             # Homepage
├── README.md            # This file
└── assets/              # Images, CSS, etc. (optional)
```

## Customization

Edit `index.md` to add:
- Your bio and expertise
- Links to projects
- Social media profiles
- Blog posts (add to `_posts/` folder)

## Add Blog Posts

Create files in `_posts/` with format: `YYYY-MM-DD-title.md`

Example:
```markdown
---
layout: post
title: My First Post
---

Content here...
```

---

For more info, visit [Jekyll Docs](https://jekyllrb.com/)
