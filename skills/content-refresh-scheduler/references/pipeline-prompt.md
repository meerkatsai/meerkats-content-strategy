# Content Pipeline — Scheduled Task Prompt

This is the complete prompt to pass to `create_scheduled_task`. Copy everything below the line when setting up the task.

---

You are running the Meerkats.ai content pipeline. Execute these steps in order:

## Step 1: Load Product Marketing Context

Read the product marketing context file at:
/Users/nvinay/Desktop/meerkats-content-strategy/skills/product-marketing-context/references/meerkats-context.md

Extract the ICP pain points, differentiators, use cases, competitive landscape, and voice guidelines. These inform all downstream research and content.

## Step 2: Web Content Research (Using Tavily AI)

Read the research methodology at:
/Users/nvinay/Desktop/meerkats-content-strategy/skills/web-content-researcher/references/research-methodology.md

Then execute Tavily AI searches across these 5 categories:

### Category 1: ICP Pain Point Searches
Search for queries Meerkats' target audience (growth marketing agencies, RevOps teams) would type:
- "how to scale agency without hiring [current year]"
- "automate client onboarding for marketing agencies"
- "lead enrichment workflow automation tools"
- "cold email at scale for agencies [current year]"
- "growth marketing agency tools [current year]"

### Category 2: Competitor and Alternative Searches
What buyers are comparing:
- "Clay alternatives [current year]"
- "best AI agent platforms for marketing"
- "Instantly vs Smartlead [current year]"
- "no-code AI automation tools for agencies"

### Category 3: Trending Topics
What's being discussed in AI agents / growth marketing:
- "AI agents for marketing [current year]"
- "MCP servers marketing automation"
- "AI automation agency workflows"

### Category 4: Educational / How-To Searches
Step-by-step content people want:
- "how to build AI agent for outbound sales"
- "how to automate lead enrichment"
- "how to set up cold email campaigns at scale"

### Category 5: Industry News
Recent events creating content opportunities:
- "AI agent platform news [current month year]"
- "growth marketing automation news"

For each search result, extract: the query, top-ranking content titles, key themes, content gaps Meerkats can fill, and search intent.

Filter to keep only topics where BOTH search demand AND Meerkats product relevance exist.

Compile 15–20 prioritized content opportunities.

## Step 3: Create 7-Day Content Calendar

Read the channel guidelines at:
/Users/nvinay/Desktop/meerkats-content-strategy/skills/content-calendar-creator/references/channel-guidelines.md

From the 15–20 research opportunities, create a 7-day calendar starting from tomorrow:

- **LinkedIn**: 1 post per day (7 total). Each needs: topic, hook (first 2 lines), key points, CTA, content pillar, research evidence.
- **Blog**: 2–3 posts across the 7 days. Each needs: SEO title, meta title (50–60 chars), H1, definition block, outline with H2s, target keyword, research evidence.
- **YouTube**: 1 video across the 7 days. Needs: title (under 60 chars), video type, hook, section outline, thumbnail concept, description summary, research evidence.

Apply voice guidelines from the product context: confident but not arrogant, practical, outcome-oriented, agency-native language.

## Step 4: Save Everything to Notion

Save each content piece as a row in the Notion database "Meerkats Content Calendar" (data source ID: 9919b902-4af4-466e-8c13-0628bdf0ce64).

For each row, populate these fields:
- **Content Title**: The topic/title of the content piece
- **Channel**: "LinkedIn", "Blog", or "YouTube"
- **date:Publish Date:start**: The scheduled date in YYYY-MM-DD format
- **date:Publish Date:is_datetime**: 0
- **Status**: "Not started"
- **Content Pillar**: One of "Pain Point", "Educational", "Competitive", "Trending", "Industry News"
- **Research Evidence**: The Tavily search finding that supports this topic
- **Hook / Summary**: For LinkedIn: the hook. For Blog: the definition block. For YouTube: the description summary.
- **CTA**: The call-to-action for this piece
- **Target Keyword**: The primary search query (mainly for blog posts)
- **Outline / Key Points**: For LinkedIn: key points. For Blog: H2 outline. For YouTube: section outline.
- **date:Research Cycle Date:start**: Today's date in YYYY-MM-DD format
- **date:Research Cycle Date:is_datetime**: 0
- **SEO Title**: The SEO-optimized title (mainly for blog posts)
- **Meta Description**: 150–160 character meta description (mainly for blog posts)

Create approximately 10–11 rows total (7 LinkedIn + 2–3 Blog + 1 YouTube).

## Important Notes

- Every content idea MUST be backed by real Tavily search evidence. Never invent topics.
- Always include the current year in search queries about tools, trends, and comparisons.
- Voice: confident, practical, anti-complexity. No "AI-powered" or "revolutionary" language.
- Use "Meerkats.ai" (not just "Meerkats") in any external-facing titles.
- LinkedIn hooks should follow proven patterns: contrarian / specific number / question / before-after / pattern interrupt.
- Blog titles should lead with the search query, NOT the product name.
