# Meerkats.ai — Product Marketing Context

## One-Liner

Meerkats.ai is the agent skills platform that lets growth marketing teams turn their best playbooks into autonomous AI agents — deployed across every client, no code required.

## Positioning Statement

For growth marketing agencies and teams managing multiple client accounts, Meerkats.ai is the agent skills platform that codifies winning playbooks into reusable, deployable AI agents. Unlike Clay (complex, credit-expensive, single-tenant), Instantly/Smartlead (point solutions for cold email only), or DIY Claude Code setups (require a terminal and engineering), Meerkats provides a fully hosted, no-code platform with validated skills, one-click deployment, and built-in multi-client data isolation.

## Ideal Customer Profiles (ICPs)

### Primary: Growth Marketing Agencies
- Manage 5–50+ client accounts simultaneously
- Run outbound prospecting, inbound content, and reporting across all clients
- Pain: "More clients = thinner margins" because execution doesn't scale with headcount
- Tools they already use: Smartlead, Instantly, Apollo, HubSpot, Apify

### Secondary: In-House Full-Stack Growth Teams
- Small teams (2–8 people) responsible for the entire growth stack
- Pain: Best playbooks are stuck in tribal knowledge; every new campaign starts from scratch
- Need to automate repetitive execution without hiring

### Tertiary: RevOps / Sales Ops Teams
- Manage lead enrichment, CRM hygiene, and pipeline reporting
- Pain: Duct-taping disconnected tools with manual effort
- Need structured data workflows that run autonomously

## Jobs to Be Done

1. **Codify expertise**: Turn winning outreach sequences, enrichment workflows, and reporting templates into reusable agent skills
2. **Scale across clients**: Clone a working agent for Client A, reconfigure ICP targeting, deploy for Client B in minutes
3. **Automate execution**: Let agents handle prospecting, enrichment, sequencing, content creation, and reporting without manual intervention
4. **Maintain quality at scale**: Validated skills ensure consistent execution quality across all clients and campaigns

## Pain Points and Costs

| Pain Point | Cost of Inaction |
|-----------|-----------------|
| Best playbooks stay stuck in your head | New hires take months to ramp; quality drops when key people are unavailable |
| Every new client starts from scratch | 4–8 hours of setup per client for the same outreach/enrichment/reporting stack |
| More clients, thinner margins | Revenue scales linearly but so does headcount; profit margins compress |
| Disconnected tools, manual glue work | Hours per week copy-pasting between Smartlead, Apollo, HubSpot, Google Sheets |

## Key Differentiators

1. **No terminal, no code, fully hosted** — Pick a skill, deploy an agent. No CLI, no DevOps, no engineering required.
2. **Multi-client architecture with data isolation** — Every client gets isolated data, agents, and reporting via Supabase RLS. Built for agencies, not individual users.
3. **Skills.md paradigm** — Marketing expertise becomes a portable, version-controlled, deployable file. Import from GitHub or create from plain-language descriptions.
4. **Validated skill repository** — Pre-built, tested skills for Smartlead, Instantly, Apollo, Apify, HubSpot, and more.
5. **Agent-to-agent orchestration** — Agents pass structured outputs and trigger downstream agents automatically (sourcing → enrichment → messaging → analytics).

## Common Objections and Responses

| Objection | Response |
|----------|---------|
| "How is this different from Clay?" | Clay is a single-tenant enrichment tool with complex waterfall logic and credit-based pricing. Meerkats is a multi-client agent platform — deploy an entire growth stack per client, not just enrichment. |
| "Can't I just use Claude Code / Cursor?" | Those require a terminal and coding skills. Meerkats is fully hosted — your marketing team can deploy agents without engineering support. |
| "We already use Smartlead/Instantly" | Meerkats integrates WITH those tools as skill endpoints. It orchestrates agents across your entire stack, not just cold email. |
| "Is our client data safe?" | Every client gets fully isolated data via Supabase Row-Level Security. No cross-contamination between accounts. |
| "What if I need a custom workflow?" | Describe what you need in plain language. Meerkats creates a custom skill — no code required. Or import any skill from GitHub. |

## Use Cases

1. **Multi-client outbound at scale**: Clone a proven prospecting agent (scrape → enrich → verify → sequence) for each client, adjust ICP parameters, deploy
2. **Inbound content engine**: Generate SEO blog posts, LinkedIn content, and lead magnets calibrated to each client's ICP
3. **Lead enrichment pipeline**: Waterfall enrichment across Hunter, RocketReach, Prospeo, Findymail with automatic email verification
4. **Client reporting automation**: Auto-generate weekly performance reports pulled from campaign data
5. **Technology stack analysis**: Use BuiltWith integration to identify target companies by tech stack

## Integrations Ecosystem

### Native Platform Integrations
- Supabase (Postgres backend with RLS)
- HubSpot (CRM)
- Smartlead (cold email)
- Slack (notifications)

### MCP Servers (18 maintained by Meerkats)
- **Email Finding**: Hunter.io, RocketReach, Findymail, Prospeo, Icypeas
- **Email Verification**: NeverBounce
- **Sales Engagement**: Smartlead, Apollo.io
- **Data Enrichment**: Ocean.io, BuiltWith
- **Web Scraping**: Core Meerkats MCP (web scraping, RSS feeds, Google Search)
- **Productivity**: Google Sheets, Hatch

### Data Import
- CSV upload, Google Search, Google Maps, web scraping/crawling

## Voice and Messaging Guidelines

### Tone
- **Confident but not arrogant** — Show expertise without talking down to the reader
- **Practical and outcome-oriented** — Lead with what the reader can DO, not what the product IS
- **Agency-native language** — Use terms agencies know: "book of business", "client portfolio", "playbooks", "margins"
- **Anti-complexity** — Position against "duct-taping tools" and "starting from scratch"

### Words to Use
- Skills, agents, playbooks, deploy, orchestrate, scale, automate, clone
- "No terminal needed", "fully hosted", "one-click"
- "Multi-client", "data isolation", "per-client"

### Words to Avoid
- "AI-powered" (overused, says nothing)
- "Revolutionary" or "game-changing" (hyperbolic)
- "Simple" or "easy" without showing HOW
- "Platform" alone (always pair with what kind: "agent skills platform")

### Content Framing
- Lead with the pain point, not the feature
- Show the before/after: manual process → automated agent
- Use specific numbers when possible (hours saved, clients managed, steps eliminated)
- Always connect back to business outcomes: margins, scale, speed

## Company Context

- **Founded**: 2024, Bengaluru, India
- **Team Size**: 2–10 employees (bootstrapped)
- **Stage**: Early-stage, pre-Product Hunt launch
- **Channels**: LinkedIn (primary), X/Twitter, Indie Hackers, GitHub
- **Demo**: 30-min Calendly booking with founder Santanu DasGupta
