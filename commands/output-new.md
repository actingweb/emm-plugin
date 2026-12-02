---
description: Create a new output in the Emm AI wiki (drafts, research, plans, dashboards, …).
---

Help me capture a new output in the Emm AI wiki. Arguments: $ARGUMENTS

Guide me through the `output_create` MCP tool:

1. Confirm an **area** and a **category**. Call `output_categories` and file under one of the user's categories. A name that is not listed is kept without a category; only the user adds categories, in the app. Use `area="space"` (with a `folder`) for a document I will keep working on.
2. Propose a **slug** (lowercase, kebab-case) and a **title**. For `space`, a slashed slug names a folder (`work/q1/notes`): call `output_categories` first and file into an existing folder (names match ignoring case); name a new folder only if I ask for one.
3. Write a one-line **`short_description`** that will surface in list views.
4. Confirm the **body** (valid Markdown; H1, then H2/H3 sub-sections; YAML frontmatter at top for metadata when relevant). For a diagram, write a fenced `svg` block labelled with its caption (` ```svg Caption `); it is stored as an image.
5. Run `output_create` and report the resulting `category:id` plus a Wiki link.

If I want a styled HTML report saved as designed (read-only), use `output_publish_html` instead if it is in your tool list: one self-contained HTML document with an inline `<style>`; scripts (inline or from an `https:` CDN) and inline handlers run in a sandboxed frame that cannot make requests beyond loading those scripts and styles (never put private data in their URLs), so keep the numbers readable without them; no remote images or stylesheets. Text I will keep editing stays Markdown.
