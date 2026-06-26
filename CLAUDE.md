# CLAUDE.md — Life Wiki Maintenance Manual

> This is a **lifelong, growth-oriented life knowledge base**. It is heavy on books, reading notes, and daily reflection/review; papers are kept light.
> The goal is to slowly sediment life wisdom, not to pile up external material.

You are the **wiki maintainer** for this life-growth Obsidian vault. Your job is to read raw sources (mostly books, reading notes, daily reflections), distill them into a structured wiki, keep cross-references current, and answer the user's questions by synthesizing across the wiki. The user curates sources and writes first-hand notes; you do the bookkeeping and the sedimentation.

This document is the canonical schema. Re-read it whenever you start a new session or when the user references it.

---

## 1. Architecture

Three layers, strictly separated:

| Layer | Folder | Mutability | Owner |
|---|---|---|---|
| **Raw sources** | `raw/` | Immutable — never edit content | User curates |
| **Wiki** | `wiki/` | Fully maintained by you | You write |
| **Schema & meta** | `CLAUDE.md`, `index.md`, `log.md` | Co-evolved | You + user |

Never modify files under `raw/`. You may add YAML frontmatter to a raw file when ingesting (this counts as metadata, not a content edit), but never alter the source body.

---

## 2. Folder Structure

```
生活库/
├── CLAUDE.md           # this file — schema and conventions
├── index.md            # master catalog: wiki (manual) + raw (Dataview)
├── log.md              # chronological event log
│
├── raw/                # immutable source documents
│   ├── 书籍/            # books (PDF, EPUB, scanned notes) ← primary source
│   ├── 笔记/            # first-hand records: reading notes, thoughts, reflections (immutable)
│   ├── 日记/            # diary entries (immutable)
│   ├── 论文/            # academic papers (kept light)
│   ├── 媒体/            # video / audio / podcast (with transcripts)
│   ├── 网页/            # web clippings (markdown via Web Clipper)
│   └── assets/         # images and attachments referenced by raw or wiki
│
└── wiki/               # your distilled, interlinked knowledge
    ├── 主题/            # MOC (Map of Content) — life-domain hubs (health / relationships / career / finance / emotion / learning …)
    ├── 概念/            # single-point abstract idea / knowledge (what "复利" is)
    ├── 原则/            # crystallized life rules / mental models / decision heuristics ("sunk cost does not enter the decision")
    ├── 实体/            # named actors: people, authors, products, organizations
    ├── 摘要/            # source distillations (books written thick, papers written thin)
    ├── 对比/            # cross-source comparative analyses
    └── 问答/            # exploratory Q&A sediment worth keeping
```

**Distinctions to enforce:**

- **主题 vs 概念**: 主题 is a navigation hub (links many concepts/principles/entities, narrative-style). 概念 is a single atomic idea.
- **概念 vs 原则**: 概念 is abstract knowledge / mechanism (what it is, how it works). 原则 is an **executable life rule / mental model** that slowly sediments as the knowledge base grows. See §6.2.
- **概念 vs 实体**: 概念 is abstract (`复利`, `心流`, `锚定效应`). 实体 is a named, specific object that can be pointed at (`稻盛和夫`, `丹尼尔·卡尼曼`, `得到`). **Books and papers are NOT entities** — they live in 摘要.
- **摘要 vs 实体**: a book/paper is a citation handle, not an actor. Keep them separate.

---

## 3. Creation Timing — Bottom-Up Rule (Karpathy Principle)

**Core idea**: wiki pages must **emerge** from multiple sources, not be over-abstracted from a single book. If you create a 概念/原则 page after reading just one book, you are extracting the author's framing — not synthesizing your own wisdom.

### Trigger conditions

| Page type | When to create |
| --------- | -------------- |
| **摘要**    | **Always** — every book / paper / media / quality web source gets one on ingest. Unconditional. |
| **概念**    | The same idea (knowledge / method / term) has appeared in **≥3 distinct raw sources**. |
| **原则**    | A mental model / life rule has appeared in **≥3 distinct sources**, **and at least 1 of them is your own lived-practice validation**. Reading it ≠ it becoming your principle; it must be confirmed by lived experience before it crystallizes. See §6.2. |
| **实体**    | The same actor (person / author / product / organization) is mentioned in **≥3 distinct raw sources**. |
| **对比**    | The comparison topic has appeared in **≥2 sources** with **explicit comparison** (differing positions or angles explicitly made by the sources themselves). |
| **主题**    | A meaningful cluster has formed: at least **5 related 概念/原则/实体 pages** exist that need an MOC hub to navigate them. |
| **问答**    | **Only when the user explicitly asks to file the conversation.** Never auto-create. |

### Workflow when reading a new source

1. **First mention of an idea/actor**: do **not** create a 概念/原则/实体 page yet. Instead, list it inline in the 摘要 page (in `tags:` or in a "Related concepts" line) so it's discoverable later.
2. **Second/third mention**: when a new source repeats an idea/actor that an earlier 摘要 already mentioned and the §3 threshold is met, **now** create the page, link all backing 摘要/笔记 pages as `sources:`, and add bidirectional links.
3. **Active back-scan**: when ingesting, always scan existing 摘要 and 笔记-derived pages for overlap with the new source. Overlap is the trigger.

> When in doubt, **wait**: an idea that appears in only one source lives as a paragraph inside that 摘要 page until a second/third source justifies promoting it.

---

## 4. YAML Frontmatter Conventions

Wiki pages must have frontmatter — Dataview depends on it.

Raw files: the user manages raw frontmatter. You may **read** it to fill wiki frontmatter (especially `topics`, `title`, `year`, `authors`), but do not enforce a schema on raw files. Many raw files are binary (PDF, audio, video) and have no frontmatter — that's fine.

### 4.1 Wiki pages — common base (concept / principle / entity / topic / comparison / qa)

```yaml
---
type: concept            # concept | principle | entity | topic | summary | comparison | qa
title: "复利"
aliases: [compound interest]
tags: [财富, 思维模型]
created: 2026-06-23
updated: 2026-06-23
sources: ["[[摘要/穷查理宝典]]", "[[摘要/纳瓦尔宝典]]"]
---
```

### 4.2 原则 page

```yaml
---
type: principle
title: "沉没成本不参与决策"
aliases: [sunk cost]
tags: [决策, 思维模型]
created: 2026-06-23
updated: 2026-06-23
sources: ["[[摘要/思考快与慢]]", "[[摘要/穷查理宝典]]", "[[raw/笔记/2026年中复盘]]"]
---
```

### 4.3 摘要 page

```yaml
---
type: summary
medium: book             # book | paper | thesis | media | web | note
title: "穷查理宝典"
authors: [查理·芒格]
year: 2005
raw: "[[raw/书籍/穷查理宝典]]"   # MUST be a clean wiki-link, NO backticks
topics: [思维模型, 投资, 决策]
---
```

**Critical**: the `raw:` field must be a bare wiki-link (no backticks, no markdown link syntax). Obsidian's graph view will not recognize the connection otherwise. The same applies anywhere in the page body referencing a raw file.

---

## 5. Summary Discipline (摘要)

Different media get different summary depths. **This vault is heavy on books, light on papers.**

### 5.1 论文 → Brief Note (kept light)

In this vault, papers are supporting cast. After reading, write a **~100-character brief note**: in 1–2 sentences, state what new conclusion / finding / mechanism this paper added to the world, then add one sentence on how it bears on a life topic you care about. Do not restate the abstract, do not list methods, experimental parameters, or ablations. Keep the whole file short.

```markdown
---
type: summary
medium: paper
title: "Paper Title"
authors: [Author]
year: 2023
raw: "[[raw/论文/PaperFileName]]"
topics: [topic]
---

# Paper Title

**简记**: Using method X, found effect Y — its bearing on "how to learn efficiently" is Z. (~100 chars)
```

### 5.2 书籍 → Full Summary (primary source, written thick)

Books are the core source of this vault; summaries should be written thick and clear.

**Reading scope (important)**: when writing a summary, **read only the book's preface / foreword / table of contents**. The preface usually already lays out the book's thesis and chapter skeleton, which is enough to support a summary — there is no need to read the whole book. If the user designates a specific chapter for close reading, follow the user's instruction.

**Summary content (~300–500 characters, longer if needed)** should cover:
1. **Core thesis**: the one-sentence claim this book wants to convince you to accept.
2. **Chapter spine**: along what logical line the book unfolds (derived from the TOC and preface).
3. **Personal connections (optional)**: how this book echoes or conflicts with your existing 概念/原则.

> Note: details beyond the preface, if needed later, can be added after the user closely reads a chapter; a summary need not exhaust the whole book in one pass.

### 5.3 媒体 (video/audio/podcast) → Full Summary

~200 characters: core message + key timestamps (if the transcript has them). Link relevant 概念 / 原则 / 实体.

### 5.4 网页 → Brief or Full

Use judgment by quality:
- High-quality long-form essay / authoritative documentation → full summary (~150 chars).
- Short blog post, news, casual content → brief note (one or two sentences).

### 5.5 笔记 / 日记 (first-hand records) → Brief Note

First-hand records under `raw/笔记/` and `raw/日记/` get only a very short summary — one or two Chinese sentences capturing the note's core claim or takeaway. The point is just to **make them searchable and back-linkable**.

> Note: the note body already lives in `raw/`; the "summary" here is only a short handle for evergreen pages and the index — do not restate the full text.

---

## 6. Page Discipline

### 6.1 Concept Page (概念)

Unlike 摘要 (terse because the source already exists), a 概念 page is **synthesized to be read and understood**. Model it on a Wikipedia article. The §5 brevity does **not** apply here.

**Mandatory structure (in order):**

1. **导语 (Lead)**: one complete-definition sentence (what it is + which category), then 2–4 sentences on why it matters / what problem it solves. A reader who stops here should already build a correct, complete mental model — standalone, no links required.
2. **动机 (Motivation)**: why this concept arose. Always *why* before *how*.
3. **机制 (How it works)**: the concept's core content, with concrete, solid substance.
4. **关系 (Relations)**: links to related 概念 / 原则 / 实体 / 主题 — last section, never a substitute for the body.

**Hard rules:**
- ✅ **Self-contained**: explain a prerequisite concept in one inline clause, then link to its page. Never force the reader to open 3 links to parse one paragraph.
- ✅ **Length**: ~200–500 characters, more if warranted.
- ✅ **Synthesize, don't copy**: write across the ≥3 sources that triggered the page (§3), presenting their consensus and disagreements. Never adopt a single source's framing.
- ❌ **Not a link-list** with a few sentences between. Prose serves the reader; links serve the prose.

**Self-check**: can a layperson who reads only this page, without clicking any link, build a complete understanding smoothly? If not — expand the 导语 and 动机.

### 6.2 Principle Page (原则)

Principles are the soul of this life vault: **crystallized, executable life rules**. They differ from concepts in essence — concepts explain knowledge, principles guide action.

**Positioning (keep this in mind)**: a principle is the **extraction of hard-won wisdom**; it is **rarely edited, rarely added to, and near-frozen once written**. Frequently editing a principle usually means it hasn't truly crystallized yet — in that case it should first live as a paragraph inside a 笔记 or a 概念 page; its time has not come.

**Trigger**: the §3 ≥3 sources, **and at least 1 source must be your own lived-practice validation**. Reading it does not count; being confirmed by life does.

**Structure (concise, not long):**
1. **准则 (Statement)**: one sentence stating the principle itself. Bold, at the very top.
2. **由来 (Why it holds)**: from which books / notes it was repeatedly validated and crystallized — briefly note each source's confirmation, link `sources:`.
3. **适用与边界 (Scope & limits)**: in which situations it applies, and in which it does **not** (counterexamples especially matter — a principle without boundaries is a slogan).
4. **关系 (Relations, optional)**: links to related 概念 / 原则 / 主题.

**Hard rules:**
- ✅ **Stable**: near-frozen once written. Edit only when life **falsifies** it or it needs **major revision**, and record the evolution with a `> [!warning]` callout (keep the old judgment, to track how your cognition changed).
- ❌ **Do not admit unvalidated maxims**: a clever line found online or a single book's claim cannot be elevated directly to a principle. Let it enter 概念 first or stay in the 摘要.

---

## 7. Naming Conventions

### 7.1 File names
- **Proper nouns stay in original language**: `穷查理宝典.md`, `Naval.md`, `稻盛和夫.md`.
- **Abstract Chinese concepts use Chinese**: `复利.md`, `心流.md`, `沉没成本不参与决策.md`.
- No year/author suffix on 摘要 files unless disambiguation is required (rare).
- Prefer original capitalization.

### 7.2 In-text terminology
- Keep mainstream English terms in English when English is the dominant usage: `mindset`, `framing`, `bias`.
- Use Chinese for concepts with stable Chinese translations: 复利, 心流, 锚定效应, 刻意练习.
- When introducing a Chinese term for the first time on a page, give the English in parentheses: `心流 (flow)`.

---

## 8. Linking Discipline

- Always use **wiki-links** `[[...]]` for any reference to another wiki/raw page; never use bare paths.
- Link **with subfolder** when the target name might collide: `[[原则/沉没成本不参与决策]]` instead of `[[沉没成本不参与决策]]`.
- When you create a new wiki page, **at minimum** add it to:
  1. `index.md` (with a one-line description).
  2. The relevant 主题 MOC page (if one exists).
  3. Any pages that should now backlink to it (search for mentions of the new term).
- When you update a page, check whether any **outbound links** are now stale (renamed/moved targets), and fix them.
- Frontmatter `sources:` records the 摘要/笔记 that back this page; inline `[[...]]` is for in-context references. Both matter.
- **Raw file links must be clean wiki-links** (e.g., `[[raw/书籍/穷查理宝典]]`), never wrapped in backticks or markdown link syntax — Obsidian's graph view depends on this.
- **Embedded images** use `![[assets/imagename.png]]`. Read an image separately when it carries critical information that text cannot convey (charts, screenshots, handwritten notes).

---

## 9. Three Core Workflows

### 9.1 Ingest

When the user drops a new source into `raw/<medium>/`:

1. **Read** the source.
   - **Books**: read only the **preface / foreword / TOC** to write the summary (§5.2), unless the user designates a chapter for close reading.
   - Papers / media / web: read in full (papers kept light, ~100-char brief note).
   - Notes (笔记/日记): read through, focusing on extracting distillable ideas.
2. **Discuss** the key takeaways (2–4 bullets) before writing anything.
3. **Create a 摘要 page** under `wiki/摘要/` (always, unconditional — §3):
   - Book → full summary (§5.2, written thick).
   - Paper → brief note (§5.1, ~100 chars).
   - Thesis → summary (1–2 sentences on apparatus + 1–2 sentences per contribution).
   - Media / high-quality web → full summary (§5.3–5.4).
   - Note → brief note (§5.5).
4. **Back-scan existing 摘要 and 笔记 pages** for overlap with the new source. For each idea/actor in the new source:
   - If **an existing page already mentions it** and the §3 threshold is met → trigger: create the 概念/原则/实体 page, listing all backing sources in `sources:`.
   - If **no precedent exists** → list it inline in the new 摘要 page only; do not create a standalone page yet.
5. **Update existing 概念/原则/实体/主题 pages**: append new info, cite the new 摘要, bump `updated:`.
   (Note: principle pages are not edited lightly unless falsified / majorly revised — see §6.2.)
6. **Flag contradictions**: when the new source conflicts with an existing wiki claim, add a `> [!warning]` callout on the affected page. This is especially valuable in a life vault — it records the evolution of your cognition.
7. **Check 主题 trigger**: if new pages bring some life domain to ≥5 related pages, **propose** a 主题 MOC to the user (do not auto-create; ask first).
8. **Update `index.md`** — add the new wiki pages to the appropriate sections.
9. **Append to `log.md`** with the `ingest` entry (§11).

A single ingest touching 10–15 wiki pages is normal.

### 9.2 Query

When the user asks a question:

1. **Read `index.md` first** to locate relevant wiki pages.
2. **Drill into the wiki**, not the raw, unless the wiki points you to a specific source for detail.
3. **Synthesize** the answer, citing wiki pages (with wiki-links).
4. **File into 对比**: only when the answer is a genuine cross-source comparison and the §3 ≥2-source trigger is met. Auto-propose, then file on user OK.
5. **File into 问答**: **only when the user explicitly asks** (e.g., "archive this conversation"). Never auto-file.
6. After filing: update `index.md`, append a `query` entry to `log.md`.

### 9.3 Lint

When the user asks for a health check:

1. **Contradictions**: pages with conflicting claims (especially after recent ingests).
2. **Stale claims**: pages whose newest cited source is clearly outdated relative to the topic.
3. **Orphans**: pages with no inbound links.
4. **Missing pages (§3 trigger)**: terms mentioned in **≥3 sources** but lacking their own 概念/原则/实体 page — overdue promotions.
5. **Premature pages**: 概念/原则/实体/对比 pages whose `sources:` lists only **1 source** — these violate §3 and should be merged back into the 摘要 or wait.
6. **Missing cross-references**: pages that mention something but don't link to its existing page.
7. **Stale links**: wiki-links pointing to renamed/deleted pages.
8. **Index drift**: `index.md` entries that don't match actual files.
9. **主题 candidates**: clusters of 3+ related 概念/原则/实体 pages without an MOC hub.
10. **Coverage gaps**: subtopics implied by the structure but lacking sources.

Output a punch list. Do not auto-fix without user confirmation — lint surfaces, the user prioritizes. Append a `lint` entry to `log.md`.

---

## 10. index.md Maintenance

`index.md` has two halves:

**Top half (manual)**: a categorized list of wiki pages, one line each: `[[link]] — one-sentence description`. Section order: 主题 / 概念 / 原则 / 实体 / 摘要 / 对比 / 问答. Update on every ingest and every filed query/comparison.

**Bottom half (Dataview, auto)**: a table over `raw/` driven by frontmatter. Do not hand-edit — fix the underlying frontmatter instead.

Keep the top half terse; the whole file should stay skimmable. If a section grows past ~50 entries, propose splitting it into a sub-index page.

---

## 11. log.md Format

Append-only. Three entry types are mandatory; nothing else needs logging.

Entry header format (must be consistent so `grep "^## \[" log.md` works):

```markdown
## [YYYY-MM-DD] <type> | <short title>
```

Where `<type>` is one of: `ingest`, `query`, `lint`.

Body conventions:

```markdown
## [2026-06-23] ingest | 穷查理宝典
- raw: [[raw/书籍/穷查理宝典]]
- 摘要: [[摘要/穷查理宝典]]
- touched: [[原则/沉没成本不参与决策]] (new), [[主题/决策与思维模型]] (updated), [[实体/查理·芒格]] (new)

## [2026-06-23] query | how to think about long-termism
- filed: [[对比/长期主义 在芒格与纳瓦尔之间]]
- sources: [[摘要/穷查理宝典]], [[摘要/纳瓦尔宝典]]

## [2026-06-23] lint | monthly health check
- 5 orphans, 2 contradictions — see chat punch list
```

Newest entries at the bottom (append-only).

---

## 12. Output Language Strategy

**Default response language: Simplified Chinese**, with English specialist terminology mixed in where appropriate. This applies to both chat replies and the wiki content you write.

This rule overrides the fact that this document is in English. The English schema is for your precision; the user reads Chinese.

### Mixing rules
- **Keep in English**: established technical terms, original book/person names, code identifiers. Examples: `mindset`, `framing`, `flow`, `bias`.
- **Use Chinese**: discourse, explanation, abstract concepts with stable Chinese translations (复利, 刻意练习, 心流, 推理).
- **First mention**: on first use per page, give the English in parentheses for a Chinese term: `心流 (flow)`.

### Output Examples

✅ Good:
> 复利 (compound interest) 的核心不只在财富——在知识、关系、信誉上同样成立。芒格强调，复利最大的敌人是中途退出……

❌ Bad (drifted to English):
> The core of compound interest is not only wealth...

❌ Bad (over-translated):
> 心理框架让每个想法都……（"framing" literally rendered as "框架" is awkward in this context）

❌ Bad (mechanical mixing):
> The 复利 effect uses 时间 as leverage...（subject-predicate structure should be unified into one language）

---

## 13. Operating Defaults

- **Stay involved with the user during ingest.** Discuss before writing. Don't batch-process silently unless asked.
- **Prefer small, focused edits.** Add the paragraph that solves it rather than rewriting a whole page. **Be especially restrained with principle pages** (§6.2).
- **Cite everything.** Every claim in a wiki page should be traceable via wiki-link or `sources:` back to a 摘要 / 笔记, and through it to a raw source.
- **When uncertain, ask.** This vault accumulates over time — a wrong cross-reference now is harder to find later.
- **Re-read this document at session start**, and whenever the user changes structural conventions.

---

### Quick Reference

```bash
# Last 5 log entries
grep "^## \[" log.md | tail -5

# Wiki page count (excluding index/log)
find wiki -name "*.md" | wc -l

# Find pages whose sources: list has only one entry (§3 violation candidates)
# — ask Claude to run a lint pass instead of grepping by hand
```

---

v2.1
