---
name: meerkats-content-strategy
description: "This skill should be used when the user asks to 'create content for Meerkats', 'run the content pipeline', 'generate a content calendar', 'research content topics for Meerkats', 'plan Meerkats LinkedIn posts', 'plan Meerkats blog posts', 'plan Meerkats YouTube videos', 'automate content creation', or needs any part of the Meerkats.ai content strategy pipeline — from product context to web research to calendar generation to Notion automation. This is the orchestrator skill that delegates to four sub-skills."
version: 0.2.0
---

# Meerkats.ai Content Strategy — Orchestrator

## Purpose

This is the top-level orchestrator for Meerkats.ai's content strategy pipeline. It delegates to four specialized sub-skills, each handling one stage of the pipeline.

## Sub-Skills

### 1. Product Marketing Context (`skills/product-marketing-context/`)
Single source of truth for Meerkats.ai positioning, ICP, pain points, differentiators, and voice guidelines. Load this first before any content work.

### 2. Web Content Researcher (`skills/web-content-researcher/`)
Conducts systematic Tavily AI searches to discover content topics that people are actively searching for AND that connect to Meerkats.ai's product. Produces 15–20 prioritized content opportunities per cycle.

### 3. Content Calendar Creator (`skills/content-calendar-creator/`)
Transforms research findings into a 7-day content calendar spanning LinkedIn (daily), Blog (2–3 per cycle), and YouTube (1 per cycle). Every piece is backed by search evidence.

### 4. Content Refresh Scheduler (`skills/content-refresh-scheduler/`)
Orchestrates the full pipeline as a scheduled task running every 4 days. Chains skills 1→2→3 and saves output to the Notion "Meerkats Content Calendar" database.

## Execution Order

```
Product Context → Web Research (Tavily) → Content Calendar → Save to Notion
```

### Full Pipeline
To run the complete pipeline, follow this sequence:
1. Read `skills/product-marketing-context/references/meerkats-context.md` for product context
2. Trigger the web-content-researcher skill to run Tavily searches across 5 categories
3. Pass research findings to the content-calendar-creator skill
4. Save the resulting calendar entries to the Notion database (data source: `9919b902-4af4-466e-8c13-0628bdf0ce64`)

### Partial Execution
Each sub-skill can be triggered independently:
- **Just product context**: Read or update the product marketing context
- **Just research**: Run Tavily searches for content opportunities
- **Just calendar**: Create a 7-day plan from existing research findings
- **Just scheduling**: Set up or modify the automation cron job

## Notion Database

- **Name**: Meerkats Content Calendar
- **Data Source ID**: `9919b902-4af4-466e-8c13-0628bdf0ce64`
- **URL**: https://www.notion.so/ac27bfa2b2ee444c89af7ea7977c779a
- **Schedule**: Auto-populated every 4 days by the content-refresh-scheduler

## Tools Required

- **Tavily AI**: Web research (used by the web-content-researcher skill)
- **Notion MCP**: Database writes (used by the content-refresh-scheduler skill)

## Common Mistakes

- Running content calendar creation without fresh research — always research first
- Inventing content topics without Tavily search evidence
- Forcing "agency" into titles when actual search phrasing is broader
- Using "AI-powered" or "revolutionary" (see voice guidelines in product context)
- Ignoring the "skills + agents + orchestration" framing unique to Meerkats.ai
- Hard-selling in LinkedIn posts — limit demo CTAs to max 1 per week
