# Wiki Schema

This is the schema for this personal wiki. The LLM owns the `wiki/` layer entirely — creating pages, updating them, maintaining cross-references, and keeping everything consistent. The user curates sources and asks questions.

## Directory layout

```
wiki/
├─ SCHEMA.md    <- this file (schema)
├─ raw/         <- source documents (read-only, never modify)
│  └─ <area>/   <- one subdirectory per input area (discover with: ls raw/)
├─ wiki/        <- LLM-maintained wiki
   ├─ index.md  <- master catalog (update on every change)
   ├─ overview.md <- high-level synthesis of everything
   └─ <area>/   <- one subdirectory per wiki area (discover with: ls wiki/)
```

**Areas are open-ended.** Do not assume a fixed list. At the start of any operation, run `ls raw/` and `ls wiki/` to discover what areas currently exist. New areas are created by simply making a new subdirectory — no schema change required.

Two special files always exist at the wiki root level: `wiki/index.md` and `wiki/overview.md`. Everything else is in area subdirectories.

`raw/clippings/` is the conventional home for web articles fetched by URL.

## Page frontmatter

Every wiki page must have YAML frontmatter:

```yaml
---
type: source|concept|entity|project|investment|note|query
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [raw/path/to/source.md]    # for source pages; for others, list sources that inform this page
---
```

Use `tags` consistently. Common tags:
- `finance`, `startup`, `technology`, `health`, `psychology`, `investing`
- Entity types: `person`, `company`, `fund`, `market`, `sector`
- Status: `active`, `archived`, `speculative`, `confirmed`

## Page types and conventions

### Source pages (`wiki/sources/`)
Filename: `YYYYMMDD-<area>-<slug>.md` — date ingested, raw area (e.g. `clippings`, `investments`, `recipes`), then slug from title.

Required sections:
- **Summary** — 2–4 sentence summary of what the source says
- **Key points** — bulleted takeaways
- **Connections** — links to related wiki pages this source informs or updates
- **Raw source** — link back to the raw file

### Concept pages (`wiki/concepts/`)
Filename: the concept name, e.g. `network-effects.md`, `dollar-cost-averaging.md`

Required sections:
- **Definition** — concise definition
- **How it works** — mechanism, not just label
- **Examples** — at least one concrete example from the sources
- **Related concepts** — links
- **Sources** — what informed this page

### Entity pages (`wiki/entities/`)
Filename: entity name, e.g. `sequoia-capital.md`, `sam-altman.md`

Required sections (as applicable):
- **About** — who/what they are
- **Relevance** — why they appear in the wiki
- **Key facts** — important data points
- **Relationships** — links to related entities and projects
- **Sources** — what informed this page

### Incubator pages (`wiki/incubator/`)
Active and in-progress projects. Each lives in its own subdirectory: `wiki/incubator/<name>/`. The main file is always `index.md`.

`index.md` required sections:
- **Idea summary** — one paragraph pitch
- **Problem** — what problem it solves
- **Market** — who would pay, how big
- **Differentiation** — why this, why now
- **Open questions** — unresolved issues
- **Status** — `idea | exploring | validating | building | paused | killed`
- **Related** — links to concepts, entities, investments that inform this
- **Sources** — research and notes that inform this

### Archive pages (`wiki/archive/`)
Finished projects. Same subdirectory structure as incubator.

To archive: `git mv wiki/incubator/<name> wiki/archive/<name>`, then add **Outcome** section.

### Note pages (`wiki/notes/`)
Filename: slug from title, e.g. `thoughts-on-compounding.md`

Free-form, but must have frontmatter and link to related pages. Zettelkasten atoms — one idea per note, densely cross-referenced.

### Query pages (`wiki/queries/`)
Filename: slug from question, e.g. `which-markets-benefit-from-ai.md`

Required sections:
- **Question** — the original question
- **Answer** — the synthesized answer with citations to wiki pages
- **Caveats** — what's uncertain
- **Date** — when this was answered

## index.md format

`wiki/index.md` is a catalog updated on every change. Structure:

```markdown
# Wiki Index

_Last updated: YYYY-MM-DD. N pages total._

## <Area> (N)
- [Title](<area>/filename.md) — one-line summary or description
```

## Cross-referencing rules

1. When you create or update a page, update **all related pages** that should link to it.
2. Every page should have at least one inbound link (except very new pages).
3. Use relative markdown links: `[Network effects](../concepts/network-effects.md)`
4. When a new source contradicts an existing page, **note the contradiction explicitly** with a dated bullet.
5. Update `overview.md` when something materially changes the big picture.

## Conventions

- Dates: always ISO 8601 (`YYYY-MM-DD`)
- Filenames: lowercase, hyphens, no spaces (`my-page-title.md`)
- No orphan pages: always link new pages from at least one existing page
- Update `updated:` frontmatter whenever you change a page
- **Git commits:** after every major update, run `git add -A && git commit -m "<type>: <description>"`. Types: `ingest`, `query`, `note`, `lint`, `update`
