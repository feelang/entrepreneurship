---
name: business-dict
description: Add or update entries in this project's Business Dictionary from reading notes, book excerpts, or business and product management concepts, and regenerate the website. Use for requests such as 添加 business dict item or 更新商业词典.
---

# Business Dictionary

Work from the entrepreneurship repository root. The source is `content/business-dict.md`; the generated page is `docs/business-dict.html`.

1. Read the existing dictionary to match its style and find related entries. Update an existing entry when the concept is already covered; otherwise insert a new entry in alphabetical order by English title.
2. Extract the business concept and practical lessons from the user's material. Repair obvious line-wrap and OCR artifacts; paraphrase clearly while preserving substantive details, numbers, and qualifications. If the user provides a source attribution, preserve it without inventing missing bibliographic details.
3. Use the dictionary's format: an English `##` title, a bold Chinese term on its own line, a concise English definition, and an English `**Example:**` paragraph. Prefer realistic examples from language-learning products or startups where relevant. Add `###` subsections and lists for useful frameworks, guidelines, or steps; keep uncomplicated entries short.
4. Edit the Markdown source, then run `npm run build` from the repository root. If dependencies are missing, use `npm ci` first. Check `git diff --check` and review the Markdown and generated HTML changes together.

Include both files when the user requests a commit or publication. Follow the repository README for publishing; do not infer permission to push from a request to add an entry.
