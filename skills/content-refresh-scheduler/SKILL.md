---
name: content-refresh-scheduler
description: "This skill should be used when the user asks to 'set up content automation', 'schedule the content pipeline', 'automate content calendar creation', 'create a cron job for content', 'run the content pipeline on a schedule', or wants to automate the Meerkats.ai content research and calendar pipeline to run every 4 days and save results to Notion. Also trigger when the user asks to 'run the content pipeline now' for a manual execution."
version: 0.1.0
---

# Content Refresh Scheduler for Meerkats.ai

## Purpose

Orchestrate the full Meerkats.ai content pipeline as a scheduled task that runs every 4 days. The pipeline chains three skills in sequence (product context → web research → content calendar) and saves the output to the Notion "Meerkats Content Calendar" database.

## Dependencies

- **product-marketing-context skill**: Provides product positioning, ICP, and voice guidelines
- **web-content-researcher skill**: Conducts Tavily AI searches to find content opportunities
- **content-calendar-creator skill**: Transforms research into a 7-day content calendar
- **Tavily AI**: Web search tool used by the researcher skill
- **Notion MCP**: Used to save content calendar entries to Notion

## Notion Database Reference

- **Database**: Meerkats Content Calendar
- **Data Source ID**: `9919b902-4af4-466e-8c13-0628bdf0ce64`
- **Database URL**: https://www.notion.so/ac27bfa2b2ee444c89af7ea7977c779a

## Setting Up the Scheduled Task

To create the cron job, use the `create_scheduled_task` tool with these parameters:

- **taskId**: `meerkats-content-refresh`
- **cronExpression**: `0 9 */4 * *` (runs at 9:00 AM local time every 4 days)
- **description**: Run the Meerkats.ai content pipeline — research topics via Tavily, generate 7-day calendar, save to Notion.

The full prompt for the scheduled task is in `references/pipeline-prompt.md`. Read that file and pass its contents as the `prompt` parameter when creating the task.

## Pipeline Execution Order

When the scheduled task fires (or when triggered manually), execute these steps in strict order:

```
Step 1: Load Product Context
    → Read product-marketing-context/references/meerkats-context.md
    → Extract ICP pain points, differentiators, use cases, voice guidelines

Step 2: Web Research via Tavily AI
    → Read web-content-researcher/references/research-methodology.md
    → Execute Tavily searches across 5 categories
    → Filter and rank 15–20 content opportunities

Step 3: Create 7-Day Content Calendar
    → Read content-calendar-creator/references/channel-guidelines.md
    → Select and assign topics: 7 LinkedIn + 2–3 Blog + 1 YouTube
    → Generate full entries with hooks, outlines, CTAs, evidence

Step 4: Save to Notion
    → Insert each content piece as a row in the Notion database
    → Data source ID: 9919b902-4af4-466e-8c13-0628bdf0ce64
    → Set status to "Not started", tag with today's research cycle date
```

## Notion Row Schema

Each content piece becomes a row with these fields:

| Field | Value |
|-------|-------|
| Content Title | Topic/title of the content piece |
| Channel | "LinkedIn", "Blog", or "YouTube" |
| date:Publish Date:start | Scheduled date in YYYY-MM-DD format |
| date:Publish Date:is_datetime | 0 |
| Status | "Not started" |
| Content Pillar | One of: Pain Point, Educational, Competitive, Trending, Industry News |
| Research Evidence | The Tavily search finding supporting this topic |
| Hook / Summary | LinkedIn: the hook. Blog: definition block. YouTube: description summary |
| CTA | Call-to-action for this piece |
| Target Keyword | Primary search query (mainly for blog) |
| Outline / Key Points | LinkedIn: key points. Blog: H2 outline. YouTube: section outline |
| date:Research Cycle Date:start | Today's date in YYYY-MM-DD format |
| date:Research Cycle Date:is_datetime | 0 |
| SEO Title | SEO-optimized title (mainly for blog) |
| Meta Description | 150–160 char meta description (mainly for blog) |

## Manual Execution

To run the pipeline manually without waiting for the cron schedule:
1. Follow the same 4-step execution order above
2. Or use the `update_scheduled_task` tool to trigger a one-time run

## Modifying the Schedule

- **Change frequency**: Update the cronExpression (e.g., `0 9 */7 * *` for weekly)
- **Pause**: Set `enabled: false` on the scheduled task
- **Resume**: Set `enabled: true`

## Reference Files

- **`references/pipeline-prompt.md`** — The complete prompt passed to the scheduled task. Contains all instructions for the 4-step pipeline including exact Tavily search queries, filtering criteria, calendar creation rules, and Notion insertion details. Read this file when setting up or updating the scheduled task.
