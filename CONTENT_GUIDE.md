# Content guide

## Post format

Each `.md` file in `contents/` needs YAML frontmatter with these fields:

```yaml
---
title: "A useful post title"
slug: "a-useful-post-title"
milestone: 1st-year
date: 2025-09-15
summary: "A short preview shown on the journey card."
tags:
  - Programming
  - Reflection
coverImage: images/project-preview.jpg
---

Markdown content goes here. **GFM** tables, task lists, and fenced code blocks are supported.
```

Allowed `milestone` values are `1st-year`, `2nd-year`, `3rd-year`, `4th-year`, `ojt`, and `reflection`. Use unique slugs and ISO-compatible dates.

## Images and safe rendering

Standard Markdown images work, as do HTML `<img src="...">` elements:

```md
![Project screenshot](https://raw.githubusercontent.com/owner/content/main/posts/images/project.png)
<img src="images/diagram.png" alt="System diagram">
```

Absolute HTTP(S) image URLs are supported. Relative paths resolve beside the Markdown file. Paths starting with `/` resolve from the root of the configured content repository. Images are rendered responsively using Next.js Image in unoptimized mode, since the source host is chosen by content authors at runtime. Raw HTML is parsed and then sanitized; unsafe image protocols are not rendered.

## Local fallback

`content-fallback/` holds small sample posts so a new local checkout can boot before a remote source is configured. It is not selected when remote settings are present, and Vercel requires a complete remote configuration rather than using fallback content. Add the real journal to the separate GitHub content repository instead.
