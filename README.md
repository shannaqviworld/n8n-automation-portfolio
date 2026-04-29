<div align="center">

# n8n Automation Portfolio

### Production automation work across five active client clusters and a self-hosted instance fleet. **30+ workflows live**, ranging from single daily-digest crons to coordinated 8-workflow webhook buses driving multi-million-touchpoint email pipelines.

[![n8n](https://img.shields.io/badge/n8n-Cloud%20%2B%20Self--hosted-EA4B71?logo=n8n&logoColor=white&style=for-the-badge)](#)

[![Clients](https://img.shields.io/badge/Active%20clients-5-2EA44F)](#)
[![Workflows](https://img.shields.io/badge/Production%20workflows-30%2B-2EA44F)](#)
[![Largest system](https://img.shields.io/badge/Largest%20system-8%20coordinated%20workflows-blueviolet)](#)
[![Infra](https://img.shields.io/badge/Infra-DigitalOcean%20%2F%20Hetzner%20%2F%20n8n%20Cloud-informational)](#)
[![Stack](https://img.shields.io/badge/Stack-Docker%20%E2%80%A2%20Caddy%20%E2%80%A2%20Coolify-blue)](#)

</div>

---

> **The pattern in almost every project below is the same.** n8n owns the schedule, the conditional logic, the diffing and routing, and the orchestration calls — while the heavy lifting (AI inference, scraping, SharePoint writes, payments, vector search) happens in dedicated services that n8n talks to over HTTP.

n8n is the glue. Everything else is built around what n8n is uniquely good at: visible orchestration that non-developers can audit, with stable webhook surfaces and a lot of small purpose-built nodes between events.

---

## By the numbers

| Metric | Value |
|--------|-------|
| Active client clusters in production | **5** |
| Production workflows in flight | **30+** |
| Largest single system | **8 coordinated workflows** behind one app's lifecycle event bus |
| External services orchestrated through n8n | **20+** (Shopify, Pipedrive, Asana, Calendly, ConvertKit, Twilio, OpenAI, Anthropic, Microsoft Graph, Teams, Supabase, Apify, Whisper / AssemblyAI, Slack, Telegram, Google Sheets, Airtable, JotForm, Tally, Resend, ActiveCampaign, …) |
| Migrations between platforms | MailerLite → ConvertKit · Zapier → n8n · Pinecone → Supabase pgvector |
| Self-hosted instances | **2** — DigitalOcean (lightweight client work) + Hetzner (heavier, long-running, Execute-Command-dependent) |

---

## Featured systems

> Two of these clusters have full standalone case studies in their own right. Links below.

### 1 · Multi-channel SaaS lifecycle event bus

**Eight coordinated workflows** wired against a single full-stack application's webhook surface. Every event the app emits — *prospect_created, intake_completed, deliverable_published, prospect_viewed, estimate_requested, revision_requested, call_scheduled, status_changed* — has its own webhook endpoint inside the n8n instance, each running a targeted action against the email platform plus any side effects (CRM sync, A/B routing, conditional group membership).

```text
   App Lifecycle Event  →  Webhook Endpoint  →  n8n Workflow  →  ESP API
   →  Group / Tag Update  →  Drip Automation Trigger  →  Email Sent
```

**Notable engineering** — A/B test split routing on `deliverable_published` (50/50 D vs E), exit-condition tag patterns, branching on coupon presence with dynamic expiry-date stamping, and a complete **MailerLite → ConvertKit migration** of the entire system that included refactoring around an n8n quirk where `$json` is overwritten downstream of HTTP nodes.

→ See the full app this drives: **[pcl-visualize](https://github.com/shannaqviworld/pcl-visualize)**

---

### 2 · Daily compliance-monitoring orchestrator

The brain of a multi-portal compliance pipeline. **Single coordinating workflow** runs every weekday at 06:00 CET:

```text
Schedule trigger  →  4× Playwright scrapers (HTTP)
                 →  Read previous state (n8n Data Store)
                 →  Function node: change-detection (new / updated / missing per portal)
                 →  Excel updater API (one call per portal, per-portal column mapping)
                 →  Build branded HTML email body
                 →  Gmail send
                 →  Persist today's state for tomorrow's diff
```

Retry-with-backoff on every scraper call. A distinct *expired-credentials* error branch fires a different email pointing the operator to the cookie-refresh dashboard. The whole graph is one auditable unit the client can read.

→ Full case study: **[compliance-monitoring-pipeline](https://github.com/shannaqviworld/compliance-monitoring-pipeline)**

---

### 3 · Executive-inbox triage with Teams Adaptive Cards

Built for a German consultancy CEO who lives out of a high-volume executive inbox. Replaces manual triage entirely.

- **Two trigger paths** — daily scheduled digest + on-demand webhook (Teams *Refresh now* button)
- **Microsoft Graph** to pull unread email from Inbox + selected subfolders, with backfill
- **Time-range filter** — Today / Yesterday / Last 24h / This or Last Week / Last 7 days / This or Last Month / custom
- **Function node** — VIP and keyword priority rules applied first
- **LLM call** — classifies A / B / C priority, produces a short summary, action needed, due date, and reply suggestion in the CEO's voice (and original language)
- **Vector store lookup** — semantic conversation history for ongoing context
- **Teams Adaptive Card** — posted with deep links back to Outlook
- **"Mark as taken over"** mechanism so the CEO sees items the operator is handling, with an explicit handover note
- **Thumbs up / down feedback** feeds an internal config store that gradually refines VIP / keyword rules
- **Admin settings UI** for the operator to manage VIP list, keywords, and the daily schedule

German + English. Complex enough to warrant its own architecture document.

---

### 4 · Multi-store inventory sync (Airtable ↔ two Shopify storefronts)

Bidirectional inventory + product-data sync between **Airtable** (centralised brand catalog) and two Shopify storefronts via the Shopify Admin API.

- 130+ products across four brand displays inside Airtable
- Standardised SKU schema across the two stores
- Landed-cost field for accounting reconciliation
- Stock-level tiers (red / yellow / green) with per-SKU thresholds
- Manual Airtable edit reflects in Shopify within minutes; Shopify stock changes flow back into Airtable

Eliminated the spreadsheet round-trip the team was doing by hand.

---

### 5 · RAG copywriter engine — single-workflow vector retrieval + Claude

A single n8n workflow with two execution paths driven by an `action` field on the webhook body:

```text
POST /webhook  { action: "store" | "generate", … }
            │
            ▼
        IF node
        │       └─────────────────────┐
        ▼                             ▼
     STORE                          GENERATE
        │                             │
        ▼                             ▼
   OpenAI embedding              embed brief
        │                             │
        ▼                             ▼
   Supabase REST                 Supabase RPC: match_copy()
   insert into                        │
   winning_copy                       ▼
   (pgvector)                  Code node: dynamic prompt
                                      │
                                      ▼
                                Anthropic Claude
                                      │
                                      ▼
                                webhook response
```

Migrated end-to-end through three storage architectures — *Google Sheets → Airtable + Pinecone → Supabase pgvector* — as the right shape became progressively clearer.

---

### 6 · Tally → weighted-scoring → ESP assessment funnel

A health-coaching client's lead-gen assessment funnel built around weighted scoring with structural hard gates.

```text
Tally form (8 questions, progress bar, single-question pages)
   │
   ▼
n8n webhook  →  validate  →  extract option IDs → A/B/C/D values
   │
   ▼
Calculate weighted score (per-question weight × value, sum / total weight)
   │
   ▼
Hard gates  (e.g. emotional-readiness ≤ 2 caps state at 2)
   │
   ▼
State assignment from thresholds (4 buckets)
   │
   ▼
Identity type from final question (4 archetypes)
   │
   ▼
Supabase insert  +  ActiveCampaign tag + custom fields
   │
   ▼
Personalised results email (1 of 4 templates per state)
```

Companion *Quick Health Check* uses the same shape minus the weighting layer for a lighter, simpler path.

---

### 7 · Daily ops-digest pattern

Reused across multiple clients. A `Schedule Trigger` → DB queries grouped by status → a **Code node** that formats both result sets into a single Markdown message with currency formatting and per-bucket counts → Slack webhook.

The original instance was for a procurement-tooling concept: pipeline counts (draft / sent / responded / accepted / declined / escalated), savings totals (achieved / in-pipeline / target), plus a *needs-attention* list of items responded but unreviewed, or sent and silent for 7+ days. The same pattern shows up in three more contexts across the catalog.

---

### 8 · Personal — Telegram ops assistant (4-workflow system)

A four-workflow personal task-management system using a Telegram bot, n8n, and the n8n Data Store as state.

- **Chat handler** — `/add | /today | /list | /done | /snooze | /help | /mute`, plus inline button callbacks (`✅ Done` / `😴 Snooze 2h`) with `editMessageText` for in-chat acknowledgement
- **Morning digest** (09:00 PKT) — overdue and upcoming, with inline-keyboard Done / Snooze on the top five
- **Evening digest** (17:00 PKT) — overdue only
- **Nudge loop** (every 3 hours, 09:00–21:00) — picks the oldest overdue task that hasn't been nudged in 3 hours, sends a gentle reminder, updates `last_nudged`. Escalates to Gmail after 48 hours. Recurring tasks auto-recreate on completion.

The Data Store is the source of truth — n8n is the runtime *and* the database for this one. Demonstrates how far you can take n8n alone before reaching for a full backend.

---

### 9 · Podcast production pipeline (MP3 → show notes → 3 publishing destinations)

End-to-end podcast post-production replacing a previously-manual workflow:

```text
Form upload (MP3 + guest data)
   │
   ▼
Whisper / AssemblyAI transcription (speaker diarization, 95%+ accuracy)
   │
   ▼
LLM generates show notes, episode title, episode description
   │
   ├─►  Simplecast API: upload MP3 with metadata
   ├─►  WordPress REST API: create post, populate Avada theme custom fields
   └─►  YouTube Data API: upload audio with thumbnail + AI-generated description
   │
   ▼
Slack notification on success / Telegram alert on failure
```

Self-hosted n8n was mandatory here so `yt-dlp` and `ffmpeg` could be invoked via Execute Command — n8n Cloud doesn't permit it.

---

## Recurring technical patterns — the actual reusable IP

After 30+ workflows, the same patterns surface again and again. These are what separate someone who's *built* in n8n from someone who's *systemised* in n8n.

### Webhook + IF-node routing

A single webhook with an `IF` node at the top that branches by an `action` or `event` field. Used in the multi-event mockup brain (one webhook handles `intake_completed / mockup_completed / revision_requested / approved`), the RAG copywriter engine (`store` vs `generate`), and the Telegram chat handler. **One endpoint per logical surface, branching inside.** Easier for clients to whitelist, easier to debug, easier to extend.

### HTTP Request over native nodes when reliability matters

n8n's vendor-specific nodes (MailerLite, ConvertKit, Slack, …) are convenient but limited. **Most production workflows here use raw HTTP Request against the vendor's REST API instead** — gives explicit control over headers, authentication, JSON body shape, and avoids surprises when n8n upgrades a node. Particularly important during the MailerLite → ConvertKit migration, where switching to HTTP Request avoided three additional rebuilds.

### Structured Code-node transformations

Every production workflow has at least one Code node doing typed transformations — Unix-millisecond timestamp conversion, enum mapping, weighted scoring, Markdown formatting, Adaptive Card payload assembly. **Code nodes beat Set chains once logic exceeds a few mappings** — easier to read, version-controllable in plain text, and avoids the death-by-a-thousand-set-nodes anti-pattern.

### Fail-fast webhook responses

Webhook triggers always **respond 200 immediately**, then run the rest of the pipeline as a continuation. Required for vendors like GReminders that time out at 3 seconds; standardised across the catalog so no client integration is held up by downstream slowness — and so a vendor can never be told *"we didn't receive your event"* because of an internal hiccup downstream.

### Diff-against-data-store before downstream effects

The compliance orchestrator and the Telegram nudge loop both use the **n8n Data Store as state**, computing diffs and `last_nudged` timestamps before triggering anything user-facing. This is what prevents the two failure modes that kill ops automations early: notification spam and duplicate writes after a restart.

### Self-hosted Execute Command for tools n8n Cloud can't run

`yt-dlp + ffmpeg` pipelines (the podcast workflow, audio-source ingestion for an agency competitive-intelligence pipeline) need the **Execute Command** node, which is not available on n8n Cloud. Self-hosted is the only option for these. The decision between Cloud and self-hosted is **deliberate per workflow**, not blanket.

---

## Infrastructure

| Layer | Tooling |
|-------|---------|
| **n8n Cloud** | Stable client-facing webhooks, no binary deps, fast turnaround |
| **DigitalOcean droplet** | Ubuntu 24.04 LTS · Docker Compose · Caddy reverse proxy with auto-HTTPS · persistent volume for `n8n_data` · `GENERIC_TIMEZONE=Asia/Karachi` |
| **Hetzner CX32 / dedicated** | Heavier workloads, long-running jobs, Execute-Command-dependent pipelines · **Coolify** as the management layer |
| **Cloudflare** | DNS, SSL, DDoS protection in front of every public n8n endpoint |
| **Container patterns** | Per-instance isolation, persistent volumes, healthchecks, restart policies, automated daily backups of `n8n_data` to off-host storage |

The choice between Cloud and self-hosted is per-workflow. Cloud for stable client-facing webhooks. Self-hosted for anything needing Execute Command, large file handling, long-running jobs, or non-standard binaries.

---

## Cross-references

Two of the systems above have their own dedicated case-study repos:

- **[pcl-visualize](https://github.com/shannaqviworld/pcl-visualize)** — the full-stack lead-conversion platform that the **8-workflow webhook bus** above hangs off of
- **[compliance-monitoring-pipeline](https://github.com/shannaqviworld/compliance-monitoring-pipeline)** — the multi-portal compliance system the **daily compliance orchestrator** drives

Standalone sanitised templates for the most reusable patterns in this catalog (webhook + IF + ESP-tag, Tally → weighted-scoring → ESP, daily Slack ops digest, Telegram ops assistant) can be open-sourced as separate repos on request.

---

## How I work

- **n8n is the brain, services are the muscle.** Conditional logic, schedules, diffs, and orchestration live in the n8n graph; AI inference, scraping, payments, and database writes live in dedicated services that n8n calls over HTTP. The graph stays auditable; the heavy work stays testable.
- **Cloud vs self-hosted is a decision per workflow**, not per organisation. Self-hosted unlocks `yt-dlp`, `ffmpeg`, large-file handling, and long-running jobs. Cloud unlocks zero-ops stability for client-facing webhooks. I deploy the right one for each workflow.
- **HTTP Request over native nodes for production-grade reliability.** Versioning is a real concern. Vendor nodes get deprecated; raw HTTP doesn't.
- **Migrate platforms when the right shape becomes clearer.** The RAG copywriter engine moved from Google Sheets → Airtable + Pinecone → Supabase pgvector. The PCL ESP layer moved from MailerLite → ConvertKit. The right architecture is whatever's right today, not whatever was right when the project started.

---

<div align="center">

**Shan Naqvi** · automation engineer
[shannaqvi.com](https://shannaqvi.com) · [@shannaqviworld](https://github.com/shannaqviworld)

</div>
