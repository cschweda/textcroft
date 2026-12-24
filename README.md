![Textcroft, an open source headless CMS. Files by default. SQLite if you like. No database server.](.github/assets/og-image.png)

# Textcroft

Textcroft is an open source, headless CMS for Node. It keeps your content in readable
files, or in SQLite if you prefer. There is no database server to run, and your content is
never locked in.

> **Status: early design.** There is nothing to install yet. The first milestone
> is proving that the editor can save and reopen a file without losing anything.

## The idea

Most headless CMSs put your writing in a database. Textcroft keeps it in Markdown
and YAML, under Git, and serves it to any frontend through REST or GraphQL.

- **Files by default.** Read, search, diff, branch and roll back your
  content with tools you already have.
- **SQLite if you like.** It's small, simple and one file, and fast enough for most blogs
  and text-based sites. Each site can choose it, and switch back later. It holds the same
  Markdown, with no server to run. There's no Postgres, MySQL or MongoDB.
- **Changes go live on publish.** The API serves them right away, with no rebuild.
- **Everything is free.** Roles, revisions, Git and both APIs are MIT licensed.
  There is no paid edition, and no license key.
- **Your server is the only limit.** Install it as often as you like, and run as many
  separate sites in one install as the machine can hold.

## What content looks like

An entry is a Markdown file. Components sit inside the prose, written in
[MDC](https://content.nuxt.com/docs/files/markdown) syntax:

```markdown
---
id: 01JFT3Q8Z6W5M2K9X4R7B1C0DE
title: The 2026 Budget, Explained
date: 2026-12-23
---

The budget has three parts, and only one of them is new.

::pull-quote
---
attribution: Budget office
---
Only one of them is new.
::

The rest of the story continues here.
```

The file names a component and never imports one, so it isn't tied to a framework. Each
frontend decides what `pull-quote` looks like. Vue comes first.

Editors never have to see this. They get a visual editor, and the file stays clean
underneath. The format may still change before the first release.

## Planned for 1.0

- Collections, single entries and reusable components, defined in YAML
- REST and GraphQL, for reading and writing, with the same permissions
- A visual editor that mixes prose and components
- Components in any Markdown field, with a Vue renderer first
- Drafts, scheduled publishing, live preview and Git-backed history
- Users, custom roles, two-factor sign-in and scoped API tokens
- Many separate sites in one install, each with its own content, editors and API
- A choice of files or SQLite for each site
- Media library and navigation trees
- Accessibility checks when an entry is published
- An importer for Strapi 5

Forms, translations and S3-compatible media storage are planned for 1.1.

## Roadmap

| Milestone | Goal |
|---|---|
| **M0** | Prose and blocks survive saving and reopening, with nothing lost |
| **M1** | Core: models, file storage, index, relations and command line |
| **M2** | REST and GraphQL |
| **M3** | Admin: sign-in, roles, entries and media |
| **M4** | Full editor, drafts, history and live preview |
| **M5** | Accessibility checks, Git sync, webhooks and backup |
| **M6** | Strapi importer and an example Nuxt site |
| **M7** | Beta, audits, documentation and real-world use |

## Hosting

Textcroft will need a server with a persistent disk and one long-running Node
process, such as a small virtual server. It won't run on serverless platforms.
Your frontend can live anywhere.

## Development

The project targets Node 24. With [nvm](https://github.com/nvm-sh/nvm):

```sh
git clone https://github.com/cschweda/textcroft.git
cd textcroft
nvm install
```

There is no code to run yet. Read the [design](docs/design.md) for what is planned and why.
Changes are recorded in the [changelog](CHANGELOG.md).

## The name

A croft is a small farm, usually worked by the family that lives on it. It rhymes
with "loft."

## License

[MIT](LICENSE) © 2026 Christopher Schweda
