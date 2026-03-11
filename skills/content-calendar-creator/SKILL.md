---
name: content-calendar-creator
description: "This skill should be used when the user asks to 'create a content calendar', 'plan content for the week', 'generate a 7-day content plan', 'make a LinkedIn content schedule', 'plan YouTube videos', 'plan blog posts', 'build a content pipeline for Meerkats', or needs a structured multi-channel content calendar for Meerkats.ai covering LinkedIn, YouTube, and blog. Also trigger when the content-refresh scheduled task needs to generate a new calendar cycle."
version: 0.1.0
---

# Content Calendar Creator for Meerkats.ai

## Purpose

Transform research findings from the web-content-researcher skill into a concrete 7-day content calendar spanning LinkedIn posts, YouTube videos, and blog posts. Every piece of content is tied to real search demand and aligned with Meerkats.ai's product positioning.

## Dependencies

- **product-marketing-context skill**: Read `references/meerkats-context.md` for product positioning, ICP, voice guidelines, and messaging constraints.
- **web-content-researcher skill**: Consume the prioritized list of 15–20 content opportunities from the latest research cycle. Without research input, this skill cannot produce data-driven calendars.

## Workflow

### Step 1: Load Inputs

1. Read the product marketing context (`product-marketing-context/references/meerkats-context.md`) for voice guidelines, ICP, and positioning.
2. Receive or read the research findings from the web-content-researcher skill (the prioritized list of 15–20 content opportunities).
3. Note the current date — the calendar starts from the next day.

### Step 2: Select and Assign Topics

From the 15–20 research opportunities, select topics for 7 days across three channels:

**Daily allocation:**
- **LinkedIn**: 1 post per day (7 total)
- **Blog**: 2–3 posts across the 7 days (prioritize the highest-SEO-value topics)
- **YouTube**: 1 video across the 7 days (pick the topic with the best visual/tutorial potential)

**Selection criteria:**
- Prioritize topics scored "High relevance" by the researcher
- Ensure variety across the 5 research categories (don't cluster all posts in one category)
- Alternate between pain-point, educational, competitive, and trending content
- Place time-sensitive topics (news, trends) earlier in the week
- Place evergreen topics (how-to, comparisons) later

**Channel matching rules:**
- **Blog**: Best for how-to guides, comparisons, and informational content with SEO value
- **LinkedIn**: Best for pain-point empathy, hot takes, industry commentary, and micro-tips
- **YouTube**: Best for tutorials, product walkthroughs, and visual comparisons

### Step 3: Create Calendar Entries

For each content piece, produce:

#### LinkedIn Post Entry
| Field | Description |
|-------|-------------|
| **Date** | Exact date (YYYY-MM-DD) |
| **Topic** | The content topic from research |
| **Hook** | The first 2 lines (what appears before "see more") |
| **Key Points** | 3–4 bullet points for the post body |
| **CTA** | The closing call-to-action |
| **Research Evidence** | The Tavily search finding that supports this topic |
| **Content Pillar** | Which LinkedIn pillar (pain point / how-we-do-it / commentary / proof / educational) |

#### Blog Post Entry
| Field | Description |
|-------|-------------|
| **Date** | Target publish date (YYYY-MM-DD) |
| **SEO Title** | Optimized title leading with the search query |
| **Meta Title** | 50–60 character version |
| **H1** | Page heading |
| **Definition Block** | 2–3 sentence direct answer for AI-SEO |
| **Outline** | H2 subheadings with 1-sentence description each |
| **Target Keyword** | Primary search query this post targets |
| **Research Evidence** | The Tavily search finding that supports this topic |
| **Word Count Target** | 1,500–2,500 words |

#### YouTube Video Entry
| Field | Description |
|-------|-------------|
| **Date** | Target publish date (YYYY-MM-DD) |
| **Title** | SEO-optimized video title (under 60 chars) |
| **Video Type** | Tutorial / Comparison / Talking Head / News Reaction |
| **Hook** | First 30 seconds script outline |
| **Key Sections** | Timestamp outline with topic per section |
| **Thumbnail Concept** | 1-sentence description of the thumbnail |
| **Description Summary** | 2–3 sentence video description |
| **Research Evidence** | The Tavily search finding that supports this topic |

### Step 4: Apply Channel Guidelines

Read `references/channel-guidelines.md` for detailed format specifications, hook patterns, title optimization rules, and CTAs for each channel. Ensure every entry complies with the channel-specific guidelines.

### Step 5: Quality Review

Before finalizing the calendar, verify:
- [ ] Every content piece has research evidence (no invented topics)
- [ ] Voice matches Meerkats guidelines (confident, practical, anti-complexity)
- [ ] No two pieces cover the same topic from the same angle
- [ ] LinkedIn hooks follow proven patterns (contrarian / number / question / before-after / pattern interrupt)
- [ ] Blog titles lead with the search query, not the product name
- [ ] YouTube title is under 60 characters with a clear value promise
- [ ] Mix of content types across the week (not all pain-point, not all how-to)
- [ ] Time-sensitive topics are scheduled earlier; evergreen topics later
- [ ] Hard CTAs (book demo) appear at most once across all LinkedIn posts

## Output Format

Present the calendar as a structured day-by-day plan. Each day includes all channels active that day. Example structure:

```
## Day 1 — [Date]

### LinkedIn Post
- Topic: ...
- Hook: ...
- Key Points: ...
- CTA: ...
- Evidence: ...

### Blog Post (if scheduled for this day)
- Title: ...
- Meta Title: ...
- Outline: ...
- Evidence: ...

---

## Day 2 — [Date]
[etc.]
```

## Saving to Notion

When triggered by the scheduled task, format the calendar for Notion database insertion:
- Each content piece becomes a row in the Notion content calendar database
- Include all fields from the entry templates above
- Set the status to "Planned" for all new entries
- Tag with the research cycle date for tracking

## Reference Files

- **`references/channel-guidelines.md`** — Detailed format specifications, hook patterns, title optimization rules, posting guidelines, and CTAs for LinkedIn, YouTube, and blog. Read this on every calendar creation to ensure compliance.
