# 🎯 Viha AI RAG Bot — Interview Preparation Guide

> Mid-to-Senior AI Engineer interviews. Short, crisp, high-impact answers.
> Mentioned this project in your resume — these are the questions you'll likely get.

---

## 📌 Quick Overview (Have this ready)

> "I built an AI sales assistant for my wife's return gift business. It connects to WhatsApp, uses a LangGraph conversational agent with Groq LLM to qualify leads by collecting 4 requirements (quantity, budget, location, timeline), searches products semantically using RAG with pgvector and Jina AI embeddings, sends product images, and silently hands off qualified leads with full context. The wife manages everything from WhatsApp with admin commands like SUMMARY, LEADS, FOLLOWUP, HOTLEADS — and receives automated daily morning briefings, evening summaries, weekly and monthly reports via cron jobs. Two services: Node.js for WhatsApp, Python for AI. Deployed on Render."

---

# 🐍 PYTHON — Questions & Answers

---

## Q0: Explain the full flow of VihaBot — what happens when a customer messages on WhatsApp, end-to-end with all technologies?

**Answer:** Here's the complete flow with every technology involved:

**Step 1 — Customer sends WhatsApp message**
- They message the business number from their WhatsApp app

**Step 2 — WhatsApp connection (Node.js → Baileys)**
- Our Node.js service runs **Baileys** — an unofficial WhatsApp Web library
- Authentication is persisted in **Supabase PostgreSQL** so the session survives server restarts
- On Render, if the service cold-starts, **UptimeRobot** pings every 5 minutes to keep it warm

**Step 3 — Message routing and batching (Node.js)**
- The incoming message hits `messages.upsert` event in Baileys
- Node.js checks: is this from the wife (admin)? Is the customer locked? Is it from me?
- For customers, messages enter a **batching queue** — first message waits 60 seconds, subsequent ones wait 10 seconds
- Multiple rapid messages are combined into one — reduces LLM calls and gives full context

**Step 4 — HTTP call to Python service (Node.js → axios → FastAPI)**
- After batching timeout, Node.js sends `POST /chat` via **axios** to the Python service
- The Python service runs **FastAPI** — async REST framework

**Step 5 — LangGraph agent processes the message (Python → LangGraph → Groq)**
- FastAPI passes message to **ProductionVihaBot** which wraps **LangGraph**
- LangGraph calls **Groq's Llama 3.3 70B** LLM — inference under 3 seconds
- The system prompt enforces the **4-fields qualification gate**: never show prices until quantity, budget, location, and timeline are all collected

**Step 6 — LLM decides: reply directly or call a tool**
- If the LLM needs data, it calls one of **6 LangChain tools**:
  - `save_customer_requirements` — captures partial requirements (stored in LangGraph state via **PostgreSQL checkpointer**)
  - `get_product_info` — queries **Supabase products table** for specific product details
  - `get_all_products_summary` — lists catalog from **Supabase**
  - `check_minimum_order` — validates quantity against **product_variants/pricing_tiers**
  - `search_products_by_requirements` — triggers **RAG search**: customer query → **Jina AI Embeddings API** (768-dim vector) → **pgvector cosine similarity** in **Supabase** → filter by budget/quantity → sort by relevance → SQL fallback if empty
  - `trigger_human_handoff` — signals silent handoff
- Tool results feed back to the LLM for final response

**Step 7 — Structured response back to Node.js**
- Python returns: `reply` text, `products` array (if any), `needs_handoff` flag, `customer_requirements`
- If products detected, response includes `[SEND_PRODUCT_IMAGES_WITH_SUMMARY]` marker

**Step 8 — Node.js sends response to WhatsApp**
- **Normal reply** → `sendTextMessage()` via Baileys
- **Products to show** → `sendProductImages()` sends requirements summary text → each product image from **Cloudinary** with name/price caption → closing message
- **Handoff needed** → silently locks conversation, alerts wife via WhatsApp with full customer context

**Step 9 — Wife takes over**
- Wife sees alert on her phone with customer requirements
- She chats directly from the bot's WhatsApp number
- When she sends a message → bot auto-detects and **permanently locks** that conversation
- Wife can also use **admin commands** (SUMMARY, LEADS, FOLLOWUP, HOTLEADS, RESET, LOCK, UNLOCK, INFO, UPCOMING) — these hit **FastAPI analytics endpoints** that query **Supabase leads table**

**Step 10 — Automated reports (Node.js → node-cron → FastAPI)**
- **node-cron** with `Asia/Kolkata` timezone triggers 4 reports:
  - 8 AM daily: Morning Briefing (follow-ups + upcoming events)
  - 9 PM daily: Evening Summary (today's leads + hot leads)
  - Monday 8 AM: Weekly Report
  - 1st of month 8 AM: Monthly Report + conversion rate
- Each report calls FastAPI endpoints and sends results to wife's WhatsApp

**All technologies used:**
| Layer | Technologies |
|---|---|
| WhatsApp | Baileys (Node.js library) |
| Backend (Node) | Express, node-cron, axios, pg |
| Backend (Python) | FastAPI, LangGraph, LangChain |
| LLM | Groq (Llama 3.3 70B) |
| Embeddings | Jina AI API (768-dim) |
| Vector Search | pgvector on Supabase PostgreSQL |
| Database | Supabase PostgreSQL (leads, products, embeddings, checkpoints, auth) |
| Images | Cloudinary |
| Monitoring | LangSmith |
| Keep-alive | UptimeRobot |
| Deployment | Render (2 services) |

---

## Q1: Why LangGraph instead of a simple LangChain chain?

**Answer:** I needed **stateful, multi-turn conversations** with tool-calling. A simple chain processes one input → one output without memory. LangGraph gives me:

- **Built-in persistence** via PostgreSQL checkpointer — conversation survives server restarts
- **State management** across turns — customer requirements accumulate over multiple messages
- **Tool execution loop** — LLM calls a tool, gets result, and produces final response in one node

I chose LangGraph over a custom loop because it handles checkpointing, message history, and state serialization out of the box.

---

## Q2: Why single agent node instead of a multi-node pipeline?

**Answer:** V1 had a fixed pipeline (greeting → intent → extraction → validation → search → recommendation). Problems:

- **Every message hit multiple LLM calls** → slow and expensive
- **Rigid routing** — unexpected messages broke the flow
- **Hard to maintain** — adding business logic meant restructuring the pipeline

V2 uses **one conversational agent with 6 tools**. The LLM autonomously decides which tool to call based on context. Benefits:

- **Single LLM call per turn** (plus one more if tool called) → faster
- **Handles any message naturally** — the LLM adapts, not hardcoded routes
- **Easy to update** — just modify the system prompt or add/remove tools

---

## Q3: How does your RAG implementation work end-to-end?

**Answer:** Two phases:

**Indexing (one-time):**
- Run `embed_products.py` which takes each product's name + category + description
- Enriches with domain keywords (e.g., "eco" category gets "green sustainable plantable")
- Calls Jina AI Embeddings API → 768-dim vector
- Stores in `product_embeddings` table using pgvector

**Runtime Search:**
1. Customer query goes to Jina AI → query vector
2. pgvector cosine similarity (`<=>` operator) → top 20 matches
3. Filter by budget range (`0` to `budget_max`) and quantity range (`min_order` check)
4. Sort by relevance score → return top 10
5. If empty → **SQL fallback** using exact budget and quantity filters

**Why RAG over SQL?** SQL can't handle semantic queries like "eco friendly gifts" or "traditional Tamil wedding". RAG matches intent to product descriptions.

---

## Q4: Why Jina AI instead of a local embedding model like sentence-transformers?

**Answer:** Pure infrastructure constraint. Local sentence-transformers uses ~400MB RAM. Render free tier has **512MB limit** — the service was crashing with OOM errors. Jina AI:

- **No local model** → RAM stays at ~150MB
- **Free tier**: 1M tokens/month — sufficient for current volume
- **768-dim embeddings** — good quality for semantic matching

Trade-off: dependency on external API, but worth it for free-tier deployment.

---

## Q5: Why pgvector instead of a dedicated vector database like Pinecone or Weaviate?

**Answer:** **Simplicity and cost.** We already use Supabase PostgreSQL for leads, products, checkpoints, and auth. pgvector is a PostgreSQL extension — zero additional infrastructure. For our scale (hundreds of products, not millions), pgvector's performance is fine. A dedicated vector DB would add operational complexity and cost with no benefit at this scale.

---

## Q6: How does the 4-fields qualification gate work in the prompt?

**Answer:** It's enforced entirely through the **system prompt** — no code logic. The prompt explicitly states:

> "NEVER show product images or prices until customer has answered all 4: quantity, budget, location, timeline"

And critically:

> "ONLY call search_products_by_requirements tool when you have ALL 4 fields. Never call it with missing or assumed values."

The LLM is instructed to ask for **ALL missing fields in ONE numbered message** — never one at a time. This is purely prompt engineering, no validation layer needed. The LLM is smart enough (Llama 3.3 70B) to follow this reliably.

---

## Q7: How did you handle the Tool calling loop in LangGraph?

**Answer:** In my `sales_agent_node`:

```python
# 1. Call LLM with tools
response = llm_with_tools.invoke(messages)

# 2. If tool_calls present → execute each tool
if response.tool_calls:
    for tool_call in response.tool_calls:
        result = execute_tool(tool_call["name"], tool_call["args"])
        tool_results.append(ToolMessage(content=json.dumps(result)))

    # 3. Call LLM again with tool results → get final answer
    final_response = llm_with_tools.invoke(messages + [response] + tool_results)
```

The key insight: **I auto-detect products from tool results** by checking if any tool response contains `image_url` fields. This is more reliable than relying on the LLM to include a special marker in its reply.

---

## Q8: How does `save_customer_requirements` work with partial data?

**Answer:** The tool accepts optional parameters for all fields:

```python
def save_customer_requirements(
    quantity: int = None, budget_max: int = None,
    location: str = None, timeline: str = None,
    occasion: str = None, product_interest: str = None
) -> dict:
```

The instruction to the LLM is: **"Call this whenever customer mentions ANY of these — don't wait for all fields."** This means requirements accumulate across multiple turns via LangGraph's checkpointing. By the time all 4 are collected, the state already has everything.

---

## Q9: How did you handle conversation persistence?

**Answer:** LangGraph's `PostgresSaver` checkpointer — it serializes the entire message history and state to PostgreSQL (`checkpoints`, `checkpoint_writes`, `checkpoint_blobs` tables). I use a connection pool (`psycopg_pool`) with `min_size=1, max_size=3`. Key config:

```python
pool = ConnectionPool(
    conninfo=db_url, min_size=1, max_size=3, timeout=30,
    kwargs={"autocommit": True, "prepare_threshold": None}
)
```

`prepare_threshold=None` disables prepared statements — fixes a compatibility issue with LangGraph's PostgresSaver + Supabase.

---

## Q10: How do you ensure the LLM doesn't hallucinate prices?

**Answer:** Two safeguards:
1. **System prompt** explicitly forbids revealing prices until all 4 fields collected
2. **Tool design** — the `search_products_by_requirements` tool is the only way to get products with prices, and the prompt instructs to never call it without all 4 fields
3. **Python-side check** — if products are detected in tool results, the bot returns `[SEND_PRODUCT_IMAGES_WITH_SUMMARY]` marker. The Node.js service then sends images with captions containing prices. The LLM never writes price text itself.

---

## Q11: How did you evaluate your LLM agent's performance? (EVALS)

**Answer:** My evaluation strategy had three layers:

**Layer 1 — Unit tests on tools:**
I tested each of the 6 tools in isolation — does `search_products_by_requirements` return correct products for a given budget and quantity? Does `check_minimum_order` validate correctly? Tools are deterministic, so this was straightforward pytest.

**Layer 2 — Conversation scenario testing:**
I created 15-20 scripted conversation scenarios covering:
- Happy path: customer gives all 4 fields → products shown → handoff
- Edge cases: customer gives 2 fields → bot must ask for the other 2
- Hard cases: "I want something eco friendly" → should trigger RAG, not SQL
- Abuse cases: customer asks price immediately → bot must not reveal

I ran these through the LangGraph agent and manually verified responses.

**Layer 3 — LangSmith tracing for production monitoring:**
I integrated LangSmith to trace every LLM call in production. This lets me:
- See which tools were called and why
- Catch hallucination cases (e.g., LLM making up prices)
- Measure latency per turn
- Identify conversations where the agent failed

**What I'd add next:** A systematic eval framework using `langsmith` datasets — create golden test cases, run eval batches, track pass/fail rates across prompt changes.

---

## Q12: How did you optimize LLM inference cost and latency? (INFERENCE)

**Answer:** Four strategies:

**1. Groq over OpenAI:** Groq's Llama 3.3 70B runs on LPU hardware — inference under 3 seconds vs 5-8 seconds on OpenAI. And it's free tier for current volume.

**2. Single LLM call per turn:** V1 made multiple LLM calls per message (one per pipeline node). V2 makes one call, plus one more if a tool was called. This cut API costs by 60-70%.

**3. Small system prompt:** My system prompt is ~200 lines but carefully trimmed. I avoid long few-shot examples — the LLM is capable enough with clear instructions. Shorter prompts = faster inference + cheaper tokens.

**4. Message batching at Node.js level:** Multiple customer messages within 10-60 seconds are combined into one LLM call. This prevents redundant "I need 100 pieces" → "ok what's your budget?" → "50 rupees per piece" → three separate LLM calls. Instead, the LLM sees the full context in one shot.

**Key metric:** Average response time is ~3 seconds per customer turn. LLM cost is effectively zero on Groq free tier.

---

## Q13: What security measures did you implement? (SECURITY)

**Answer:** Five layers:

**1. Admin authentication:** Only wife's phone number (set via env variable `WIFE_NUMBER`) can execute admin commands. The system also dynamically learns the wife's WhatsApp LID for reliable identification even after number changes.

**2. Conversation lock mechanism:** After handoff, the bot locks permanently — never responds to that customer until manually unlocked. Lock state is stored in both in-memory cache (fast) and Supabase (persistent). If wife messages a customer, auto-lock triggers immediately.

**3. LLM prompt injection mitigation:** The system prompt explicitly instructs the LLM to never reveal prices or execute sensitive actions based on customer messages. All tools have restricted scope — no tool can modify the product catalog, access other customers' data, or perform destructive operations.

**4. Input validation:** All admin commands validate phone numbers. The `RESET`, `LOCK`, `UNLOCK` commands only operate on valid customer identifiers. API endpoints on Python side validate request schemas using Pydantic models.

**5. Session hijacking prevention:** WhatsApp auth credentials are stored encrypted in Supabase. On each connection, the phone number is saved and validated — if a different phone tries to connect with the same session, it's rejected. On manual phone logout, auth is cleared from Supabase so a fresh QR scan is required.

**What I'd add:** Rate limiting per customer (prevent abuse), input sanitization on customer messages before passing to LLM, and audit logging for all admin commands.

---

## Q14: How would you scale the Python service to handle 50+ concurrent conversations? (SCALABILITY)

**Answer:** Current architecture handles ~10-20 concurrent conversations fine because each is sequential (LangGraph processes one message at a time per thread). For 50+ concurrent:

**Immediate improvements:**

1. **Connection pooling:** I already use `psycopg_pool` with `min_size=1, max_size=3`. For higher concurrency, scale to `max_size=10-20`. Each LangGraph conversation holds a checkpoint connection briefly — not a long-lived connection.

2. **Replace in-memory lock cache with Redis:** Currently, `locked_conversations_cache` is a Python dictionary — lost on service restart. Redis would give:
   - Shared state across multiple Python instances
   - TTL-based auto-unlock (e.g., unlock after 30 days)
   - Atomic operations (no race conditions)

3. **Horizontal scaling:** The Python service is stateless except for the lock cache. With Redis, I can run multiple replicas behind a simple load balancer. Render supports this natively.

4. **Async tool execution:** Currently, LangGraph tools run synchronously (psycopg queries are blocking). Wrapping DB calls with `asyncpg` or using thread pools would improve throughput under load.

**Infrastructure scaling:**
- Move from Render free tier (512MB) to Render Pro ($7/mo, 1GB RAM)
- Add Redis as a managed add-on
- Set up auto-scaling based on CPU/memory thresholds

**Database scaling:**
- Add indexes on `leads.created_at`, `leads.status` for faster analytics queries
- For pgvector at scale (>100K products), add IVFFlat index: `CREATE INDEX ON product_embeddings USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);`
- This reduces search from O(n) to O(log n) with minimal accuracy loss

---

## Q15: How did you monitor and debug LLM behavior in production? (OBSERVABILITY)

**Answer:** I used **LangSmith** as my primary observability tool:

**What LangSmith gives me:**
- Complete trace of every LLM call: prompt sent, response received, which tools were called, execution time
- Latency breakdown: time spent in LLM inference vs tool execution vs network
- Token usage tracking: input tokens, output tokens per conversation
- Run comparison: compare behavior across different prompt versions

**Key things I monitor:**
1. **Tool call frequency** — If `search_products_by_requirements` is called without all 4 fields, that's a prompt violation I need to fix
2. **Handoff rate** — Percentage of conversations ending in handoff. If too low, bot might be over-helping. If too high, bot might be under-qualifying
3. **Response time outliers** — Any turn taking >10 seconds indicates an issue (typically a tool hanging or LLM timeout)
4. **Failed tool executions** — DB connection errors, RAG search failures, etc.

**What I log on the Node.js side:**
- Every incoming message with customer ID and timestamp
- Every admin command executed
- Every error with stack trace
- Connection state changes (connected, disconnected, reconnecting)

**Pro tip:** I added uncaught exception handlers so the Node.js process never crashes silently — every error is logged with context.

---

## Q16: How did you handle the cold start problem on Render? (PERFORMANCE)

**Answer:** Render free tier spins down services after 15 minutes of inactivity. When a new message arrives, both services need to cold start — Python service takes ~10-15 seconds to load LangGraph, LangChain, and psycopg.

**My solutions:**

1. **UptimeRobot pings every 5 minutes:** I configured UptimeRobot to hit both service health endpoints every 5 minutes. This prevents spin-down entirely on Render's free tier. Simple but effective.

2. **Startup health check:** Node.js checks LLM API health on boot before accepting messages. If Python service isn't ready yet, the bot returns a fallback response.

3. **Graceful degradation during cold start:** If Python service is cold-starting (10-15 second delay), Node.js's 60-second message batch window absorbs the latency — the customer doesn't notice because they're still typing their requirements.

4. **Connection pool warming:** On Python service startup, the `psycopg_pool` creates 1 initial connection immediately. This avoids the first request paying the DB connection cost.

**For production:** Render's paid tier keeps the service always warm. But for MVP/free tier, the UptimeRobot trick works perfectly.

---

## Q17: What was the hardest technical challenge and how did you solve it?

**Answer:** **The tool-loop infinite recursion problem.**

In V1, when LLM called a tool and got results, it would sometimes call another tool, then another, without ever producing a final response. This happened when the LLM was uncertain — it kept "checking" things instead of answering.

**Solution:** I restructured the LangGraph node to enforce a **two-phase execution**: one LLM call to decide tools, execute all tools, then one final LLM call to synthesize. No tool calls allowed after the final response.

```python
# Phase 1: LLM decides tools
response = llm_with_tools.invoke(messages)

# Phase 2: Execute all tools
if response.tool_calls:
    tool_results = [execute(tc) for tc in response.tool_calls]
    # Phase 3: LLM synthesizes final answer — NO tool calls allowed here
    final = llm_with_tools.invoke(messages + [response] + tool_results)
```

The graph's `should_continue` function always returns `"end"` after the agent node — no looping back. This fixed the recursion entirely.

**Second challenge:** **RAG returning irrelevant products.** Initial embeddings used only product names. A customer saying "eco friendly" would get random matches because product names don't contain "eco".

**Solution:** I added **semantic keyword enrichment** — for each product category, I append relevant keywords to the embedded text. Eco products get "green sustainable environment plantable" appended. Traditional products get "ethnic indian cultural festive". This dramatically improved search relevance without any model changes.

---

# 🟢 NODE.JS — Questions & Answers

---

## Q18: Why did you use Baileys instead of WhatsApp Business API?

**Answer:** **Cost and accessibility.** WhatsApp Business API requires:
- Facebook Business Verification (can take weeks)
- Approved business account
- Meta charges per conversation (not free)

Baileys is an **unofficial WhatsApp Web client** that works with a regular WhatsApp account. For an MVP serving a small business, this was the fastest path. The auth session is persisted to Supabase so it survives server restarts without re-scanning QR.

**Trade-off:** Risk of being banned by WhatsApp (low risk at our volume), no official API guarantees.

---

## Q19: Explain your message batching strategy.

**Answer:** Customers often type requirements across multiple messages. Without batching, the bot would respond to each individually:

```javascript
// First message from customer → wait 60 seconds
// Subsequent messages → wait 10 seconds
// Combine all messages in batch → single LLM call
```

**Why 60 seconds for first message?** A new customer typically types their full requirement (quantity, budget, etc.) across 2-3 messages within a minute. Waiting 60 seconds lets them finish before the bot responds.

**Why 10 seconds after that?** Subsequent messages are usually clarifications or answers to bot's questions — shorter window.

**Benefit:** Reduces LLM calls, gives bot full context for better responses.

---

## Q20: How does the silent handoff + auto-lock work?

**Answer:** Three mechanisms:

1. **After products shown:** Bot sends `[SEND_PRODUCT_IMAGES_WITH_SUMMARY]` → Node.js sends images → alerts wife with customer details → bot stays silent for future messages from that customer

2. **When wife sends any message to customer:** Bot detects `isFromMe=true` and `isAdmin=false` → automatically locks that customer → bot never responds again

3. **Admin commands:** Wife can manually `LOCK`, `UNLOCK`, or `RESET` any customer

Locks are stored in both an **in-memory Set** (fast lookups) and **Supabase** (persistence across restarts). The Python service checks lock status before every chat response.

---

## Q21: How did you handle WhatsApp auth persistence for Render deployments?

**Answer:** Two strategies based on environment:

**Production (Render):** I store WhatsApp credentials and signal keys in a `whatsapp_auth` table in Supabase:
```javascript
const { state, saveCreds, savePhoneNumber } = await useSupabaseAuthState(SUPABASE_DB_URL);
```

**Development:** Standard file-based auth (`useMultiFileAuthState`) saves to `auth_info/` folder.

On every `connection.update` event with `connection='open'`, I save the phone number to the database and lock the session — prevents a different phone from hijacking the session.

On manual logout (`DisconnectReason.loggedOut`), I clear the Supabase auth records so a fresh QR scan is needed.

---

## Q22: How do admin commands get routed?

**Answer:** Simple prefix matching in `handleAdminCommand()`:

```javascript
if (msgUpper.startsWith('RESET '))   return handleReset(...);
if (msgUpper.startsWith('SUMMARY'))  return handleSummary(...);
if (msgUpper === 'HELP')             return handleHelp(...);
```

Each handler makes an HTTP call to the Python service's corresponding endpoint. The pattern is straightforward — no command framework needed for 12 commands. I support both `COMMAND` and `/COMMAND` syntax (slash prefix for mobile convenience).

A critical detail: **commands work in any case** — "Reset", "RESET", "reset" all work. I convert to uppercase for matching.

---

## Q23: How did you handle the case where the LLM API is down?

**Answer:** Graceful degradation:

1. Node.js calls Python's `/chat` endpoint
2. If the HTTP call fails or returns error → Node.js catches it
3. Sends apology to customer: *"Our team will contact you shortly"*
4. Alerts wife with `BOT_ERROR` notification containing customer number and last message
5. Alert sent **only once per customer** (tracked in `alertedCustomers` Set) to avoid spamming wife

Also, on startup I check LLM API health via `checkLLMHealth()` and log the result — so I know before the first customer message if something is down.

---

## Q24: How do the cron jobs handle timezone for IST?

**Answer:** `node-cron` supports timezone option:

```javascript
cron.schedule('0 8 * * *', handler, { timezone: 'Asia/Kolkata' });
```

This ensures 8:00 AM IST regardless of server timezone. Since Render servers may be in UTC, this is critical. The four scheduled reports are:

| Time (IST) | Report | Purpose |
|---|---|---|
| 8:00 AM daily | Morning Briefing | Follow-ups + upcoming events |
| 9:00 PM daily | Evening Summary | Today's leads + hot leads |
| Monday 8:00 AM | Weekly Report | 7-day overview |
| 1st of month 8:00 AM | Monthly Report | Full month + conversion rate |

Jobs are registered only **once** (guarded by `jobsRegistered` flag) when WhatsApp connects — prevents duplicate registrations on reconnect.

---

## Q25: What happens when wife sends a message to a customer?

**Answer:** The bot detects `isFromMe=true` + `isAdmin=false` (customer number is not wife's number) and:

1. **Locks the conversation** via API call to Python service
2. Adds to `lockedConversationsCache` (in-memory Set)
3. Removes from `alertedCustomers` (so if somehow bot responds later, wife gets re-alerted)
4. **Bot never responds to that customer again** (checked on every incoming message)

This is the **auto-lock on wife interruption** feature — ensures bot never interferes after wife starts a personal conversation.

---

## Q26: Why two services instead of one monolith?

**Answer:** **Ecosystem constraints.** Baileys (WhatsApp Web) is Node.js native. LangChain/LangGraph is Python native. Rather than fighting either ecosystem:

- **Node.js** → WhatsApp connection, message routing, cron jobs, admin commands
- **Python** → AI agent, LLM calls, RAG search, lead management
- **Communication** → REST HTTP between them

Clean separation with clear API contracts. Each service can be scaled independently. Also keeps the AI logic testable without needing a WhatsApp connection.

The downside is network latency for each chat request, but since both services are on Render in the same region, it's negligible.

---

# 🏗️ ARCHITECTURE & DESIGN — Questions & Answers

---

## Q27: Explain the end-to-end message flow.

**Answer:**

```
1. Customer sends WhatsApp message
2. Baileys emits messages.upsert event
3. Node.js checks: is it admin? is it from me? is it locked?
4. If customer → add to message batch queue (60s/10s timeout)
5. After timeout → HTTP POST /chat to Python service
6. Python: LangGraph agent receives message
7. LLM decides: reply directly or call a tool
8. If tool called → execute → feed result back to LLM → get final reply
9. Python returns structured response to Node.js
10. Node.js checks response:
    - [SEND_PRODUCT_IMAGES_WITH_SUMMARY] → send images + alert wife
    - needs_handoff → silent handoff + alert wife
    - normal reply → send text message
11. Node.js sends WhatsApp message to customer
```

Total latency: ~3-5 seconds per turn (LLM inference + network + RAG search).

---

## Q28: What would you improve if you had more time/resources?

**Answer:** Five improvements:

1. **Move to WhatsApp Business API** — official integration, higher reliability, no ban risk
2. **Fine-tune a smaller model** — replace Groq with a fine-tuned Llama 3.1 8B for cheaper inference and lower latency
3. **Add voice notes** — many Indian customers prefer voice messages. Transcribe via Whisper API, process through agent
4. **Order management** — after handoff, track order status, delivery tracking, payment confirmation
5. **Multi-language support** — support Tamil and Hindi using the LLM's multilingual capability

---

## Q29: How would you scale this to handle 1000+ leads per day?

**Answer:** Current architecture would handle it, but with these bottlenecks:

1. **Single WhatsApp connection** — Baileys with one phone can handle maybe ~100 conversations/day before rate limiting. Solution: multiple WhatsApp numbers with a load balancer
2. **Single LangGraph instance** — Python service is synchronous per request. Solution: horizontal scaling with multiple Python service instances + Redis for state (instead of in-memory lock cache)
3. **pgvector at scale** — with millions of products, need approximate nearest neighbor (ANN) indexes instead of exact cosine similarity
4. **Rate limiting** — add Redis-based rate limiting per customer to prevent abuse

For current volume (~10-20 leads/day), the current architecture is more than sufficient.

---

## Q30: You mentioned planning a multi-agent system — where would you add agents, how would you orchestrate them, and what pattern would you use? Will it improve inference speed, correctness, and reduce hallucinations?

**Answer:** This is a great design question. Let me break it down honestly.

### Where to Add Agents

In the current single-agent architecture, the LLM handles everything — greeting, requirements collection, product search, handoff. A multi-agent system would **split these responsibilities** into specialized agents:

| Agent | Responsibility | Current Tool Equivalent |
|---|---|---|
| **Triage Agent** | Classify intent: new lead, product query, order request, chit-chat | System prompt routing |
| **Requirements Collector Agent** | Collect 4 fields naturally, validate each, ask for missing ones | `save_customer_requirements` tool |
| **Product Search Agent** | RAG search + SQL fallback, rank results, recommend | `search_products_by_requirements` tool |
| **Quality Checker Agent** | Verify all 4 fields collected before allowing product display | Currently prompt-enforced |
| **Handoff Agent** | Trigger silent handoff, lock conversation, alert wife | `trigger_human_handoff` tool |
| **Analytics Agent** | Generate summaries, follow-up lists, hot leads | Currently FastAPI endpoints |

### Orchestration Pattern: Supervisor + Specialists

The best pattern for this use case is **Supervisor (Router) + Specialist Agents**:

```
Customer Message
       │
       ▼
┌──────────────────┐
│   Triage Agent   │  ← Classifies intent (lightweight classifier, not full LLM)
│  (Router/Supervisor) │
└──────┬───────────┘
       │
       ├── "new_lead" ──────────► Requirements Collector Agent
       ├── "product_query" ─────► Product Search Agent
       ├── "order_request" ─────► Handoff Agent
       ├── "admin_command" ─────► Analytics Agent
       └── "chitchat" ──────────► General Response Agent
```

**How orchestration works:**
1. **Triage Agent** (could be a small/fast model like Llama 3.1 8B or even a classifier) receives the message
2. It routes to the appropriate specialist agent
3. The specialist agent handles the task with its own focused system prompt and tools
4. Results flow back through the supervisor for final response formatting

### Will It Actually Improve Things?

**Honest assessment — it's a trade-off:**

| Aspect | Single Agent (Current) | Multi-Agent (Proposed) |
|---|---|---|
| **Inference Speed** | ✅ Faster — 1-2 LLM calls per turn | ❌ Slower — 2-3 LLM calls per turn (triage + specialist + maybe validation) |
| **Correctness** | ❌ Can drift — one prompt tries to cover all scenarios | ✅ Better — each agent has a focused, narrow prompt |
| **Hallucination** | ❌ Higher risk — LLM might call wrong tool or make up data | ✅ Lower risk — specialist agents have strict boundaries |
| **Maintainability** | ❌ Harder — one massive system prompt | ✅ Easier — update one agent without affecting others |
| **Cost** | ✅ Lower — fewer LLM calls | ❌ Higher — more LLM calls per turn |
| **Latency** | ✅ ~3 seconds | ❌ ~4-6 seconds (sequential agent calls) |

### My Recommendation for This Use Case

**Don't go full multi-agent.** Instead, use a **hybrid approach**:

1. **Keep the single conversational agent** for the main sales flow (greeting → collect requirements → show products → handoff). This flow is linear and works well with one agent.

2. **Add a parallel Quality Checker agent** that runs AFTER the main agent but BEFORE sending the response. This agent's only job: verify the main agent didn't hallucinate prices, didn't call tools with wrong parameters, and all 4 fields are actually collected. If it detects an issue, it can trigger a correction.

3. **Use a lightweight classifier for triage** — a small model (or even regex + keyword matching) to detect if the message is an admin command, a product query, or a new lead. This is cheap and fast.

**Why this hybrid approach wins:**
- Main flow stays fast (1-2 LLM calls)
- Quality checker catches hallucinations without slowing the main flow
- Triage classifier is near-instant (not an LLM call)
- You get the correctness benefits of multi-agent without the latency penalty

### Concrete Architecture

```
Customer Message
       │
       ▼
┌──────────────────┐
│  Triage Classifier│  ← Lightweight (regex + small model)
│  (not an LLM)    │      Detects: admin command? product query? new lead?
└──────┬───────────┘
       │
       ▼
┌──────────────────────────────────────┐
│     Main Sales Agent (single LLM)    │  ← Current LangGraph agent, unchanged
│  Collects requirements, calls tools, │
│  shows products, triggers handoff    │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│     Quality Checker Agent            │  ← NEW: Small, fast LLM
│  Verifies: no hallucinated prices?   │      Runs in parallel or after
│  All 4 fields collected?             │      Only flags issues, doesn't block
│  Correct tool called?                │
└──────────────┬───────────────────────┘
               │
               ▼
         Response to customer
```

### Key Insight

**Multi-agent doesn't automatically mean better.** For a linear sales flow like this, a single well-prompted agent with tools is often optimal. The real value of multi-agent comes when you have:
- Multiple distinct conversation paths (not just one flow)
- Need for specialized knowledge domains
- Compliance/validation requirements

For Viha Bot, the **Quality Checker** pattern gives you 80% of the correctness benefit with only 10% of the latency cost. That's the smart engineering choice.

---

## 📝 Quick Reference — Key Technical Terms

| Term | Simple Explanation |
|---|---|
| **LangGraph** | LangChain's framework for building stateful, multi-turn AI agents with cycles/tools |
| **pgvector** | PostgreSQL extension that adds vector similarity search (cosine, L2, inner product) |
| **Jina AI** | External API that converts text to 768-dimension vector embeddings |
| **RAG** | Retrieval-Augmented Generation — search relevant documents, then LLM answers based on them |
| **Baileys** | Unofficial WhatsApp Web library for Node.js |
| **Checkpointer** | LangGraph component that saves/restores conversation state from a database |
| **Cosine Similarity** | Measures how similar two vectors are (1.0 = identical, 0 = unrelated) |
| **Groq** | Cloud provider for ultra-fast LLM inference (Llama models) |
| **pgvector `<=>`** | PostgreSQL operator for cosine distance between vectors |

---

> **Pro tip:** For each question, start with A SINGLE SENTENCE that directly answers it, then expand with 2-3 supporting points. Interviewers appreciate concise, structured answers.
>
> Example: *"We chose pgvector because we already used Supabase PostgreSQL and didn't want additional infrastructure. It handles our scale of hundreds of products easily. For millions of products, we'd consider Pinecone."*

---

Generated for Vimal Kumar — Viha AI RAG Bot Interview Prep