# Tomorrow's Changelog: Report Style Guide

The spec every daily report follows. Reference example: `content/reports/2026-11-27.md`.

**Concept.** Each report is release notes from 2030 (`v2030.MM.DD`, same month and day as the publication date) for the world of tech and AI. Every future entry is a **speculative extrapolation** from something real published or announced in the last few days, and must be footnoted to that real source. The site must never present a 2030 entry as fact.

## 1. File

- Path: `content/reports/YYYY-MM-DD.md` (real publication date, **Africa/Casablanca**).
- One report per day. If the file already exists, update it.
- UTF-8, LF, **no raw HTML**. Footnotes use Markdown footnote syntax (`[^s1]`), which Hugo renders natively.

## 2. Front matter (YAML, exact keys)

```yaml
---
title: "Tomorrow's Changelog — v2030.11.27: <2–3 headline entries, ≤ 100 chars after the colon>"
date: 2026-11-27T09:00:00+00:00        # REAL publication time, ISO 8601, never in the future
lastmod: 2026-11-27T09:00:00+00:00
description: "<140–160 chars: what the 2030 notes extrapolate, naming 2–3 real sources/themes>"
summary: "<1 sentence ≤ 200 chars for list pages; must contain the word 'speculative' or 'extrapolated'>"
tags: ["AI Agents", "Robotics", "AI Policy"]   # 5–10, Title Case, reuse existing tags
categories: ["Daily Changelog"]               # always exactly this
keywords: ["<3–6 search phrases>"]
ShowToc: true
TocOpen: false
draft: false
---
```

The page layout adds a "Speculative" notice above every report automatically. Covers are generated from the title at build time; no `cover:` key needed.

## 3. Body: section order (H2 headings, exact text)

First line of the body, always:

```markdown
> **Speculative extrapolation.** These release notes are imagined from 2030. Every entry is footnoted to a real source published on or before <Mon D, YYYY>; the sources are real, the future is not.
```

Then:

1. `## Release summary`: 3–5 bullets in 2030 voice, one per headline entry, each ending with its confidence (`· 55%`).
2. `## Added`: 2–4 entries (new capabilities, products, standards).
3. `## Changed`: 2–4 entries (how existing things work differently).
4. `## Deprecated`: 1–3 entries (things on their way out).
5. `## Removed`: 1–2 entries (things gone).
6. `## Security`: 1–3 entries (threats, defenses, patches).
7. `## Known issues`: 1–3 entries (what still doesn't work, unresolved risks, hype that didn't pan out).
8. `## Today's signals`: the real sources, plainly, no fiction: `- Publisher — [Title](url) (Mon D, YYYY): one plain sentence on what it actually says.`
9. Closing italic line: `*Speculative extrapolation for discussion. 2030 entries are imagined; footnoted sources are real and were checked on the publication date. Confidence scores are rough editorial estimates, not forecasts you should bet on.*`
10. Footnote definitions (rendered by Hugo at the bottom).

Total 12–20 entries, 1,400–2,400 words.

### Entry format (every entry in Added → Known issues)

```markdown
- **<Changelog line, present tense, as of 2030>.** 1–3 sentences describing the 2030 state concretely (who, what, rough scale).[^s1][^s2]
  *Why this is plausible:* 1–2 sentences linking today's specific real signal to this outcome, plus what would have to go right. · **Confidence: 45%**
```

Footnote definitions:

```markdown
[^s1]: Anthropic, [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust), Nov 25, 2026. What it actually says, in a few words.
```

## 4. Rules for the future

- **Every entry has ≥ 1 footnote** to a real source from the last ~7 days (older sources allowed as a second footnote for context). No footnote, no entry.
- Sources must be real and opened that day. Never invent URLs, numbers, quotes, people, products or companies *in footnotes or in Today's signals*. In 2030 lines you may imagine outcomes, but don't attribute fabricated quotes to real people, and don't fabricate specific facts about real private individuals.
- Real companies may appear in 2030 lines only as a direct extrapolation of what their footnoted source says (e.g. "SpaceX's first Starmind module…"), never as invented scandals, deals or failures.
- **Confidence** = rough probability that something substantially like the entry exists by end of 2030. Use the full range: about a third of entries should be ≤ 35%. Never 0% or 100%. Be consistent with real stated timelines (e.g. if a filing says "first unit by 2033", a 2030 launch is low confidence).
- Prefer specific, testable lines ("default on new installs", "> 50% of…") over vague ones.
- Mix: aim for agents/software, AI research, hardware/compute, robotics/bio/science, policy/security. Max 3 entries footnoted to the same source.
- Tone: dry, precise changelog voice with a light touch of wit. No doom, no hype, no "revolutionary".

## 5. Source priority for signals

1. arXiv papers and peer-reviewed publications (Science, Nature, conference proceedings).
2. GitHub repos (trending or notable releases): link the repo, plus a trending snapshot when trend is the signal.
3. Primary announcements: company engineering posts, release notes, government press releases, regulatory filings.
4. Reputable reporting (Reuters, AP, FT, The Verge, Ars Technica, TechCrunch, Nikkei) for things without a primary doc.

Skip: rumors, leaks of proprietary builds, crypto price moves, piracy-adjacent repos.

## 6. Publishing checklist

- [ ] Filename date = front matter date (real, Casablanca, not in the future); title version `v2030.MM.DD` matches
- [ ] Speculative blockquote is the first body line
- [ ] Section headings exactly as in §3
- [ ] Every entry: footnote(s) + *Why this is plausible* + **Confidence: N%**
- [ ] Every footnote and signal link is real and resolves; no raw HTML
- [ ] `hugo --minify` builds with no errors
- [ ] Commit message: `report: YYYY-MM-DD`, pushed to `main` (triggers the Pages deploy)
