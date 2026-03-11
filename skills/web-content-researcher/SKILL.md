---
name: web-content-researcher
description: "This skill should be used when the user asks to 'research content topics', 'find what people are searching for', 'discover trending topics for Meerkats', 'do content research', 'find blog ideas', 'research LinkedIn post topics', 'find YouTube video ideas', or needs data-driven content topic discovery for Meerkats.ai. Also trigger when the content-calendar-creator skill or the content-refresh scheduled task needs fresh research input. Uses Tavily AI for web search."
version: 0.1.0
---

# Web Content Researcher for Meerkats.ai

## Purpose

Conduct systematic web research using Tavily AI to discover content topics that people are actively searching for AND that are relevant to Meerkats.ai's product, ICP, and competitive positioning. This skill produces a prioritized list of content opportunities that the content-calendar-creator skill consumes.

## Dependencies

- **product-marketing-context skill**: Read `references/meerkats-context.md` first to understand the product, ICP, pain points, and differentiators before researching. Without this context, research will lack product relevance.
- **Tavily AI**: Used as the primary web search tool for all research queries. All search operations go through Tavily.

## Workflow

### Step 1: Load Product Context

Read the product marketing context from the product-marketing-context skill's `references/meerkats-context.md`. Extract:
- The 4 ICP pain points (playbooks stuck in head, starting from scratch, thinning margins, manual glue work)
- The 5 key differentiators (no-code, multi-client, skills.md, validated repo, agent orchestration)
- The 5 use cases (multi-client outbound, inbound content, lead enrichment, client reporting, tech stack analysis)
- The competitive landscape (Clay, Instantly, Smartlead, Apollo, Zapier/Make)

These inform every search query.

### Step 2: Execute Research Across 5 Categories

Read `references/research-methodology.md` for the complete methodology, search patterns, and extraction guide.

The five research categories are:
1. **ICP Pain Point Searches** — What the target audience is struggling with
2. **Competitor and Alternative Searches** — What buyers are comparing
3. **Trending Topics** — What's being discussed in AI agents / growth marketing
4. **Educational / How-To Searches** — Step-by-step content people want
5. **Industry News** — Recent events creating content opportunities

For each category, execute 3–5 Tavily searches using the query patterns in the methodology doc. Always include the current year in queries about tools, trends, and comparisons.

### Step 3: Extract and Score Findings

For each search result, capture:
- **Query used** and **top-ranking content titles**
- **Key themes** covered by existing content
- **Content gaps** that Meerkats can uniquely fill
- **Search intent** (informational / commercial / transactional)
- **Relevance score** (High / Medium / Low to Meerkats ICP)

Filter aggressively: keep only topics where search demand AND product relevance are both present.

### Step 4: Compile Prioritized Output

Produce 15–20 ranked content opportunities with this structure per opportunity:
- Topic title
- Research category (which of the 5)
- Evidence (search queries + findings that support this topic)
- Suggested angle (how Meerkats should approach it differently from what exists)
- Best channel (Blog / LinkedIn / YouTube / multiple)
- Search intent
- Urgency (evergreen vs. time-sensitive)

### Step 5: Quality Check

Before passing to the content calendar creator, verify:
- Every opportunity has real search evidence from Tavily results
- Every opportunity connects to at least one Meerkats ICP pain point
- Mix of evergreen and timely topics
- All 5 research categories are represented
- No duplicate or overlapping topics

## Key Principles

- **Search-first, not product-first**: Start from what people are searching for, then connect it to Meerkats. Never start from a product feature and hope people search for it.
- **Evidence over intuition**: Every topic recommendation must cite the Tavily search results that surfaced it. No invented topics.
- **Content gaps over content repetition**: Prioritize topics where existing content is weak, outdated, or missing the angle Meerkats can uniquely provide.
- **Current year awareness**: The AI agents and growth marketing space moves fast. Always check for recency in search results.

## Reference Files

- **`references/research-methodology.md`** — Complete research methodology including all 5 category search patterns, Tavily execution guide, extraction templates, filtering criteria, and output format. Read this on every research cycle.
