# 🤖 Viha AI RAG Bot — Complete Feature Analysis

> **Viha Return Gifts** — A return gift business run on Instagram, selling for weddings, baby showers, corporate events, and functions in Chennai.
>
> Built by **Vimal Kumar** for his wife to automate lead qualification on WhatsApp.

---

## 📌 Executive Summary

This is a **production-grade conversational AI sales agent** that operates on WhatsApp. Customers message the business number, and the AI bot:

- Qualifies leads by collecting 4 key requirements naturally
- Searches products semantically using RAG (vector search)
- Sends product images with prices only to verified buyers
- Silently hands off to the wife/human team with full context
- Sends automated daily/weekly/monthly business reports
- Provides wife with powerful admin commands to manage all leads from her phone

**Result:** Wife only speaks to **qualified leads** with full context already collected. No more chatting with casual browsers.

---

## 🏗️ Architecture Overview

```
Customer (WhatsApp)
        │
        ▼
┌──────────────────────────────────────────────┐
│         Node.js Service (Baileys)            │
│  ─ WhatsApp Web connection                   │
│  ─ Message batching & routing                │
│  ─ Admin command handling                    │
│  ─ Scheduled report cron jobs                │
│  ─ Express web status page                   │
└──────────────┬───────────────────────────────┘
               │ HTTP REST API
               ▼
┌──────────────────────────────────────────────┐
│         Python Service (FastAPI)             │
│  ─ LangGraph conversational agent            │
│  ─ 6 LangChain tools                         │
│  ─ RAG semantic search (pgvector + Jina AI)  │
│  ─ Lead management & analytics               │
│  ─ Conversation lock/unlock/reset            │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│         Supabase (PostgreSQL + pgvector)     │
│  ─ Leads table with status tracking          │
│  ─ Product catalog with variants & pricing   │
│  ─ Product embeddings (768-dim vectors)      │
│  ─ LangGraph conversation checkpoints        │
│  ─ WhatsApp auth session persistence         │
└──────────────────────────────────────────────┘
```

### External Services

| Service | Purpose |
|---|---|
| **Jina AI Embeddings API** | Generate 768-dim embeddings for RAG semantic search (free tier: 1M tokens/month) |
| **Groq (Llama 3.3 70B)** | LLM inference — fast (<3s responses), free tier |
| **Cloudinary** | Product image hosting |
| **LangSmith** | LLM tracing and observability |
| **UptimeRobot** | Keeps both services alive (pings health endpoints every 5 mins) |

### Deployment

Both services deployed on **Render**:
- **Node Service** — Always-on WhatsApp connection
- **Python Service** — FastAPI REST API
- Auth session persisted in Supabase — survives server restarts

---

## 1. 🤖 WhatsApp AI Sales Agent (Core)

### 1.1 WhatsApp Connection

- **Library:** Baileys (`@whiskeysockets/baileys`) — WhatsApp Web automation
- **Auth Persistence:** Session saved to Supabase PostgreSQL — survives server restarts without re-scanning QR
- **Fallback:** File-based auth for local development
- **Auto-Reconnect:** Exponential backoff (5s → 10s → 15s → 20s → 25s), max 5 attempts
- **Grace Period:** After 5 failed attempts, waits 5 minutes before retrying
- **Browser Profile:** Identifies as "VihaReturnGifts" on WhatsApp Web

### 1.2 LangGraph Conversational Agent

- **Framework:** LangGraph with **single conversational agent node**
- **LLM:** Groq Llama 3.3 70B — fast inference under 3 seconds
- **State Management:** PostgreSQL checkpointer — conversation history persists across messages
- **Decision Logic:** LLM autonomously decides which of 6 tools to call based on conversation context

### 1.3 The 6 Tools

| Tool | Purpose | When LLM Calls It |
|---|---|---|
| `save_customer_requirements` | Capture partial requirements incrementally | Whenever customer mentions quantity, budget, location, timeline, occasion, or product interest |
| `get_product_info` | Fetch full product details, sizes, and pricing tiers | Customer asks about a specific product by name |
| `get_all_products_summary` | Get catalog overview | Customer asks "what products do you have?" or checks availability |
| `check_minimum_order` | Validate quantity against product minimum | Customer mentions a specific quantity |
| `search_products_by_requirements` | RAG semantic search + SQL fallback | ONLY when ALL 4 fields (quantity, budget, location, timeline) are collected |
| `trigger_human_handoff` | Signal silent handoff | Customer sends image, asks about delivery, wants to order, or asks for customization |

### 1.4 System Prompt Design

The LLM system prompt is a meticulously crafted instruction set covering:

- **Personality** — Warm, polite, short replies, never pushy
- **4-Fields Gate** — Strict rule to NEVER show prices until all 4 fields collected
- **Natural Collection** — Ask ALL missing fields in one numbered message, never one at a time
- **Search Protocol** — Exact output format required when showing products
- **Handoff Triggers** — Specific conditions for triggering human handoff
- **Availability Queries** — Can answer product availability questions without requiring all 4 fields

---

## 2. 🔒 4-Fields Qualification Gate (Core Business Logic)

**The most important business rule in the system.**

### What It Does

The bot **NEVER** shows product images or prices until the customer provides ALL 4 of these:

1. **Quantity** — How many pieces they need
2. **Budget** — Price per piece in rupees
3. **Location** — Delivery city
4. **Timeline** — When they need it

### Why It Exists

Based on 1.5 years of real business experience — casual enquirers who don't share their requirements rarely convert. This gate ensures wife only follows up with **genuinely interested buyers**.

### How It Works

- When customer expresses interest → bot checks what's already known
- Missing fields are asked **together as a numbered list** in ONE message
- Never asks one field at a time (avoids tedious back-and-forth)
- **Example:** Customer says "need gifts for wedding in Chennai for 100 people"
  → Bot has: quantity=100, location=Chennai
  → Missing: budget, timeline
  → Bot replies: *"Happy to help! 😊 Just need a couple of details: 1. What's your budget per piece? 2. When do you need them?"*

### Exception

**Product availability queries** are answered freely without requiring 4 fields. If a customer asks "Do you have eco-friendly gifts?", bot can answer using the catalog without collecting requirements. These are information queries, not buying intent.

---

## 3. 🧠 RAG Semantic Product Search (V2 Upgrade)

### 3.1 Why RAG?

**V1** used SQL-only search — matches products by exact budget and quantity. Works for straightforward queries but fails for:

- *"Something eco friendly"*
- *"Traditional gifts for Tamil wedding"*
- *"Unique and different under 50 rupees"*

**V2** adds semantic search via RAG (Retrieval-Augmented Generation) to match **customer intent** to product descriptions.

### 3.2 Technical Implementation

```
PRODUCT EMBEDDING (One-time script: embed_products.py)
  Each product name + category + description + enriched keywords
  → Jina AI Embeddings API (768-dim)
  → Stored in product_embeddings table (pgvector)

RUNTIME SEARCH (search_products_by_requirements tool)
  Customer query
  → Jina AI Embeddings API
  → pgvector cosine similarity (<=> operator)
  → Top 20 semantic matches
  → Filter by budget range + quantity range
  → Sort by relevance score
  → Return top 10 products
  → If empty → SQL fallback (exact budget + quantity matching)
```

### 3.3 Semantic Keyword Enrichment

Product descriptions are automatically enriched with domain-specific keywords based on category:

| Category | Keywords Enriched |
|---|---|
| Eco | eco friendly, green, sustainable, environment, plantable |
| Traditional | traditional, ethnic, indian, cultural, festive |
| Religious | religious, god, temple, pooja, spiritual |
| Kids | kids, children, birthday, school, fun, colorful |
| Premium | premium, luxury, high quality, elegant |
| Practical | practical, useful, everyday, functional |

### 3.4 Why Jina AI Instead of Local Model?

- Local sentence-transformers uses ~400MB RAM → exceeds Render free tier (512MB limit) causing OOM crashes
- Jina AI Embeddings API has no local model → RAM stays at ~150MB
- Free tier provides 1M tokens/month — sufficient for current volume

### 3.5 Why pgvector Instead of Dedicated Vector DB?

- Supabase PostgreSQL already has pgvector extension
- No additional infrastructure needed
- Single database for leads, products, embeddings, checkpoints, and auth

---

## 4. 📸 Auto Product Image Delivery

### Flow

1. Bot collects all 4 requirements
2. Calls `search_products_by_requirements` (RAG + SQL)
3. LLM generates requirements summary in exact format:
   ```
   Based on your requirement,
   📦 Number of pieces: [quantity]
   💰 Budget: ₹[budget] per piece
   📍 Delivery location: [location]
   📅 When needed: [timeline]

   Here are some options for you 😊
   ```
4. Node.js service detects `[SEND_PRODUCT_IMAGES_WITH_SUMMARY]` marker
5. Sends requirements summary text
6. Sends each product image with caption: `1. Product Name\n₹Price/piece`
7. Sends closing message: *"Please let us know which one you are interested. We can proceed further."*
8. Wife is alerted silently with full customer requirements

### Error Handling

- If image URL is missing or fetch fails → sends text-only fallback with product name and price
- 1.5-second delay between images to avoid WhatsApp rate limiting
- 2-second delay before closing message for readability

---

## 5. 🔇 Silent Human Handoff

### What Makes It Silent

When the bot hands off to the human team, the **customer receives no indication** that they're being transferred. No "connecting to agent" or "bot handed off" messages. The transition is completely seamless.

### Handoff Triggers

The `trigger_human_handoff` tool is called when the customer:
- Sends an image (detected via `[IMAGE_SENT]` prefix)
- Explicitly asks about delivery address or shipping cost
- Says "I want to place an order" or "confirm my order"
- Requests custom design or bulk customization
- Asks something the LLM cannot handle

### Lock Mechanism

After handoff, the bot **permanently locks** the conversation:
- Bot never responds to that customer again (until manually unlocked)
- Wife can chat with the customer directly from the bot's WhatsApp number
- If wife sends a message to a customer → bot auto-locks that conversation

### Lock Persistence

- Locks are stored in Supabase (survives server restarts)
- In-memory cache for fast lookups
- Lock information includes: who locked it, when, and why

---

## 6. 👩‍💼 Wife Admin Commands

All commands are sent via WhatsApp from the wife's registered number. Commands are case-insensitive.

### Conversation Management

| Command | Function | Example |
|---|---|---|
| `RESET <number>` | Clear all conversation history & lead — bot starts fresh | `RESET 919942463672` |
| `UNLOCK <number>` | Re-enable bot for a previously locked customer | `UNLOCK 919942463672` |
| `LOCK <number>` | Manually silence bot for a specific customer | `LOCK 919942463672` |
| `LOCKED [range]` | Show all conversations wife is handling (locked) | `LOCKED` / `LOCKED 7` |

### Lead Analytics

| Command | Function | Example |
|---|---|---|
| `SUMMARY [range]` | Business overview with counts of leads, products shown, follow-ups needed, locked, incomplete + top locations + conversion rate | `SUMMARY` / `SUMMARY 7` / `SUMMARY 12/02 19/02` |
| `LEADS [days]` | List all leads with name, quantity, budget, location, status, last active | `LEADS` / `LEADS 7` |
| `INFO <number>` | Full customer details including all requirements, last message, conversation history | `INFO 919942463672` |

### Smart Lists

| Command | Function | Example |
|---|---|---|
| `FOLLOWUP [range]` | Customers who saw products but went silent — shows how many days silent | `FOLLOWUP` / `FOLLOWUP 2` |
| `PENDING [range]` | Incomplete conversations — shows which fields are still missing | `PENDING` / `PENDING 7` |
| `HOTLEADS [qty] [range]` | High-volume orders — defaults to ≥100 pieces | `HOTLEADS` / `HOTLEADS 50` |
| `UPCOMING [days]` | Events happening in next N days — shows days remaining | `UPCOMING` / `UPCOMING 30` |

### Help & Status

| Command | Function |
|---|---|
| `STATUS` | Show bot status and all available commands with examples |
| `HELP` | Quick reference of all commands |

### Date Range Syntax

All date-based commands support flexible formats:
- **No argument:** Today only
- **Single number:** Last N days (e.g., `SUMMARY 7`)
- **Two dates:** Custom range (e.g., `SUMMARY 12/02 19/02`)

### Auto-Lock on Wife Interruption

When wife sends any message to a customer:
1. Bot detects the outbound message
2. Automatically locks that customer's conversation
3. Bot will NEVER respond to that customer again (until manually unlocked via `UNLOCK`)
4. Skips locking for wife's own number and bot's own number

### Dynamic Wife LID Learning

The system dynamically learns the wife's WhatsApp LID (Long-term Identifier) on first message. This handles WhatsApp LID changes gracefully by logging a warning to update the environment variable.

---

## 7. ⏰ Automated Business Reports

Four scheduled reports are sent automatically to wife's WhatsApp. All times are **IST (Asia/Kolkata)**.

### ☀️ Morning Briefing — 8:00 AM Daily

A summary of yesterday's activity to start the day:

- **Upcoming Events** (next 10 days) — prioritized for follow-up
- **Customers to Follow Up** — saw products but went silent, with silent duration
- **Incomplete Conversations** — still collecting requirements, with missing fields listed
- **All Clear Message** — if nothing needs attention, sends a positive affirmation instead

### 🌟 Evening Summary — 9:00 PM Daily

End-of-day business overview:

- Total leads today
- Products shown count
- Follow-up pending count
- Wife handling (locked) count
- Incomplete conversations count
- Top locations for today
- Hot leads (≥100 pieces) today
- Customers who need follow-up

### 📅 Weekly Report — Every Monday 8:00 AM

Previous 7 days overview:

- Same metrics as evening summary but for the week
- Hot leads this week
- Weekly performance overview

### 🗓️ Monthly Report — 1st of Month 8:00 AM

Previous full month analysis:

- All standard metrics for the month
- Hot leads this month
- **Conversion Rate** — percentage of leads who saw products (qualification rate)

### Implementation Details

- Uses `node-cron` with timezone set to `Asia/Kolkata`
- Jobs registered only once when WhatsApp connection opens
- All reports fetched via Python API endpoints
- Graceful failure handling — errors logged but don't crash

---

## 8. 🧠 Smart Message Batching

### Why It Exists

Customers often send multiple messages in quick succession. Without batching, the bot would respond to each individually, creating a confusing conversation.

### How It Works

- **First Message:** When a new customer messages, bot waits **60 seconds** before responding
  - This gives the customer time to type their full requirements
  - All messages within 60 seconds are combined into one
- **Subsequent Messages:** After first response, timeout reduces to **10 seconds**
  - Catches follow-up messages typed in quick succession
- All messages in the batch are joined with newlines and sent as one to the LLM

### Benefits

- Customer can type "I need return gifts for wedding 100 pieces in Chennai" as multiple messages
- Bot sees the complete context and responds appropriately
- Prevents fragmented conversation where bot asks for info the customer already gave

---

## 9. 🛡️ Error Handling & Resilience

### LLM API Failure

If the Python service is unreachable or returns an error:
1. Bot sends apology to customer: *"Our team will contact you shortly. Thank you! 🙏"*
2. Wife is alerted immediately with `BOT_ERROR` notification containing the customer number and last message
3. Alert is sent only once per customer to avoid spam

### Image Send Failure

If a product image fails to send:
1. Logs the error
2. Falls back to text-only message with product name and price
3. Adds "(Image temporarily unavailable)" note to caption

### Connection Drops

- Auto-reconnects with exponential backoff
- Clears alerted customers cache on reconnect (allows re-alerting)
- On manual logout from phone: clears auth session from Supabase, restarts fresh

### Crash Protection

- `unhandledRejection` and `uncaughtException` handlers catch errors without crashing
- Startup retry with 15-second delay on failure
- Process gracefully shuts down on SIGINT

### Startup Health Check

On boot, the Node.js service checks LLM API health via a dedicated endpoint and logs the result.

---

## 10. 🗄️ Database Schema (Supabase PostgreSQL)

### leads

Core business table tracking every customer interaction:

| Column | Description |
|---|---|
| `customer_number` | Phone number (primary identifier) |
| `push_name` | WhatsApp display name |
| `quantity` | Pieces needed |
| `budget_per_piece` | Budget per piece in rupees |
| `location` | Delivery city |
| `timeline` | When needed |
| `occasion` | Event type (wedding, birthday, corporate) |
| `product_interest` | Product category interest |
| `status` | `new` → `requirements_collecting` → `products_shown` → `locked` |
| `last_message` | Most recent customer message |
| `event_date` | Parsed event date from timeline |
| `created_at` | First contact timestamp |
| `updated_at` | Last activity timestamp |

### products

Product catalog with:

| Column | Description |
|---|---|
| `name` | Product name |
| `category` | Category (eco, traditional, premium, etc.) |
| `description` | Product description |
| `min_order` | Minimum order quantity |
| `has_variants` | Whether product has variants (size/type/design) |
| `image_url` | Cloudinary hosted image URL |

### product_variants

Variant-level pricing for products with variations:

| Column | Description |
|---|---|
| `product_id` | FK to products |
| `size` | Size variant |
| `type` | Type variant |
| `design_name` | Design name |
| `quantity_range` | Pricing tier range (e.g., "100-250", "500+") |
| `price_per_piece` | Price for this variant at this quantity |
| `is_available` | Availability flag |
| `image_url` | Variant-specific image URL |

### pricing_tiers

Simple tiered pricing for non-variant products:

| Column | Description |
|---|---|
| `product_id` | FK to products |
| `quantity_range` | Quantity range (e.g., "100-250") |
| `price_per_piece` | Price at this tier |

### product_embeddings

Vector storage for RAG:

| Column | Description |
|---|---|
| `product_id` | FK to products |
| `embedding` | 768-dim vector (pgvector) |

### checkpoints / checkpoint_writes / checkpoint_blobs

LangGraph conversation persistence tables managed automatically.

### whatsapp_auth

WhatsApp session persistence:

| Column | Description |
|---|---|
| `id` | Session identifier |
| `creds` | Encrypted credentials |
| `keys` | Encrypted signal keys |
| `phone_number` | Linked phone number |
| `updated_at` | Last sync timestamp |

---

## 11. 🧩 Two-Service Architecture

### Node.js Service Responsibilities

| Responsibility | File |
|---|---|
| WhatsApp Web connection | `core/vihaBot.js` |
| Message routing & batching | `core/vihaBot.js` |
| Auth state management | `core/authStateSupabase.js` |
| LLM API communication | `core/llmClient.js` |
| Admin command handling | `commands/adminCommands.js` |
| Scheduled cron reports | `jobs/scheduledJobs.js` |
| Text/image message sending | `utils/messageHelper.js` |
| Date range parsing | `utils/dateHelper.js` |
| Express web status page | `core/webInterface.js` |

### Python Service Responsibilities

| Responsibility | File |
|---|---|
| FastAPI REST API | `main.py` |
| Chat endpoint (POST /chat) | `api/chat.py` |
| Conversation lock/unlock/reset | `api/conversations.py` |
| Lead listing & info (POST /leads, GET /lead_info) | `api/leads.py` |
| Analytics (summary/pending/followup/hotleads/locked/upcoming) | `api/analytics.py` |
| LangGraph agent | `bot/graph.py`, `bot/nodes.py` |
| 6 LangChain tools | `bot/tools.py` |
| RAG semantic search | `services/rag_service.py` |
| Lead save/update | `services/lead_service.py` |
| Lock management | `services/lock_service.py` |
| Bot state Pydantic models | `models/bot_models.py` |
| One-time product embedding | `scripts/embed_products.py` |
| Database connection | `db/connection.py` |

### API Contract

The two services communicate via REST HTTP:

```
POST /chat              → Main conversation endpoint
POST /lock_conversation → Lock a conversation
POST /unlock_conversation → Unlock a conversation
POST /reset_conversation → Clear conversation + lead
POST /leads             → List leads for last N days
GET  /lead_info/{id}    → Single customer details
POST /summary           → Business overview for date range
POST /pending           → Incomplete conversations
POST /followup          → Silent leads after products shown
POST /hotleads          → High quantity leads
POST /locked            → Locked conversations
POST /upcoming_events   → Events in next N days
```

---

## 12. 📊 Web Status Interface

An Express-based web interface is served alongside the WhatsApp bot:

- **Route:** Root URL of Node.js service
- **Shows:**
  - Bot connection status (Connected/Disconnected)
  - QR code as base64 data URL (for initial pairing)
  - Reconnection attempt count
  - Last connected timestamp
  - Connected phone number (masked)
- **Use:** Primarily for Render health checks and monitoring bot status

---

## 13. 🔐 Security Features

- **Wife Number Verification:** Messages from wife's number are verified via environment variable (`WIFE_NUMBER`) and dynamic LID learning
- **Bot Number Exclusion:** Bot never locks itself out by detecting its own number
- **Conversation Lock Persistence:** Locks stored in both in-memory cache and database for redundancy
- **Admin Command Authorization:** Only registered wife numbers can execute admin commands
- **Group/Broadcast Filtering:** Bot ignores group messages and status broadcasts

---

## 14. 💡 V1 to V2 Evolution

| Feature | V1 | V2 |
|---|---|---|
| **Agent Architecture** | Multiple specialized nodes in fixed pipeline (greeting → intent → extraction → validation → search → recommendation) | Single conversational agent node with 6 tools |
| **Product Search** | SQL filters only (exact budget + quantity) | RAG semantic search + SQL fallback |
| **Semantic Queries** | Not supported — "eco friendly" returns nothing | Supported via pgvector + Jina AI 768-dim embeddings |
| **Unexpected Messages** | May misroute in pipeline | LLM handles naturally with tools |
| **Observability** | None | LangSmith tracing |
| **RAM Usage** | ~150MB | ~150MB (Jina API, no local model) |
| **4 Fields Gate** | ✅ | ✅ |
| **Silent Handoff** | ✅ | ✅ |
| **Price Hidden Until Qualified** | ✅ | ✅ |

---

## 15. 📈 Key Metrics & Performance

- **LLM Response Time:** Under 3 seconds via Groq Llama 3.3 70B
- **RAG Search Time:** ~500ms (embedding generation + pgvector similarity search)
- **RAM Usage:** ~150MB per service (fits comfortably in Render free tier 512MB)
- **Battery Life:** Message batching reduces LLM calls — single call per customer burst
- **Free Tier Sustainability:** Groq free tier + Jina AI 1M tokens/month sufficient for current lead volume

---

## 16. 🎯 Business Impact

The bot achieves these key outcomes for Viha Return Gifts:

1. **Lead Qualification** — Filters out casual browsers automatically
2. **Time Saving** — Wife doesn't spend hours chatting with unqualified leads
3. **Context Preservation** — Every handoff includes full customer requirements
4. **24/7 Availability** — Bot qualifies leads even when wife is sleeping
5. **Data-Driven Decisions** — Automated reports show business trends, top locations, hot leads
6. **Seamless Customer Experience** — No awkward "bot-to-human" transition messages
7. **Scalability** — Handle multiple leads simultaneously without additional staff

---

Generated by Cline (AI code review) — June 2026