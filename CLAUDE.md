# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **Mintlify documentation site** — the Mintlify Starter Kit. It is a
content repository, not an application: pages are authored in **MDX**, the site
is configured by a single `docs.json`, and Mintlify builds and hosts it. There
is no application source code, no test suite, and no `package.json` — the only
tooling is the Mintlify CLI (`mint`), installed globally.

When editing, you are writing documentation content and configuring
navigation/appearance. Keep changes valid MDX and keep `docs.json` in sync with
the files that exist.

## Repository layout

```
docs.json                 Site config: theme, colors, navigation, navbar, footer
index.mdx                 Home / Introduction page
quickstart.mdx            Quickstart guide
development.mdx           Local preview instructions
essentials/               "Writing content" + "Customization" guide pages
  markdown.mdx  code.mdx  images.mdx  reusable-snippets.mdx
  settings.mdx  navigation.mdx
ai-tools/                 Guides for AI dev tools
  claude-code.mdx  cursor.mdx  windsurf.mdx
api-reference/            API docs tab
  introduction.mdx
  openapi.json            OpenAPI spec driving the endpoint examples
  endpoint/               get.mdx  create.mdx  delete.mdx  webhook.mdx
snippets/                 Reusable MDX snippets (e.g. snippet-intro.mdx)
images/                   Screenshots / hero images (png)
logo/                     light.svg, dark.svg
favicon.svg
README.md                 Starter-kit readme (setup + publishing)
```

## `docs.json` is the source of truth for structure

`docs.json` (schema: `https://mintlify.com/docs.json`) controls the theme,
brand colors, logo, navbar, footer, and — most importantly — the **navigation
tree**. Pages only appear in the site if they are listed under a `group` in a
`tab`. Two tabs are defined: **Guides** and **API reference**.

Rules of thumb:

- **Add a page:** create the `.mdx` file, then add its path (without the
  `.mdx` extension, relative to repo root — e.g. `essentials/code`) to the
  appropriate `group.pages` array in `docs.json`. A file that isn't referenced
  won't show up in navigation.
- **Remove/rename a page:** update every reference in `docs.json` and any
  in-page `href` links (e.g. `/quickstart`, `/essentials/settings`).
- **Links** in MDX use root-relative paths without the extension
  (`href="/api-reference/introduction"`).

## Page conventions

- Every content page starts with **YAML frontmatter** containing at least
  `title` and `description`:

  ```mdx
  ---
  title: "Page title"
  description: "One-line summary shown in metadata and search"
  ---
  ```

- Body is **MDX**: Markdown plus Mintlify components. Components already used in
  this repo (match them rather than inventing markup): `<Card>`, `<Columns>`,
  `<Steps>`/`<Step>`, `<Info>`, `<Note>`, `<Tip>`, `<Warning>`. Icons use
  Font Awesome names (e.g. `icon="rocket"`).
- **Reusable content** lives in `snippets/` and is imported/embedded rather than
  duplicated — see `essentials/reusable-snippets.mdx` for the pattern.
- **API reference** pages are driven by `api-reference/openapi.json`. When
  changing endpoints, update the OpenAPI spec; the endpoint example pages and
  `docs.json` navigation reference it.

## Local development

There is no build step to run in CI here; Mintlify builds on push. To preview
locally (requires Node.js 19+):

```bash
npm i -g mint     # install the Mintlify CLI
mint dev          # serve at http://localhost:3000, run from the repo root (where docs.json is)
mint update       # upgrade the CLI if dev won't start
```

A 404 on a page usually means you're not in the folder containing `docs.json`,
or the page isn't listed in `docs.json` navigation.

## Publishing

Changes deploy automatically to production when merged to the **default branch**
(`main`), via the Mintlify GitHub app. Do not add custom deploy scripts.

## Working in this repo

- Keep edits scoped to content + `docs.json`. There is no app logic to change.
- After adding or moving pages, verify `docs.json` navigation and internal
  `href`s still resolve.
- Prefer existing Mintlify components and the established frontmatter style over
  raw HTML.
- Images go in `images/`; reference them with root-relative paths.

## Git workflow

- Development branch for AI-assisted work: **`claude/claude-md-docs-yszahn`**.
  Create it from the latest default branch if it does not exist; commit with
  clear messages; push with `git push -u origin claude/claude-md-docs-yszahn`.
- Default branch: **`main`**.
- Do **not** open a pull request unless explicitly asked.
