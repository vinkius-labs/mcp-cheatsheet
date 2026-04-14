# MCP Cheatsheet

The only file you need. Copy-paste MCP configurations for the 50 most popular tools and services.

Works with Claude Code, Cursor, and any MCP-compatible client.

[![Servers](https://img.shields.io/badge/Configs-50-brightgreen)](https://vinkius.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## How to Use

1. Find the tool you use below
2. Copy the JSON snippet
3. Add it to your `.mcp.json` file in your project root
4. Set the environment variable
5. Restart your AI tool

Combine multiple servers in a single `.mcp.json`:

```json
{
  "mcpServers": {
    "server-1": { "url": "${VAR_1}" },
    "server-2": { "url": "${VAR_2}" }
  }
}
```

Get SSE endpoint URLs by deploying servers on the [Vinkius AI Gateway](https://vinkius.com).

---

## Developer Tools

### GitHub
```json
{ "github": { "url": "${VINKIUS_GITHUB_MCP_URL}" } }
```
Repos, issues, PRs, Actions, code search — [Deploy](https://vinkius.com/en/apps/github-mcp)

### GitLab
```json
{ "gitlab": { "url": "${VINKIUS_GITLAB_MCP_URL}" } }
```
Repos, CI/CD, merge requests — [Deploy](https://vinkius.com/en/apps/gitlab-mcp)

### Linear
```json
{ "linear": { "url": "${VINKIUS_LINEAR_MCP_URL}" } }
```
Issues, projects, cycles — [Deploy](https://vinkius.com/en/apps/linear-mcp)

### Sentry
```json
{ "sentry": { "url": "${VINKIUS_SENTRY_MCP_URL}" } }
```
Error tracking, performance — [Deploy](https://vinkius.com/en/apps/sentry-mcp)

### Figma
```json
{ "figma": { "url": "${VINKIUS_FIGMA_MCP_URL}" } }
```
Design files, components, tokens — [Deploy](https://vinkius.com/en/apps/figma-mcp)

## Databases

### PostgreSQL
```json
{ "postgres": { "url": "${VINKIUS_POSTGRESQL_MCP_URL}" } }
```
Query, schema, migrations — [Deploy](https://vinkius.com/en/apps/postgresql-mcp)

### MongoDB
```json
{ "mongodb": { "url": "${VINKIUS_MONGODB_MCP_URL}" } }
```
Documents, aggregations, indexes — [Deploy](https://vinkius.com/en/apps/mongodb-mcp)

### Redis
```json
{ "redis": { "url": "${VINKIUS_REDIS_MCP_URL}" } }
```
Key-value, caching, pub/sub — [Deploy](https://vinkius.com/en/apps/redis-mcp)

### Supabase
```json
{ "supabase": { "url": "${VINKIUS_SUPABASE_MCP_URL}" } }
```
PostgreSQL, auth, storage, realtime — [Deploy](https://vinkius.com/en/apps/supabase-mcp)

### Airtable
```json
{ "airtable": { "url": "${VINKIUS_AIRTABLE_MCP_URL}" } }
```
Tables, records, views — [Deploy](https://vinkius.com/en/apps/airtable-mcp)

## Cloud

### AWS S3
```json
{ "s3": { "url": "${VINKIUS_AWS_S3_MCP_URL}" } }
```
Buckets, objects, presigned URLs — [Deploy](https://vinkius.com/en/apps/aws-s3-mcp)

### Cloudflare
```json
{ "cloudflare": { "url": "${VINKIUS_CLOUDFLARE_MCP_URL}" } }
```
DNS, Workers, R2, Pages — [Deploy](https://vinkius.com/en/apps/cloudflare-mcp)

### Vercel
```json
{ "vercel": { "url": "${VINKIUS_VERCEL_MCP_URL}" } }
```
Deployments, domains, env vars — [Deploy](https://vinkius.com/en/apps/vercel-mcp)

## Communication

### Slack
```json
{ "slack": { "url": "${VINKIUS_SLACK_MCP_URL}" } }
```
Messages, channels, search — [Deploy](https://vinkius.com/en/apps/slack-mcp)

### Discord
```json
{ "discord": { "url": "${VINKIUS_DISCORD_MCP_URL}" } }
```
Servers, channels, messages — [Deploy](https://vinkius.com/en/apps/discord-mcp)

### Telegram
```json
{ "telegram": { "url": "${VINKIUS_TELEGRAM_MCP_URL}" } }
```
Messages, bots, groups — [Deploy](https://vinkius.com/en/apps/telegram-mcp)

## CRM and Sales

### HubSpot
```json
{ "hubspot": { "url": "${VINKIUS_HUBSPOT_MCP_URL}" } }
```
Contacts, deals, companies, pipelines — [Deploy](https://vinkius.com/en/apps/hubspot-crm-full-mcp)

### Salesforce
```json
{ "salesforce": { "url": "${VINKIUS_SALESFORCE_MCP_URL}" } }
```
Leads, opportunities, accounts — [Deploy](https://vinkius.com/en/apps/salesforce-mcp)

### Pipedrive
```json
{ "pipedrive": { "url": "${VINKIUS_PIPEDRIVE_MCP_URL}" } }
```
Deals, contacts, activities — [Deploy](https://vinkius.com/en/apps/pipedrive-crm-full-mcp)

## Payments

### Stripe
```json
{ "stripe": { "url": "${VINKIUS_STRIPE_MCP_URL}" } }
```
Payments, subscriptions, invoices — [Deploy](https://vinkius.com/en/apps/stripe-mcp)

### PayPal
```json
{ "paypal": { "url": "${VINKIUS_PAYPAL_MCP_URL}" } }
```
Payments, refunds, disputes — [Deploy](https://vinkius.com/en/apps/paypal-mcp)

## Analytics

### Google Analytics
```json
{ "ga": { "url": "${VINKIUS_GA_MCP_URL}" } }
```
Traffic, events, audiences, reports — [Deploy](https://vinkius.com/en/apps/google-analytics-mcp)

### Mixpanel
```json
{ "mixpanel": { "url": "${VINKIUS_MIXPANEL_MCP_URL}" } }
```
Events, funnels, cohorts — [Deploy](https://vinkius.com/en/apps/mixpanel-mcp)

### PostHog
```json
{ "posthog": { "url": "${VINKIUS_POSTHOG_MCP_URL}" } }
```
Events, feature flags, session replay — [Deploy](https://vinkius.com/en/apps/posthog-mcp)

## AI & Memory

### Mem0
```json
{ "memory": { "url": "${VINKIUS_MEM0_MCP_URL}" } }
```
Persistent agent memory — [Deploy](https://vinkius.com/en/apps/mem0-mcp)

### OpenAI
```json
{ "openai": { "url": "${VINKIUS_OPENAI_MCP_URL}" } }
```
GPT, DALL-E, Whisper, embeddings — [Deploy](https://vinkius.com/en/apps/openai-mcp)

### Pinecone
```json
{ "vectors": { "url": "${VINKIUS_PINECONE_MCP_URL}" } }
```
Vector search, embeddings — [Deploy](https://vinkius.com/en/apps/pinecone-mcp)

## Productivity

### Google Drive
```json
{ "drive": { "url": "${VINKIUS_GOOGLE_DRIVE_MCP_URL}" } }
```
Files, folders, sharing — [Deploy](https://vinkius.com/en/apps/google-drive-mcp)

### Google Sheets
```json
{ "sheets": { "url": "${VINKIUS_GOOGLE_SHEETS_MCP_URL}" } }
```
Spreadsheets, ranges, formulas — [Deploy](https://vinkius.com/en/apps/google-sheets-mcp)

### Notion
```json
{ "notion": { "url": "${VINKIUS_NOTION_MCP_URL}" } }
```
Pages, databases, blocks — [Deploy](https://vinkius.com/en/apps/notion-mcp)

### Todoist
```json
{ "todoist": { "url": "${VINKIUS_TODOIST_MCP_URL}" } }
```
Tasks, projects, labels — [Deploy](https://vinkius.com/en/apps/todoist-mcp)

## E-commerce

### Shopify
```json
{ "shopify": { "url": "${VINKIUS_SHOPIFY_MCP_URL}" } }
```
Products, orders, customers — [Deploy](https://vinkius.com/en/apps/shopify-mcp)

## Content

### WordPress
```json
{ "wordpress": { "url": "${VINKIUS_WORDPRESS_MCP_URL}" } }
```
Posts, pages, media, users — [Deploy](https://vinkius.com/en/apps/wordpress-mcp)

## Monitoring

### Datadog
```json
{ "datadog": { "url": "${VINKIUS_DATADOG_MCP_URL}" } }
```
Metrics, logs, traces, dashboards — [Deploy](https://vinkius.com/en/apps/datadog-mcp)

### PagerDuty
```json
{ "pagerduty": { "url": "${VINKIUS_PAGERDUTY_MCP_URL}" } }
```
Incidents, schedules, escalations — [Deploy](https://vinkius.com/en/apps/pagerduty-mcp)

## Search

### Exa AI
```json
{ "search": { "url": "${VINKIUS_EXA_AI_MCP_URL}" } }
```
Neural web search for AI — [Deploy](https://vinkius.com/en/apps/exa-ai-mcp)

### Algolia
```json
{ "algolia": { "url": "${VINKIUS_ALGOLIA_MCP_URL}" } }
```
Search-as-a-service, indexing — [Deploy](https://vinkius.com/en/apps/algolia-mcp)

## Social

### Twitter / X
```json
{ "twitter": { "url": "${VINKIUS_TWITTER_MCP_URL}" } }
```
Posts, timelines, search — [Deploy](https://vinkius.com/en/apps/twitter-x-mcp)

## Data

### Snowflake
```json
{ "snowflake": { "url": "${VINKIUS_SNOWFLAKE_MCP_URL}" } }
```
Data warehouse, SQL queries — [Deploy](https://vinkius.com/en/apps/snowflake-mcp)

### BigQuery
```json
{ "bigquery": { "url": "${VINKIUS_BIGQUERY_MCP_URL}" } }
```
Serverless analytics, SQL — [Deploy](https://vinkius.com/en/apps/bigquery-mcp)

---

This cheatsheet covers the 50 most popular MCP servers. The [Vinkius AI Gateway](https://vinkius.com) offers **2,600+ servers** across every category. Browse the full catalog at [vinkius.com/en/categories](https://vinkius.com/en/categories).

## License

MIT — [Vinkius Labs](https://vinkius.com)
