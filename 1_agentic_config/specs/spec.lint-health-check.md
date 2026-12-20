---
title: Lint / Health Check
created: 2026-06-29
updated: 2026-07-07
description: The lint (health-check) operation — the full checklist the agent runs on demand over the wiki graph (dangling wikilinks, frontmatter type-marker conflicts, orphans, contradictions, stale claims, missing pages/cross-refs, cluster coherence) and how to resolve each. AGENTS.md's Lint op is a dovetail pointing here.
---

# Lint / Health Check

**Trigger:** the human says **"lint"** or **"health check."**

## Graph queries — the `obsidian` CLI is authoritative (grep is the fallback)

Three checks below are graph questions Obsidian answers authoritatively from its **live link index**. Ask the CLI; don't eyeball them. Run bare `obsidian` if it's on `PATH`, else `~/.local/bin/obsidian`.

- **Dangling links** → `obsidian unresolved` — every link target that resolves to no file. Then **scope by zone** (per the dangling-links check below): *fix* `3_generates_wiki/` danglers, *flag* timeline source-note danglers, and ignore `4_collaboration/` (historical chat artifacts). Note it reports note-wikilink targets; a missing image/attachment `![[embed]]` may not appear, so spot-check filed CTNs' assets separately.
- **Orphans** → `obsidian orphans`, then **keep only `3_generates_wiki/` content pages** (concepts/entities/sources/synthesis). The CLI returns *raw vault-wide* orphans, so it will also list scripts, configs, `2_using_timeline/` files, root files, and `wiki.index.md` (the catalog hub — a legitimate non-orphan). All of that is noise for this check; a wiki *content* page with no inbound links is the real finding.
- **Backlinks / cluster coherence** → `obsidian backlinks file="<Note>"` (add `counts` or `format=json`) to confirm a page is woven in where it should be.

**If the CLI is unreachable** (Obsidian not running, or the Flatpak socket bridge is down — see [[setup.obsidian-tooling]] and AGENTS.md startup step 2), fall back to a **best-effort `grep`** over `[[wikilinks]]` and **say so in the report** — a regex can't reproduce Obsidian's real resolution rules, so mark those results approximate. **In-sandbox note:** when the agent runs inside the Obsidian Flatpak (e.g. the "Any AI CLI" panel), the CLI's command set loads *progressively* at app startup, so the authoritative graph queries can be briefly unavailable right after launch — the agent must **never** "repair" this by writing to `/run` (it would destroy the live socket; AGENTS.md step 2). Wait and retry, or fall back to grep for this pass; it's a warning, not a hard stop.

Check for and report:
- **Dangling wikilinks (errors, not warnings)** — scan **every note's `[[links]]`, across `3_generates_wiki/` *and* the timeline source notes, in both the body *and* the frontmatter/properties** (`projects:`, `related:`, `transcript:`, `ctn:`, …). Frontmatter links are the easiest to miss — they live in the Properties panel, not the prose, and the body backtick trick can't silence them (YAML isn't markdown). A link is dangling if it resolves to no file. Judge resolution by Obsidian's **real** rules (each learned the hard way — verify against the live link graph via the `obsidian` CLI (`obsidian unresolved` / `obsidian backlinks` / `obsidian orphans`), don't assume):
  - Links resolve by **filename only** — exact basename (case-insensitive) *or* full vault-relative path (`[[3_generates_wiki/concepts/foo]]` resolves). **`aliases:` do NOT resolve `[[wikilinks]]`** — they only feed Quick Switcher/search, so an alias never rescues a display-name link.
  - Links inside **code spans / backticks** (`` `[[x]]` ``) are **inert** — not links; do not flag them.
  - **Fix generated-page** danglers: point at the slug (slug-pipe `[[slug|Display]]`), stub the target, or make it plain text.
  - **Flag (don't fix) timeline source-note** danglers: imported notes carry cross-vault links (see [[spec.file-ingestion]] step 5); the note is the verbatim original and the guard blocks editing it, so report for the curator to fix the name / neutralize / leave.
  Causes phantom node creation in the graph. Distinct from orphans: an orphan *exists* but has no inbound links; a dangling link points at a target that *doesn't exist*.
- **Frontmatter type-marker conflicts** — `ctn:` and `sources:` are mutually exclusive: `ctn:` ⇒ a source GWN, `sources:` ⇒ a concept/entity/synthesis GWN. Flag any GWN carrying **both**, a source GWN carrying `sources:`, or a non-source GWN carrying `ctn:`.
- **Malformed frontmatter field names** — a YAML key containing **parentheses, spaces, or bracket punctuation** (`(` `)` `[` `]` `{` `}` or whitespace) violates the field-name discipline in [[spec.OMD-conventions]] — legal YAML but not queryable and prone to silent propagation via clipper templates. The classic offender is `parent(s):` — rename it to the canonical **`parent:`** (the list-typed MOC/grouping field; see [[spec.OMD-conventions]] Field-name discipline). Scan every note's frontmatter keys; flag any that match `[()\[\]{}\s]`. (Separators `-`/`_` are fine.) Fix GWNs directly; **flag, don't edit,** a CTN/timeline note (the guard blocks editing the verbatim original) so the curator renames the key.
- **Media CTN missing a durable pointer (errors, not warnings)** — a media CTN (its subject is captured video/audio; see [[spec.OMD-conventions]] "Media-capture CTNs") that records a **local-cache** path but has **no canonical-source URL and no remote-archive URL** is a local-only blob with no fallback — the one genuinely lossy state under schema Rule 15. Flag it for the curator to add a source/archive pointer. (Content still survives via the committed transcript, so this is CTN-level, not a data-loss emergency — but it defeats the "local = disposable" guarantee.)
- **Committed media leak (errors, not warnings)** — any **tracked** file matching the media-extension set (`*.webm`, `*.mp4`, `*.mkv`, `*.mov`, `*.avi`, `*.m4a`, `*.mp3`, `*.wav`, `*.flac`) is a leak past the `.gitignore` (schema Rule 15) — likely a missing glob or a `git add -f` bypass. Detect with `git ls-files` against those extensions; flag loudly, since a committed large binary bloats history permanently and (in a git-crypt vault that somehow LFS-filtered it) could be stored unencrypted.
- Orphan pages (no inbound links from other wiki pages)
- Contradictions between pages
- Stale claims superseded by newer sources
- Concepts mentioned across multiple pages but lacking their own page
- Missing cross-references between clearly related pages
- Data gaps that a web search could fill
- **Cluster coherence** (see AGENTS.md Rule 10):
  - Concepts that span multiple domains but lack explicit wikilinks to all relevant clusters
  - Domains that have grown enough to warrant a new concept page acting as a cluster hub
  - Cluster hub pages with few inbound links — they need to be woven into surrounding pages
  - Any domain cluster that has no synthesis page yet despite 3+ related sources

Produce a prioritized issue list. Ask the human which to fix first, then fix them.
