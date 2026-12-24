# Textcroft: Design Document

**Status:** Draft 1, December 23, 2026
**Author:** Christopher Schweda
**License:** MIT, every feature, no paid tier
**Name:** Textcroft. A croft is a small farm, usually worked by the family that lives on it. The name is about tending your content, not about land ownership: crofters were traditionally tenants. textcroft.com is registered. No trademark search has been done.

---

## 1. What this is

Textcroft is a self-hosted, headless CMS for Node. Content lives in readable files under Git, or in SQLite for sites that choose it. Any frontend can read and write it through REST or GraphQL.

It takes ideas from two products and code from neither:

| Idea | Source of inspiration |
|---|---|
| Files as the source of truth | Statamic |
| Structured blocks inside flowing prose | Statamic |
| Live preview, navigation trees | Statamic |
| API-first, any frontend | Strapi |
| Content types, reusable components, API tokens | Strapi |
| Accessibility checks at publish time | New |
| Roles, revisions, Git and both APIs, all free | New as a combination |

**Tagline:** A small, sturdy place to grow your content.

**In one line:** Files by default, SQLite if you like, and no database server.

### Who it is for

Developers who run small to mid-sized content sites, and the non-technical editors they support: public agencies, nonprofits, publications, documentation teams, small agencies.

### Goals for 1.0

1. An editor clicks Publish and the API serves the change within one second, with no rebuild.
2. Deleting the index loses nothing. It rebuilds from the content.
3. REST and GraphQL return the same data under the same permissions.
4. An editor who has never seen Markdown can write prose, insert blocks and never damage a file.
5. The admin meets WCAG 2.1 AA and helps authors publish accessible content.
6. One install runs as many separate sites as the server can hold, and nobody ever needs a license key.
7. Each site stores its content in files or in SQLite, and can switch from one to the other without losing a character.

### Not goals for 1.0

- Rendering websites or themes
- Running more than one server process against the same content
- User-generated content at volume (comments, orders, high-rate API writes)
- Hosting on Netlify or other serverless platforms (see section 13)
- Postgres, MySQL, MongoDB or any other database server, now or later

### Deferred, on purpose

| Feature | Target | Why it waits |
|---|---|---|
| Forms and submissions | 1.1 | Brings spam, email and privacy rules with it |
| Localization | 1.1 | The `locale` key is reserved now so files won't need restructuring |
| S3-compatible media storage | 1.1 | The storage interface ships in 1.0 with a local driver |
| Visual schema builder | 1.2 | YAML models are enough for developers |
| Plugin API | 1.2 | Publish it only after internal extension points settle |
| SSO, approval workflows, sharing content between sites | Later | Not needed to prove the product |

---

## 2. Decisions

| # | Decision | Reason | Cost we accept |
|---|---|---|---|
| D1 | Files are the default store, and the source of truth for any site that uses them | Portability, diffs, rollback, bulk edits | We must build relation integrity ourselves |
| D2 | All content access goes through a `ContentStore` interface with two drivers, files and SQLite | SQLite is small, simple and one file, and fast enough for most blogs and text-based sites | Every storage test runs twice |
| D3 | Queries run on a disposable SQLite index, for both drivers | Files can't be filtered, sorted or searched quickly, and one query path is easier to trust than two | Index and content can drift, so drift detection is required |
| D4 | A second SQLite file holds private data | Credentials and sessions must never enter Git | This file needs backups |
| D5 | Rich text is Markdown with components in MDC syntax, not JSON or MDX | Readable files, useful diffs, and a syntax Nuxt users and editors already know | Parsing and saving must be proven lossless (Milestone 0) |
| D6 | Drafts live outside Git | A public content repo must not leak unpublished work | Drafts need their own backup |
| D7 | REST and GraphQL are thin adapters over one service | Permissions and behavior can't diverge | GraphQL can't use shortcuts that skip the service |
| D8 | One server process | Makes file locking simple and correct | No horizontal scaling; put a CDN in front of public reads |
| D9 | A local Git repo is always present; a remote is optional | History works out of the box | Git must be installed on the server |
| D10 | Models are edited as files, never through the production admin | Schema changes get reviewed and deployed like code | Non-developers can't add fields |
| D11 | Component references in files are framework-neutral; Vue is the first renderer | One file can feed Vue, React, Svelte or Astro, and content outlives the frontend | No imports, expressions or bindings in content |
| D12 | Sites are the top level of everything, from the first milestone | Retrofitting them would touch every path, query and permission | A single-site project carries one extra folder |
| D13 | A SQLite row stores the same text a file would hold | One parser and one serializer, and switching stores is a copy, not a translation | SQLite's own column types go unused for content |
| D14 | SQLite is the only database, ever | It needs no server, so the promise holds | Sites that outgrow one server need another CMS |

---

## 3. Architecture

```
          Admin (Nuxt UI)      Any frontend       CLI
                |               |       |          |
                v               v       v          |
             REST /api/v1            /graphql      |
                \_______________________/          |
                            |                      |
                    ContentService  <--------------+
       (permissions, validation, query planning, publish checks)
              |                 |                 |
        ContentStore       IndexReader        PrivateStore
      (files or SQLite)    (index.db)         (private.db)
         |         |            ^
         |     content.db ------+  indexer
         |                      |
      content/ files -----------+  indexer + file watcher
         |
     Git queue ---> optional remote
```

**The central rule:** nothing reads or writes content except through `ContentService`. That includes the admin and the CLI.

### Repository layout

```
packages/
  core/        ContentService, stores, indexer, query planner. No Nuxt imports.
  markdown/    MDC: parse, serialize, round-trip tests. No framework imports.
  vue/         First renderer: maps component names to Vue components
  graphql/     Schema generation and resolvers
  cli/         init, dev, doctor, reindex, import, backup, restore
  preview/     Small helper for frontends that support live preview
apps/
  server/      Nuxt 4: admin UI, REST and GraphQL routes
  docs/        Documentation site
examples/
  nuxt-site/   Working frontend, used in end-to-end tests
docs/          This document, decisions and milestone reports
site/          The textcroft.com landing page, static files on Netlify
```

### Stack

| Part | Choice | Note |
|---|---|---|
| Runtime | Current Node LTS | Pin the exact version in the repo |
| Admin and HTTP | Nuxt 4, Nuxt UI 4 | Run as a long-lived Node server |
| Editor | Nuxt UI `UEditor`, built on TipTap | Accepts custom extensions and Markdown content |
| GraphQL | GraphQL Yoga | Production docs recommend GraphQL Armor limits |
| SQLite | `better-sqlite3`, behind a thin adapter | Revisit `node:sqlite` once it is marked stable |
| Search | SQLite FTS5 | No separate search service |
| YAML | A YAML 1.2 parser | Avoids `no` turning into `false` |
| Tests | Vitest, Playwright, axe-core | Plus manual screen reader testing |

TipTap's docs describe its Markdown extension as an early release with possible unsupported edge cases. Textcroft therefore owns its serializer in `packages/markdown`, and treats TipTap's extension as replaceable.

Parsing starts from `remark-mdc` (MIT), the parser behind Nuxt's MDC. In a trial of version 3.11.1 on December 23, 2026, component data survived a parse and save, and a second save changed nothing. The first save did reformat the file: properties were sorted alphabetically, slots were reordered, and table rules were shortened. So untouched parts of a file must be written back from the original text, not regenerated.

---

## 4. Content on disk

```
project/
  textcroft.config.ts
  sites/
    garden/
      site.yaml                      <- name, hostnames, storage, settings
      models/
        collections/articles.yaml
        singles/settings.yaml
        blocks/gallery.yaml
        components/seo.yaml
      content/                       <- its own Git repo, or part of the project's
        collections/articles/2026-budget.md
        singles/settings.yaml
        navigation/main.yaml
        media/2026/capitol.jpg.yaml  <- metadata: alt text, focal point, credit
      media/                         <- the binaries, outside Git by default
    office/
      ...
  data/                              <- never in Git
    private.db                       <- users, roles, tokens, for every site
    garden/
      drafts/
      index.db                       <- safe to delete
      content.db                     <- only if the site uses SQLite; not safe to delete
```

### Sites

A site is a separate publication: its own models, content, media, drafts, index, history and API. One install can hold any number of them. **Textcroft never counts sites, asks for a key or contacts a license server.** The limits are memory, disk and processor time.

- **Isolation:** each site has its own index file. An API token belongs to one site. Every call into `ContentService` names a site, and a query can't cross from one to another.
- **People:** one sign-in for the install, with roles granted per site. An editor sees only the sites they belong to.
- **Addresses:** `/sites/garden/api/v1/...` and `/sites/garden/graphql`, or a hostname listed in `site.yaml`. An install with one site can leave the prefix out, so the examples in section 9 omit it.
- **Failure:** an invalid model or a broken file affects its own site and no other.
- **Idle sites** release their memory and open again on the next request.
- **Not a hostile-tenant boundary.** Sites share one process, so one install suits sites run by people who trust each other. Customers who don't should get separate installs, which are free too.

`textcroft site add <name>` creates a site while the server is running.

### Files or SQLite

Flat files are the default and need no decision. SQLite is for people who would rather have a database and still want something small and simple: the content is one file, and it's fast enough for most blogs and text-based sites. Each site chooses in `site.yaml`:

```yaml
name: Garden
storage: files    # the default, or: sqlite
```

| | `files` (default) | `sqlite` |
|---|---|---|
| Content lives in | `content/`, one file for each entry | `data/<site>/content.db`, one row for each entry |
| Earlier versions | Git | A revisions table |
| Edit outside the CMS | Any text editor, script or `git pull` | Through the admin, API or CLI |
| Share through a Git remote | Yes | No |
| Suits | Most sites, and anything developers also edit | Blogs and text-based sites whose owners want one small file and no Git |

**The two behave the same everywhere else:** the editor, MDC components, checks, roles, drafts, REST and GraphQL. Models stay in files for both (D10), and so do media binaries.

- **A row holds the whole document**, front matter and Markdown, exactly as the file driver would write it, plus its ID, slug, collection and version hash. Nothing about a component or a field is stored differently.
- **`textcroft storage garden --to sqlite`** and **`--to files`** switch a site. The command copies, reads everything back, compares it, and only then changes `site.yaml`. The old store is kept until somebody deletes it.
- **History doesn't cross over in 1.0.** Current content and drafts do. Earlier versions stay readable in the store that was left behind.
- **`textcroft export`** writes any site out as files, so choosing SQLite never locks content in.

### A model

```yaml
# models/collections/articles.yaml
name: articles
label: Articles
titleField: title
slug: { from: title }
fields:
  title:    { type: text, required: true, max: 120 }
  date:     { type: date, required: true, index: true }
  summary:  { type: textarea, max: 300 }
  authors:  { type: relation, to: people, many: true, onDelete: restrict }
  hero:     { type: media, accept: [image] }
  seo:      { type: component, of: seo }
  body:     { type: prose, blocks: [pull-quote, gallery] }
```

### An entry

```markdown
---
id: 01JFT3Q8Z6W5M2K9X4R7B1C0DE
title: The 2026 Budget, Explained
date: 2026-12-23
authors:
  - 01JFT3QC1V8N6H2T5Y9P3S7KMA
hero: 01JFT3QF7D4G8J1L6W2X5Z9RBC
---

The budget has three parts, and only one of them is new.

::pull-quote
---
attribution: Budget office
---
Only one of them is new.
::

The rest of the story continues here.

::gallery
---
layout: grid
images:
  - media: 01JFT3QF7D4G8J1L6W2X5Z9RBC
    caption: The Capitol in winter
---
::
```

### Rules

- **IDs are permanent ULIDs.** Relations store IDs, never filenames, so renames don't break links.
- **The filename is the slug.**
- **Unknown components and unsupported Markdown are kept exactly as written.** The editor shows them as locked raw blocks.
- **Untouched blocks are written back byte for byte.** Only the block that was edited is regenerated.
- **If a file can't survive a parse and save unchanged in meaning, it opens in source mode** rather than the visual editor.
- **Field order and formatting are stable**, so a one-word edit gives a one-line diff.

### Components in Markdown

Any Markdown field can refer to components, using MDC ("Markdown Components") syntax:

| Written as | Meaning |
|---|---|
| `::callout` … `::` | A block component. The text inside is its default slot. |
| `:badge[New]{color="green"}` | An inline component |
| YAML between `---` lines | Properties, including lists and objects |
| `#title` on its own line | Starts a named slot |
| More colons on the outer component | Nesting |

**The file names a component. It never imports one.** Each frontend decides what `pull-quote` looks like. That keeps content independent of any framework, and it's the main reason not to use MDX, where a file imports components and can contain JavaScript.

- **A model file describes each component**: its properties, its slots and which are required. The editor builds its form from that, and publishing validates against it. Only modeled components can be inserted.
- **The CMS never runs component code.** It stores names and data. Component source lives in the frontend.
- **Vue-only parts of MDC are refused in 1.0:** `:prop` bindings, `{{ }}` expressions and `v-` directives. They would tie a file to Vue. Existing ones are kept as locked raw text.
- **The APIs return a neutral tree**: `{ type: "component", name, props, slots }`. Prose also comes as sanitized HTML.
- **A renderer is a small package.** `@textcroft/vue` takes that tree and a map of names to components, and ships in 1.0. React, Svelte and Astro renderers can follow, from this project or anyone else, with no change to the content or the server.
- **A name with no matching component** renders nothing, or a fallback the frontend supplies, and warns in development.
- **Live preview shows the real components**, because it loads the actual frontend. Inside the editor, a component is a labeled form.

---

## 5. Field types for 1.0

`text`, `textarea`, `prose`, `number`, `boolean`, `date`, `select`, `media`, `relation`, `component`, `blocks`, `link`

That is twelve. `prose` mixes text and components. In this document, a block is a component that stands on its own. `blocks` is a stack of blocks with no text between them. Email and URL are formats of `text`; datetime is an option on `date`; tags are a `select` that allows new values.

Each field type defines six things in one place: validation, file format, index columns, REST shape, GraphQL type and admin input.

---

## 6. Reading and writing

### Saving safely

1. Check permission and validate against the model.
2. Compare the version hash the client sent with the current one. If they differ, return a conflict and both versions. Never overwrite silently.
3. Take the lock for that entry.
4. Write to a temporary file in the same directory, flush it to disk, then rename it over the original.
5. Update the index in one transaction.
6. Record the Git commit and webhook jobs in `private.db`, so a crash can't lose them.
7. Release the lock and respond.

If the process dies between steps 4 and 5, the file is right and the index is stale. Startup compares hashes and repairs it. If it dies before step 6, startup finds the uncommitted file and queues the commit.

**In a SQLite site,** steps 3 to 5 become one transaction in `content.db`, which stores the new text and adds a revision, followed by the index update. There is no file to rename and no Git commit. The conflict check in step 2 is the same.

### Edits made outside the CMS

In a site that uses files, a watcher picks up changes from a text editor, script or `git pull`. Valid files are indexed. Invalid files are reported in the admin and by `textcroft doctor`, and the last good version keeps being served.

### Relations

References live inside the documents, so no database can enforce them. Each relation declares `onDelete`:

- `restrict` (default): block the delete and list what points to the entry
- `clear`: remove the reference from every entry that has it, in one Git commit

Deleting a file by hand can bypass this. `doctor` reports the dangling references and the APIs return null for them.

### Changing a model

An invalid model is rejected at load and the last good one stays active. Renaming or removing a field needs a migration file. `textcroft migrate --dry-run` shows every file that would change before anything is written.

---

## 7. Drafts, publishing and history

- **Draft:** a file in the site's `drafts/` folder, visible to every editor with access. Autosaved.
- **Publish:** runs checks, moves the content into `content/`, commits it.
- **Published with changes:** the public version keeps being served while the draft is edited.
- **Unpublish:** moves the entry back to drafts and commits the removal. **Earlier versions remain in Git history**, and the admin says so.
- **Scheduled publishing:** stored in `private.db`, run by the server, caught up after downtime.

Every commit carries an `Entry-Id` trailer, so history follows an entry through renames. Restoring an old version creates a new draft; it never rewrites history. In a SQLite site, publishing adds a row to the revisions table with the editor, time and full text, and the admin shows history the same way. Commits use the editor's display name and a no-reply address by default, so staff email addresses don't end up in a public repo.

### Working with a remote

This applies to sites that use files. Pushes run in a queue and retry. If the remote has moved, Textcroft rebases. If two changes touch the same file, it stops syncing, alerts an administrator and keeps serving local content. It never resolves a content conflict by guessing.

---

## 8. Publish-time accessibility checks

| Check | Default |
|---|---|
| Image with no alt text and not marked decorative | Block |
| Skipped heading level | Block |
| Table without a header row | Block |
| Link text such as "click here" or a bare URL | Warn |
| Alt text that looks like a filename | Warn |
| Link to a PDF or Office file with no format in the link text | Warn |

Each project can set a check to block, warn or off. An override asks for a reason and is logged. The admin states clearly that these checks catch common problems and do not certify compliance.

The checks run in `ContentService`, so publishing through an API or the CLI can't skip them.

---

## 9. APIs

Both APIs ship in 1.0 and support reading and writing. Each request is translated into the same internal query or command, then run by `ContentService`.

### REST

```
GET    /api/v1/articles?filters[date][$gte]=2026-01-01&sort=-date&populate=authors&page=1&pageSize=20
GET    /api/v1/articles/{id}
GET    /api/v1/articles/by-slug/{slug}
POST   /api/v1/articles
PATCH  /api/v1/articles/{id}            If-Match: "{version}"
POST   /api/v1/articles/{id}/publish
DELETE /api/v1/articles/{id}
GET    /api/v1/openapi.json
```

The filter style will feel familiar to Strapi users, but this is not a drop-in replacement.

### GraphQL

```graphql
query {
  articles(filter: { date: { gte: "2026-01-01" } }, sort: [DATE_DESC], page: 1, pageSize: 20) {
    total
    items {
      id
      title
      authors { name }
      body {
        markdown
        nodes {
          __typename
          ... on ProseNode { html }
          ... on GalleryBlock { layout images { caption media { url alt } } }
        }
      }
    }
  }
}
```

- The schema is generated from the models, cached by a hash of those models and rebuilt only when they change. It is not rebuilt per request.
- Each modeled component becomes a type, and a prose field returns a list of a union type. Frontends get typed properties. Slots come back as nested nodes.
- Relations are loaded in batches so a list of 20 articles doesn't trigger 20 author lookups.
- Model names that would create duplicate or invalid GraphQL names fail when the model loads, not when a query runs.

### Rules for both

- Default access is none. Public read is turned on per collection.
- Draft content needs a token with draft access.
- A related entry the caller may not see is returned as null or left out, never as an error that reveals it exists.
- Page size is capped at 100 and relation depth at 3 by default.
- GraphQL also has limits on cost, depth, aliases, directives and tokens. Introspection and the query explorer require sign-in in production by default.
- Responses carry ETags. Webhooks fire on publish, unpublish and delete, signed and retried.
- **A shared contract test suite runs every scenario through both APIs and compares the results.**

---

## 10. Admin

Sign-in, dashboard, entry lists with filters and saved views, entry editor, media library, navigation tree, history with side-by-side comparison, users and roles, tokens, webhooks, and a health page showing index, Git and backup status.

### Editor

- Slash menu and toolbar for inserting blocks; each block opens a form generated from its model
- Every drag action has a keyboard alternative, such as Move up and Move down
- Autosave, unsaved-change warnings and conflict comparison
- Paste from Word cleaned to supported formatting
- Source mode for developers

### Live preview

The draft is autosaved, then the admin tells an embedded frontend to refetch it with a short-lived token limited to that entry. Any frontend can support this with the `preview` helper. Allowed preview addresses are listed in config.

---

## 11. Security

| Area | Approach |
|---|---|
| Passwords | Argon2id, breach-list check, rate-limited sign-in |
| Two-factor | TOTP with recovery codes; can be required per role |
| Sessions | HttpOnly, Secure, SameSite cookies; CSRF protection; revoked on password change |
| API tokens | Scoped by collection and action, stored hashed, shown once, optional expiry |
| Roles | Administrator, Editor, Author, plus custom roles; per collection and action |
| File paths | Built only from validated slugs and IDs; resolved path must stay inside the project |
| Uploads | Type checked from contents, size limited, served with safe headers; SVG sanitized or refused |
| Rendered HTML | Sanitized on the server; raw HTML in Markdown is off by default |
| Git | Called with argument arrays, never a shell string |
| Webhooks | Private network addresses blocked by default |
| Audit log | Sign-ins, publishes, deletes, permission changes and check overrides |

Each release candidate gets a red-team and blue-team pass, recorded in `SECURITY-AUDIT.md`. An LLM-run audit is useful but is not an independent penetration test, and the docs must not imply that it is.

---

## 12. What "production grade" means here

1.0 ships when all of these pass. The numbers are targets to measure, not results.

| Gate | Target |
|---|---|
| Lossless editing | 100% of the round-trip corpus, plus 100,000 generated documents, keep their meaning; a second save changes no bytes |
| Crash safety | 1,000 forced kills during writes: no corrupt files, no lost acknowledged saves |
| Storage parity | The contract, crash and round-trip suites pass on both drivers; a site converted to SQLite and back gives byte-identical files |
| Rebuild | Deleting `index.db` and rebuilding gives identical API results |
| API parity | All contract scenarios match across REST and GraphQL |
| Scale | 10,000 entries in one site, on a 2 vCPU, 4 GB server |
| Many sites | 50 sites of 500 entries each on the same server, within the read-speed target while one site rebuilds |
| Site isolation | No token, role, query or preview link for one site returns anything from another |
| Read speed | p95 under 100 ms for a 20-item list with one relation |
| Rebuild speed | Under 60 seconds for 10,000 entries, while reads continue |
| Accessibility | No axe violations; core tasks completed with NVDA, VoiceOver and keyboard only |
| Security | No open critical or high findings |
| Recovery | Restore from backup onto a clean server, following only the docs |
| Upgrades | Automated upgrade test from every earlier public release since beta |
| Real use | At least two real sites running on it for 60 days |

Commercial quality also covers what sits around the code: installation in under ten minutes, documentation written for editors as well as developers, readable error messages, a changelog, semantic versioning and a security contact.

---

## 13. Running it

- **CMS server:** a DigitalOcean droplet or any host with a persistent disk. Nginx in front, one Node process, systemd or Docker.
- **Frontend:** anywhere, including Netlify. Static sites can rebuild from a publish webhook.
- **Netlify can't host the CMS itself.** It has no persistent disk or long-running process.

**Back up** `sites/`, `data/private.db` and each site's `drafts/`. Those drafts sit beside `content.db`, which must be backed up for any site that uses SQLite. The `index.db` files can be left out. A Git remote covers only published content and media metadata, so it is not a full backup. `textcroft backup` produces one archive, for one site or the whole install, with a consistent copy of every live SQLite file.

---

## 14. Milestones

Each ends at a gate. Don't start the next until the gate passes.

| # | Deliverable | Gate |
|---|---|---|
| **M0** | MDC parser, serializer, Vue renderer and a bare editor page | Prose, pull quote, gallery and an inline badge survive save and reopen, and render as Vue components; round-trip suite passes |
| **M1** | Core: sites, models, file store, index, relations, `doctor`, CLI | Crash test and rebuild test pass; the storage tests also run against a small in-memory driver, to keep the interface honest |
| **M2** | REST and GraphQL, reading and writing, with tokens; the neutral content tree | Contract suite passes on both |
| **M3** | Admin: sign-in, roles, lists, entry forms, media | A non-developer creates and publishes an entry unaided |
| **M4** | Full editor, drafts, history, live preview, scheduling | Two people editing one entry never lose work |
| **M5** | SQLite storage, accessibility checks, Git remote sync, webhooks, backup | Storage parity and the restore drill pass |
| **M6** | Strapi 5 importer and example Nuxt site | A real Strapi project imports with a report of anything skipped |
| **M7** | Beta, audits, documentation, 60 days of real use | Every gate in section 12 |

**If M0 fails,** stop and choose again: store prose as JSON, or narrow what the visual editor allows. Don't build an admin on a format that loses content.

---

## 15. Risks

| Risk | Response |
|---|---|
| The editor damages someone's content | M0 comes first; raw blocks; source mode; Git history |
| Scope outgrows one maintainer | Twelve field types, a second driver that stores the same text, deferral list above |
| GraphQL doubles the API work | One service, generated schema, shared contract tests |
| MDC syntax or its parser changes | Our own serializer, a pinned parser version, and a written description of the subset we support |
| The two stores drift apart in behavior | One contract suite for both, and no feature that works on only one unless the table in section 4 says so |
| Content and index disagree | Hash checks at startup, watcher, `doctor`, disposable index |
| Media fills the server disk | Usage on the health page, quotas, S3 driver in 1.1 |
| One busy site slows the others | Per-site indexes, request limits, a usage view per site; separate installs when it matters |
| Security upkeep after release | Few dependencies, automated updates, published support policy |
| Too close to Statamic or Strapi | Clean-room rules below |

### Clean-room rules

This is an independent implementation, written from this document. It is not a formal two-team clean room, where one group studies the original and a separate group that has never seen it writes the code. The author has used both products, and AI models may have seen public source code in training. The rules below, dated design documents and a clean commit history are the evidence that the work is original.

- Don't read, port or translate Statamic source. Its license requires written consent to redistribute modified versions or reuse components.
- Don't use Strapi code from its `ee/` folders, which are commercially licensed.
- Work from public documentation and observed behavior, at the level of ideas.
- Don't use their product or feature names, interface text, icons or visual design.
- Record the origin of any borrowed code in `NOTICE.md`.
- Run a code-similarity check against Statamic and Strapi's `ee/` code before 1.0, done by someone who isn't writing Textcroft.

This is an engineering policy, not legal advice.

---

## 16. Open questions

1. Trademark clearance for "Textcroft" before the first release is announced. npm forbids reserving names, so the npm organization and packages are created when there is working code to publish, starting with `@textcroft/markdown` after M0.
2. Is this shared as is, or supported? The answer sets the support policy and how many versions get security fixes.
3. Should media binaries be in Git for small sites? The current default is no.
4. Which two real sites will be the pilots?
