---
name: product-marketing-context
description: "This skill should be used when the user asks to 'understand Meerkats product positioning', 'get the Meerkats ICP', 'check product messaging', 'review Meerkats differentiators', 'write Meerkats-specific copy', or needs any product marketing context about Meerkats.ai before creating content, campaigns, or messaging. Also trigger when another skill references Meerkats product context as a dependency."
version: 0.1.0
---

# Product Marketing Context for Meerkats.ai

## Purpose

Provide accurate, up-to-date product marketing context about Meerkats.ai to any agent or skill that needs to understand the product before creating content, messaging, or campaigns. This skill is the single source of truth for positioning, ICP, pain points, differentiators, and voice guidelines.

## When to Use

Load this skill as a prerequisite before any content creation, copywriting, competitive analysis, or messaging task related to Meerkats.ai. Other skills in the content pipeline (web-content-researcher, content-calendar-creator) depend on this context.

## Workflow

1. Read `references/meerkats-context.md` for the full product marketing context document.
2. Extract the relevant sections based on the task at hand:
   - For **content creation**: Focus on ICP, pain points, use cases, and voice guidelines
   - For **competitive positioning**: Focus on differentiators, objections, and positioning statement
   - For **campaign targeting**: Focus on ICP details, jobs to be done, and integrations
   - For **messaging review**: Focus on voice guidelines, words to use/avoid, and content framing
3. Apply the context to inform downstream work. Never fabricate metrics, customer names, or claims not present in the context document.

## Key Constraints

- Never claim specific customer counts, revenue figures, or growth metrics unless they appear in the context document
- Always use the product name "Meerkats.ai" (not "Meerkats" alone) in external-facing content
- Respect the voice guidelines: confident but not arrogant, practical and outcome-oriented
- When the context document is outdated, flag it explicitly rather than guessing

## Updating the Context

To refresh the product marketing context:
1. Research the latest from meerkats.ai website, docs.meerkats.ai, and social channels
2. Update `references/meerkats-context.md` with new findings
3. Mark any deprecated sections clearly
4. Preserve the document structure for downstream skill compatibility

## Reference Files

- **`references/meerkats-context.md`** — Complete product marketing context document including positioning, ICP, pain points, differentiators, objections, use cases, integrations, voice guidelines, and company context. This is the primary reference and should always be read when this skill triggers.
