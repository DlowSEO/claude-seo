# Claude SEO Assistant

<p align="center">
  <img src="assets/seo-hero.svg" width="1200" height="420" alt="Three agents run an SEO audit, fixing noindex, 404 errors, toxic links, slow pages, thin content, missing schema, duplicate titles and low authority while the site climbs in Google." />
</p>

A simplified SEO toolkit for Claude Code. An improved fork of [claude-seo](https://github.com/AgriciDaniel/claude-seo) by Daniel Agrici.
Same analysis depth, fewer extra features.

**8 commands. 8 skills. 8 agents. Zero bundled extensions.**

The original grew to 25 sub-skills, 18 agents and 30+ commands, which made it hard to find your way around.
This build collapses overlapping skills into single entry points and cuts the
long tail, without losing the core analysis content (merged skills keep
their source material as internal modules).

## Install

```bash
git clone --depth 1 https://github.com/DlowSEO/claude-seo.git
bash claude-seo/install.sh
```

Requires Python 3.10+, Git, and Claude Code. Run `/seo setup` inside Claude Code
to create or repair the Python runtime and Chromium.

## Commands

| Command | What it does |
|---|---|
| `/seo audit <url>` | Full site audit: crawl, parallel specialists, health score, action plan |
| `/seo analyse <url>` | Page + technical analysis (`--focus technical\|schema\|sitemap\|images\|hreflang`) |
| `/seo content <url>` | E-E-A-T content analysis; `content brief <topic>` for briefs |
| `/seo local <url>` | Local SEO: GBP, NAP, citations, reviews, geo-grid |
| `/seo geo <url>` | AI Overviews / ChatGPT / Perplexity readiness |
| `/seo backlinks <url>` | Backlink profile via free APIs |
| `/seo strategy [mode]` | Planning: plan, cluster, programmatic, competitor-pages, ecommerce |
| `/seo google [cmd]` | GSC, PageSpeed Insights, CrUX, GA4, Indexing APIs |

## Audits

- **Snapshot or Full.** `--mode snapshot` crawls up to 50 pages and reports the
  top findings in a report of 10 pages or fewer. `--mode full` crawls up to 500
  pages and reports everything. Both run the same specialists.
- **Evidence for every finding.** Each finding cites the URL, quoted value or
  measured number behind it.
- **Compare with the last audit.** A repeat audit of the same site offers to show
  what has changed: score and category movement, resolved, new and still-open
  issues, and Google updates that rolled out in between. A first audit can
  compare against an earlier PDF report. Use `--compare latest|none|<pdf or folder>`.
- **Google update log.** Refreshed from Google's Search Status Dashboard, so
  comparisons and reports name the updates that may explain a change.
- **Progress as it runs.** The audit shows its stages as a task list, with an
  optional progress bar in the Claude Code status line (offered during `/seo setup`).

See [CHANGELOG.md](CHANGELOG.md) for the full list of changes.

## What changed vs claude-seo v2.x

**Merged:** page, technical, schema, sitemap, images, hreflang → `analyse` ·
content-brief → `content` · maps → `local` · plan, cluster, programmatic,
competitor-pages, ecommerce → `strategy`

**Cut:** flow, sxo, drift, image-gen, and all bundled extensions. The
extension mechanism remains; nothing installs by default. These features
live on in the [original repo](https://github.com/AgriciDaniel/claude-seo).

**Added:** Snapshot and Full audit modes, the evidence standard, audit
comparison, the live Google update log and audit progress.

MIT licensed, like the original.
