# Web Content Research Methodology

## Research Goal

Find content topics that sit at the intersection of two criteria:
1. **People are actively searching for it** — real search demand exists (validated via Tavily search results)
2. **It's relevant to Meerkats.ai's product and ICP** — connects back to pain points, use cases, or the broader AI agent / growth marketing space

Content that meets only criterion 1 drives traffic but not pipeline. Content that meets only criterion 2 is self-serving and gets ignored. The sweet spot is both.

## Research Categories

Run Tavily searches across these five categories every cycle. Each category maps to a different content angle.

### Category 1: ICP Pain Point Searches
**What to search**: Queries that Meerkats.ai's ICP would actually type when experiencing the pain points the product solves.

Search patterns:
- "how to scale [agency/outbound/content] without hiring"
- "automate client onboarding for agencies"
- "manage multiple client campaigns efficiently"
- "cold email at scale for agencies"
- "lead enrichment workflow automation"
- "growth marketing agency tools [current year]"
- "how to improve agency margins"
- "client reporting automation tools"

**Why**: These queries reveal what the ICP is actively struggling with. Blog posts and YouTube videos answering these questions attract the right audience.

### Category 2: Competitor and Alternative Searches
**What to search**: Queries where people are evaluating tools in Meerkats.ai's competitive space.

Search patterns:
- "Clay alternatives [current year]"
- "Clay vs [competitor]"
- "best lead enrichment tools [current year]"
- "Instantly vs Smartlead vs [tool]"
- "AI agent platforms for marketing"
- "no-code AI automation tools"
- "[competitor name] pricing / review / alternative"

**Why**: People searching for alternatives or comparisons are in active buying mode. Content here captures high-intent traffic.

### Category 3: Trending Topics in AI Agents / Growth Marketing
**What to search**: What's currently being discussed, debated, or launched in the AI agents and growth marketing ecosystem.

Search patterns:
- "AI agents for marketing [current year]"
- "MCP servers marketing tools"
- "vibe coding growth marketing"
- "AI automation agency workflows"
- "latest AI tools for lead generation"
- "AI content creation trends [current year]"
- "agent orchestration platforms"

**Why**: Trending topics get social engagement. LinkedIn posts and YouTube videos on trending themes get amplified by algorithms.

### Category 4: Educational / How-To Searches
**What to search**: Step-by-step queries where people want to learn how to do something Meerkats enables.

Search patterns:
- "how to build an AI agent for outbound sales"
- "how to automate lead enrichment"
- "how to set up cold email campaigns at scale"
- "how to create AI-powered client reports"
- "how to use MCP servers for marketing"
- "how to scrape LinkedIn for leads"
- "how to verify email addresses in bulk"

**Why**: How-to content is the backbone of SEO. These queries have consistent search volume and long shelf life.

### Category 5: Industry News and Events
**What to search**: Recent news, product launches, funding rounds, and industry shifts that create content opportunities.

Search patterns:
- "AI agent news this week"
- "growth marketing industry news"
- "new AI tools launched [current month/year]"
- "marketing automation acquisitions [current year]"
- "AI regulations marketing impact"

**Why**: Newsjacking creates timely LinkedIn posts and thought leadership opportunities. Comment on what's happening while it's happening.

## Tavily Search Execution Guide

### How to Structure Tavily Queries

For each category, run 3–5 Tavily searches with specific queries. Structure each search to maximize signal:

1. **Use natural language queries** — Tavily works best with how people actually search, not keyword stuffing
2. **Include the current year** — Append the current year to queries about tools, trends, and comparisons to get fresh results
3. **Vary specificity** — Mix broad queries ("AI agent platforms for marketing") with narrow ones ("how to automate Smartlead campaigns with AI")
4. **Use topic depth search** when available — For queries that need comprehensive understanding rather than quick answers

### What to Extract from Each Result

For every search result, capture:

| Field | Description |
|-------|-------------|
| **Query** | The exact search query used |
| **Title** | Title of the top-ranking content |
| **Source URL** | Where the content lives |
| **Content Type** | Blog post, video, social post, documentation, forum thread |
| **Key Themes** | 2–3 main themes or angles the content covers |
| **Content Gap** | What the result does NOT cover that Meerkats could address |
| **Search Intent** | Informational, navigational, commercial, or transactional |
| **Relevance Score** | High / Medium / Low relevance to Meerkats ICP |
| **Content Opportunity** | How Meerkats could create better/different content on this topic |

### Filtering Results

After collecting results across all categories, filter for content opportunities:

**Keep** (High Priority):
- Topics with clear search demand AND direct relevance to Meerkats use cases
- Competitor comparison queries where Meerkats has a genuine differentiator
- How-to topics where Meerkats can provide a unique angle (agent skills, multi-client)
- Trending topics where Meerkats team has authentic expertise

**Deprioritize** (Low Priority):
- Topics where the search results are dominated by authoritative sources Meerkats cannot outrank
- Queries with no connection to any Meerkats use case or ICP pain point
- Trending topics that are pure hype with no substance to add
- Topics already thoroughly covered by Meerkats (check existing content first)

## Output Format

Compile research findings into a structured JSON-compatible format for the content-calendar-creator skill:

```
Research Findings Summary:
- Date of research: [date]
- Total queries executed: [count]
- High-priority opportunities found: [count]

Top Content Opportunities (ranked by priority):

1. Topic: [topic title]
   Category: [which of the 5 categories]
   Evidence: [search queries that surfaced this + key findings]
   Suggested Angle: [how Meerkats should approach this differently]
   Best Channel: [blog / LinkedIn / YouTube / multiple]
   Search Intent: [informational / commercial / etc.]
   Urgency: [evergreen / time-sensitive]

2. [repeat for each opportunity]
```

Aim for 15–20 content opportunities per research cycle. The content-calendar-creator skill will select and schedule 7 days worth from this pool.

## Research Quality Checks

Before passing findings to the content calendar skill, verify:

- [ ] Each opportunity has real search evidence (not invented)
- [ ] Each opportunity connects to at least one Meerkats ICP pain point or use case
- [ ] Mix of evergreen (blog/YouTube) and timely (LinkedIn) topics
- [ ] Mix of all 5 research categories represented
- [ ] No duplicate or overlapping topics
- [ ] Content gaps are genuine (not already covered well by existing Meerkats content)
