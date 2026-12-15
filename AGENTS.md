# AGENTS.md

Curated "awesome list" of accessibility resources. Content is plain Markdown only — no build, package manager, local test, lint, or typecheck commands exist.

## Hard constraint: no overlays, open source only

Overlay-based accessibility tools are explicitly rejected (see README disclaimer and [Overlay Fact Sheet](https://overlayfactsheet.com/en/)). Do not add them.

Paid or proprietary tools are also rejected; only open-source tools are accepted.

## Adding a resource

1. Edit the matching section in the single `README.md` (one section per category).
2. Register a new category in the Table of Contents at the top of `README.md` if you add a section.
3. Insert the item alphabetically among existing entries. Do not re-sort or reformat whole sections to fix existing order — many sections are only loosely sorted.
4. Entries are plain bullet lists (no tables), matching the `W3C Specification` section: `- [Name](url)` plus inline metadata as used by that section. Append ` - Description`/` - Author` and `(EN)`, `(PT-BR)`, etc. where the section carries them; never convert a section back to a table.
5. Include a description where the section's entries carry one, and set the language code (`EN`, `PT-BR`, `EN-US`, `FR`, `DE`, ...) where the section tracks it.
6. Verify links resolve; the only automated check is the `markdown-link-check` GitHub Action (`.github/workflows/action.yml`) that runs on every push and will fail on broken links. Run it locally with `npx --yes markdown-link-check@3 -q -c .markdown-link-check.json README.md`. The shared `.markdown-link-check.json` ignores `twitter.com`/`x.com`/`linkedin.com` and treats `403`/`429` as alive. A `Status: 0` usually means the sandbox could not connect (DNS/TLS), not that the link is dead — confirm before removing.

## Conventions

- The list is English-only. Keep each entry's original language (title/description) instead of translating it.
- New sections: only when needed, second-level (`##`) headings, and register them in the ToC.
- Follow `.editorconfig`: UTF-8, LF, 2-space indent, final newline. Note `*.md` has `trim_trailing_whitespace = false` — do not strip trailing spaces from Markdown.
