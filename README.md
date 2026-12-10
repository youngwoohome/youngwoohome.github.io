# Youngwoo Jung’s portfolio

GitHub Pages builds this site from `main` with Jekyll. The homepage is `index.html`, and project case studies live in `_work/`.

## Publish a Writing post

Create `_posts/YYYY-MM-DD-your-title.md`, add the front matter below, and write the body in Markdown. Commit it to `main` when it’s ready to publish. The post appears at `/writing/your-title/` and on the Writing index.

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

Use `tofia`, `replan`, `repo`, or `mri` as the project key to link a post to its case study. Omit `project` for a standalone note. Use `lang: ko` for Korean posts and `lang: en` for English posts. Use a unique filename slug, since the date does not appear in the public URL.

The repository is public. Keep private drafts off GitHub until you’re ready to share them, even when they’re excluded from the built site.
