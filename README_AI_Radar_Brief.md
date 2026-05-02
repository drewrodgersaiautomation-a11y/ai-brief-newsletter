# AI Radar Brief — Automated AI Market Intelligence Workflow

AI Radar Brief is a portfolio automation that collects AI/business signals from multiple sources, synthesizes them with Claude, formats the result into a polished HTML briefing, and sends the finished brief through Gmail.

The goal of this project is simple:

> Turn noisy AI content into a useful daily operating brief for builders, operators, and businesses.

This project demonstrates an end-to-end AI workflow using **n8n + Firecrawl + Claude + structured JSON + HTML email delivery**.

---

## Why I Built This

AI news is everywhere, but most of it is scattered, repetitive, and hard to turn into action.

I wanted to build a workflow that could:

- Scrape useful AI and automation-related sources
- Extract signals from product launches, reviews, communities, newsletters, and transcripts
- Convert those signals into business opportunities and build ideas
- Package the output into a clean daily brief
- Send the result automatically by email

This is designed as a portfolio piece for AI automation, AI Solutions Engineering, and workflow orchestration.

---

## What the Workflow Does

The workflow follows this pipeline:

```text
Data Sources
   ↓
Firecrawl Scraping
   ↓
n8n Source Processing
   ↓
Context Enrichment
   ↓
Claude / Sonnet Content Generation
   ↓
JSON Parsing + Token Tracking
   ↓
HTML Dashboard Generation
   ↓
Gmail Delivery
```

The final output is a styled email brief that includes:

- Today's AI signal summary
- Market area detected
- Confidence score
- Business/automation opportunities
- Suggested AI builds
- Portfolio pitch angles
- Action step for the day
- Drift check / what not to waste time on
- Technical metadata from the workflow run

---

## Example Use Case

Instead of reading 10 different AI sources manually, the workflow produces a single daily brief answering:

- What is interesting in AI today?
- What business problem does this point to?
- What could be automated?
- Who would care about this?
- What could be built as a portfolio demo?
- What should I ignore today?

This makes the workflow useful both as a personal AI operating system and as a client-facing automation concept.

---

## Sources Used

The workflow is designed to handle scraped inputs from sources such as:

- Product Hunt AI
- Hacker News / Ask HN
- Indie Hackers
- n8n Community
- TLDR AI
- The Rundown AI
- G2 AI reviews
- Capterra AI reviews
- Greg Isenberg video/transcript content
- Anthropic / Claude documentation

The exact source list can be changed depending on the use case.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Workflow Orchestration | n8n |
| Web/Data Scraping | Firecrawl |
| AI Synthesis | Claude / Anthropic API |
| Data Contract | Structured JSON |
| Presentation Layer | Custom HTML email |
| Delivery | Gmail |
| Optional Storage | Google Sheets, Airtable, Supabase, or database layer |

---

## Key Features

### Multi-Source Signal Collection

The workflow gathers inputs from several AI, startup, product, and automation sources. This creates a broader view than a single newsletter or feed.

### AI-Powered Synthesis

Claude is used to analyze the scraped input and return a structured JSON brief. The prompt is designed to identify:

- Market signals
- Business pain points
- AI automation opportunities
- Portfolio build ideas
- Practical next actions

### Structured JSON Output

The Claude response is forced into a predictable JSON shape so downstream nodes can safely parse and render the final email.

### Portfolio-Ready HTML Brief

The final email is generated as a polished HTML dashboard called **AI Radar Brief**. It is designed to look more like a productized intelligence brief than a plain text summary.

### Automated Delivery

The brief is sent through Gmail, making the workflow feel like a real automated product rather than a manual demo.

---

## High-Level Architecture

```text
[Scheduled Trigger]
        |
        v
[Firecrawl Source Scrapers]
        |
        v
[Merge / Normalize Sources]
        |
        v
[Build Enriched Context]
        |
        v
[Claude Content Generation]
        |
        v
[Parse Content + Tokens]
        |
        v
[Build Dashboard HTML]
        |
        v
[Gmail Delivery]
```

---

## Example Output Sections

The generated email can include:

### AI Signal Summary

A concise explanation of the most interesting AI/business signal found in the scrape.

### Buildable Opportunities

Each opportunity includes:

- Opportunity title
- Business problem
- AI/automation solution
- Buyer or user
- Suggested stack
- Portfolio value

### Action Today

A concrete 30–90 minute action step that turns the signal into progress.

### Portfolio Angle

A short explanation of how the automation can be described in a portfolio, interview, or client conversation.

### Drift Check

A guardrail section that prevents the user from wasting time on low-value research or tool-hopping.

---

## Example Portfolio Pitch

> I built an AI market intelligence automation that scrapes multiple AI/startup/product sources, synthesizes them with Claude, and sends a daily HTML brief with business opportunities, build ideas, and portfolio-ready insights. The system demonstrates data collection, LLM synthesis, structured JSON parsing, dashboard generation, and automated email delivery.

---

## What This Demonstrates

This project demonstrates practical skills in:

- n8n workflow design
- API-based automation
- Firecrawl scraping
- Prompt engineering
- Claude / Anthropic API usage
- Structured JSON output design
- Data transformation
- HTML email generation
- Error debugging
- Portfolio storytelling
- AI Solutions Engineering thinking

---

## Setup Notes

This repository is intended to showcase the project, not expose private credentials.

You will need your own:

- n8n workspace
- Firecrawl API key
- Anthropic API key
- Gmail credential / OAuth connection
- Source URLs to scrape

Do **not** commit API keys, OAuth secrets, `.env` files, or private workflow credentials.

---

## Environment Variables / Secrets

Recommended secret values:

```text
FIRECRAWL_API_KEY=
ANTHROPIC_API_KEY=
GMAIL_CLIENT_ID=
GMAIL_CLIENT_SECRET=
```

Store secrets inside n8n credentials or environment variables. Never hard-code them directly into the public repo.

---

## Current Status

This is a working portfolio automation prototype.

The workflow currently proves the full pipeline:

```text
Scrape → Enrich → Analyze → Parse → Format → Email
```

Future improvements could include:

- Better source scoring
- Duplicate signal removal
- Database logging
- Web dashboard version
- User preferences
- Daily/weekly trend memory
- Slack or Discord delivery
- More robust error handling
- Source-level citations
- Admin panel for changing sources

---

## Screenshots

Add screenshots of:

1. The full n8n workflow canvas
2. The Claude/Sonnet content generation node
3. The generated HTML email
4. The final Gmail-delivered brief

Suggested screenshot folder:

```text
/screenshots
```

---

## Lessons Learned

This project helped prove an important automation pattern:

> The hardest part is not making an LLM summarize text. The hard part is designing the data contract between scraping, synthesis, parsing, formatting, and delivery.

The workflow only becomes useful when the Claude prompt, JSON schema, parser, and HTML template all agree on the same structure.

---

## Production Considerations

Before using this in a production environment, I would add:

- Retry handling for failed scrapes
- Source freshness checks
- Better logging
- Error notifications
- Schema validation
- Rate limit handling
- User-facing unsubscribe/preferences if sending to others
- Secure credential management
- More robust monitoring

---

## Repo Safety

This public version should not include:

- API keys
- Gmail OAuth credentials
- n8n credential exports
- Private email addresses
- Private workflow execution logs
- Paid/private content dumps

Only sanitized workflow structure, screenshots, documentation, and sample outputs should be included.

---

## Project Summary

AI Radar Brief is a practical AI automation portfolio project that turns scattered AI market data into a polished daily intelligence email.

It shows the ability to build beyond simple prompts by connecting multiple tools into a real workflow:

```text
Firecrawl + n8n + Claude + JSON + HTML + Gmail
```

The result is a reusable pattern for AI-powered research, market monitoring, lead intelligence, content generation, and internal business briefings.
