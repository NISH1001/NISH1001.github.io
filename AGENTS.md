# AGENTS.md

Guide for any coding agent (Claude Code or otherwise) working in this repo. It covers how the
site is built, where content comes from, and the recipes for the requests that come up most.

## What this is

"Bits and Paradoxes", a personal digital garden at <https://nishparadox.com>. It is a Jekyll site
with three kinds of content and a knowledge graph that links them.

| Kind | Lives in | URL | Notes |
|---|---|---|---|
| Notes | `_notes/*.md` | `/notes/<filename>` | Book notes, article notes, short references |
| Writing | `_posts/*.markdown` | `/writing/<title>/` | Essays, programming posts, podcast, newsletter |
| Research | `_posts/research/*.markdown` | `/research/<title>/` | Long papers with inline figures and scripts |

Research posts are ordinary posts in a subfolder, so the feed, tags page and graph all see them.

## Run, build, verify

```bash
bundle install                 # first time
make serve                     # build, then serve with live reload at localhost:4000
bundle exec jekyll build       # build only, output in _site/
```

After any change, run `bundle exec jekyll build` and check the built page in `_site/`. For visual
changes, serve `_site/` on a local port and take a headless Chrome screenshot; do not claim a
visual change works from the source alone.

## Git and deploy

- The only branch is `main`. Every push to `main` deploys the live site through
  `.github/workflows/jekyll.yml` (GitHub Pages, workflow build). There is no staging.
- Commit and push only when asked. A push is a publish.
- Do not add a `Co-Authored-By` or other AI attribution line to commit messages.
- Old branches are kept only as tags: `archive/master`, `archive/add-writing`, `archive/blog-minima`.

## Map of the repo

- `_layouts/post.html`: the single layout for everything. It branches on `page.permalink` and
  `page.content-type` (home, notes index, note, post, static, tags).
- `_includes/Content.html`: renders page content, then turns `[[Wiki Links]]` and `#hashtags`
  in prose into links, client-side.
- `_includes/Backlinks.html`: the "Backlinks" list on notes and posts. One list, both directions.
- `_includes/Graph.html`: the home page knowledge graph (D3), with the "Show tags" toggle.
- `_includes/MiniGraph.html`: the per-page "Connected pages" graph.
- `_includes/Feed.html`: Recent Notes / Writing / Research lists and the index-page lists.
- `_plugins/graph_generator.rb`: writes `/assets/js/graph-data.json` (nodes with tags, links).
- `assets/css/style.css`: the one site stylesheet. Graph styles are in here too.
- `_data/tag_aliases.yml`: tag synonyms (for example `caffeine: coffee`).
- `pages/`: home (`index.md`), section indexes, about, tags, search.
- `scripts/logseq2jekyll.py`: Logseq page to Jekyll note or post.

## Sources outside this repo

### Logseq vault

- Root: `~/Dropbox/kb/logseq-nishparadox`, pages in `pages/`, journals in `journals/`, images in `assets/`.
- It is its own git repo. Changes there are separate from this repo and are not committed from here.
- Page filenames encode the title: `Book%2FThe Untethered Soul%3A The Journey Beyond Yourself.md`
  is the page `Book/The Untethered Soul: The Journey Beyond Yourself`. Older pages use
  `Book-Title.md` with a `title:` header.
- Book pages carry `tags::`, `author::`, `started-on::`, `completed-on::` properties, then
  top-level blocks such as `- Thoughts`, `- Highlights` (or `- Notes`).

### Smriti "smarans" (audiobook snips)

- "smriti", "smarans" or "snips" means the export of the Smriti Android app, synced by the Google
  Drive desktop client to
  `~/Library/CloudStorage/GoogleDrive-*/My Drive/nishparadox/smriti/smarans/<device>.jsonl`.
- This is the personal Drive on local disk. A Google Drive connector, if one is attached to the
  session, is a different (work) account and does not contain this folder.
- One JSON object per line, newest first. Useful fields: `createdAt` (epoch ms), `text` (a ~15 s
  Whisper transcript), `metadata.title` (book title), `metadata.artist` (author, sometimes empty).
- Filter by `metadata.title`, then sort oldest first to get reading order.

### Reading from Dropbox and Drive

Both folders are cloud-synced and a read can stall. Copy the file to a scratch directory first and
work on the copy, and give shell commands a short timeout so a stalled read does not hang the session.

## Recipes

### "Check smarans for book X"

1. Copy the `.jsonl` to scratch, count snips per `metadata.title`, and report the match with its
   date range and snip count.
2. Look for the book's page in the Logseq `pages/` folder and say whether it already has notes.

### "Put the snips on the Logseq book page"

Add them under a `- Highlights` block (use the block name the page already has, if any), one
tab-indented bullet per snip, oldest first.

Snips are recorded on the go (often during a commute), so expect capture artifacts: a snip that
starts or stops mid-sentence or mid-word, Whisper mis-hearings, and garbled starts and tails. The
aim is the sentence as it appears in the book, not a rewrite. Cleanup rules:

- Fix only cut-offs, discontinuities, mis-hearings and grammar. Do not rephrase.
- **Truncation.** Leading `...` when a snip starts mid-sentence, trailing `...` when it is cut off.
  Try to complete a word or sentence cut off midway with the book's own wording, and put every
  word that was not in the audio in `[square brackets]`, including half-words (`Alber[t Camus]`,
  `[self-]esteem`). When the book's wording cannot be recalled or found, leave the `...` rather
  than guess.
- **Mis-hearings.** Silently fix clear mis-hearings of names, terms and homophones (`warm` to
  `worm`, `Tilick` to `Tillich`, `raised` to `razed`), and well-known quotations (a poem, a
  definition) to their real wording. Leave uncertain words as heard.
- **Garbled starts and tails.** Drop Whisper's repeated phrases, nonsense fragments and
  hallucinated endings; end the snip with `...` at the last sound words.
- **Overlapping snips.** Consecutive snips often repeat a few words. Keep one bullet per snip and
  do not merge them.
- **Narration artifacts.** Drop the audiobook outro ("This concludes ...") and a section heading
  that is only a cut-off fragment at the end of a snip. Keep a heading that leads into the text
  that follows.
- **Punctuation.** Restore quotation marks, question marks and the commas of a list where the
  transcript lost them.
- There is usually no copy of the book text to check against, and web search rarely finds exact
  passages. In the reply, list the completions and corrections that were uncertain, with what was
  heard, so they can be checked against the book.

### "Add the book notes to the site"

Create `_notes/<short-slug>.md` by hand or with `scripts/logseq2jekyll.py`, then make it match
the existing book notes (`_notes/universe-in-a-box.md` is a good template):

```yaml
---
title: "The Untethered Soul"
description: "One sentence on what the note covers."
permalink: /notes/untethered-soul
tags: [book, psychology, mindfulness]
author: "Michael A. Singer"
started_on: "December 10th, 2026"
completed_on: "December 16th, 2026"
---
```

- Short title, short filename and a short `permalink` that match each other.
- `## My Thoughts` first, then `## Notes` with the highlights as a flat bullet list.
- Use headings and paragraphs, not the raw Logseq bullet outline.
- Drop workflow tags such as `COMPLETED`.
- Escape `|` in prose as `\|`, or kramdown reads the line as a table.
- Reading-derived pieces go in `_notes/` by default, even essay-like ones; a standalone essay that
  only uses the book as a springboard can be a writing post. Ask if it is unclear.

### "Write a new post"

`_posts/YYYY-MM-DD-slug.markdown` with `layout: post`, `title`, `date`, `categories: writing`,
`tags`, and optionally `subtitle`. Research papers go in `_posts/research/`.

### "Link these pages" or "what did we forget to link?"

- Link to a published page with a normal markdown link to its URL:
  `[Vipassana Re-treat](/writing/vipassana-retreat/)`.
- A reference with no published page stays as a literal `[[Wiki Link]]`, or use an external link
  (Wikipedia) when that is more useful.
- To audit, compare `_site/assets/js/graph-data.json` against the sources: look for old absolute
  URLs (`nish1001.github.io/...`, `nishanpantha.com.np/...`), `[[...]]` that match a published
  title, and sibling pages that never mention each other.

### "Give me this as a Goodreads review"

Goodreads accepts `<a href>` tags. Rewrite the note's thoughts with absolute `https://nishparadox.com/...`
links, check each URL responds, and copy the text to the clipboard with `pbcopy`.

## How linking works

- **Graph edges** come from `_plugins/graph_generator.rb`: a markdown link to an internal URL, or
  a `[[Title]]` that exactly matches a published title.
- **Backlinks** list every page connected in either direction. A connection is a link to the
  page's URL (markdown or HTML, with or without a trailing slash) or a `[Title]` mention.
- **Mini graph** shows the page and its direct neighbours with arrowheads for direction, plus the
  page's tags that at least one other page shares ("Hide tags" turns them off). It stays hidden
  when neighbours and shared tags together number fewer than two.
- **Tags** have no pages of their own; `/tags/` has one section per tag. In the home graph, a tag
  appears only when two or more pages share it.

So one ordinary markdown link is enough to connect two pages everywhere.

## Things that bite

- **Inline `<style>` and `<script>` inside page content.** The hashtag script now skips them, but
  keep site-wide CSS in `assets/css/style.css` rather than in includes.
- **Liquid in backlinks runs at build time over every page.** Other pages' `content` may be raw
  markdown or rendered HTML depending on build order, so matching must handle both.
- **A push deploys.** Build locally first.
- **Logseq vault and this repo are two repos.** Say which one a change landed in.
