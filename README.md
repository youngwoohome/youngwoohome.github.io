# Youngwoo Jung’s portfolio

GitHub Pages builds this site from `main` with Jekyll. The homepage is `index.html`, and project case studies live in `_work/`.

## Publish a Writing post

Create `_posts/YYYY-MM-DD-your-title.md`, add the front matter below, and write the title, description, and body in English. Use Markdown for the body. Commit it to `main` when it’s ready to publish. The post appears at `/writing/your-title/` and on the Writing index.

```markdown
---
title: "What I learned building live summaries"
description: "A short summary for the Writing index."
project: tofia
lang: en
---

## What I tried

Write the post here.
```

Use `tofia`, `replan`, `repo`, or `mri` as the project key to link a post to its case study. Omit `project` for a standalone note. Set `lang: en` on each post. Use a unique filename slug, since the date does not appear in the public URL.

The repository is public. Keep private drafts off GitHub until you’re ready to share them, even when they’re excluded from the built site.
