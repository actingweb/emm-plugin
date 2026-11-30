# Memory Best Practices

Detailed guidance on writing effective memories and understanding what to store.

## How to Write Good Memories

### One Subject, Readable Text

Each memory is about one subject. Write it as plain sentences or a few short bullets in whole words, so it reads clearly later without the conversation it came from. Break unrelated information into separate memories.

- Bad: "sec mtg — uptime > compliance, CTO agrees, revisit Q3"
- Good: "Security leadership puts production uptime ahead of compliance scope, and the CTO agrees. They will revisit it in the third quarter."
- Bad: "SAS, aisle, no red-eyes"
- Good: "Usually flies SAS, prefers an aisle seat and avoids overnight flights."

Keep a memory under about 2,000 characters. Past that it is long for a memory (Emm stores it and says so); a longer text the user wants to keep belongs in the Wiki as a document, when the account has the Wiki, or in several memories, one subject each.

### Searchable Language

Write as if you'll later search for it using natural language:
- "Why did we choose..."
- "What do I think about..."
- "How do I usually..."

Natural language beats shorthand. Avoid abbreviations or internal jargon that you wouldn't use as a search term.

### Include Facts + Reasoning

Best format:
```
Decision or belief
Because / rationale
Optional constraint or context
```

Example: "Chose Postgres over DynamoDB because we need complex joins and the team already knows SQL. Cost is comparable at our scale."

## High-Value Use Cases

### 1. Decisions with Context (Highest ROI)

Store decisions with rationale, not just outcomes.

Examples:
- "Chose vendor X over Y due to SOC2 readiness and EU hosting"
- "Rejected feature A because it conflicted with latency budget"

Why: Prevents re-litigating old decisions and gives future-you instant context.

### 2. Personal Operating Manual

Store how you work best.

Examples:
- "I prefer weekly written updates over ad-hoc Slack pings"
- "I make better decisions with a one-pager + options table"

Why: Helps AI agents adapt to your style across conversations.

### 3. Stakeholder Insights

Store durable signals about people and organizations, not full meeting notes.

Examples:
- "CTO strongly opposed to outsourcing IAM components"
- "Board is sensitive to downtime metrics over cost"

Why: These insights decay slowly but are often forgotten.

### 4. Strategy & Product Breadcrumbs

Capture evolving thinking over time.

Examples:
- "Our ICP prioritizes uptime guarantees over feature breadth"
- "Security buyers respond more to operational risk framing"

Why: Strategy is iterative — memory preserves the trajectory.

## Effective Retrieval Patterns

**Keyword and semantic search:**
- "coffee preferences" (short keywords work best)
- "why did we choose Postgres"
- "decisions about authentication"
- "dietary restrictions"

Combine with category filters for precision: `memory_search(query="in health: allergies")` (the canonical `in <type>: query` syntax — `memory_type` is **not** a parameter on `memory_search`).

**Browse by recency** (no query needed):
- `memory_search(last_n=5)` — 5 most recent memories
- `memory_search(recency_days=7)` — everything from the last week
- `memory_search(last_n=10, recency_days=30)` — up to 10 memories from the last month

Useful for "what have I been working on?" or reviewing recent activity.

**Interpreting search results:**
Each result includes a `relevance_score` (0–100) and a `match_type` (semantic, keyword, or hybrid). A memory that contains only some of your query's words still counts as a keyword hit, scored by the fraction matched. Use these to judge quality:
- Scores >50 are strong matches — quote freely
- Scores 25–50 are plausible — mention tentatively or use as background
- Scores <25 are tangential — drop them; if nothing clears 25, treat the search as empty

**When the preview disagrees with the body.** If a search result's `short_description` contradicts its `full_description` — e.g. preview says "Done:" but the body header says "Ready:" — treat the body as canonical. The preview can lag the body briefly after an external edit (web app, owner-tool flip). Don't log a "server bug" finding off a stale preview; read the body and act on what it says.

## Cross-Referencing Other Memories

When one memory's body refers to another (or to an output / instruction), use the **canonical token** form, not free-text prose:

- Good: "Supersedes `memory_work:40`" or "see `work:40`"
- Bad: "supersedes memory 40", "see memory ID 40"

Why it matters: per-category IDs change when an item is recategorised with `memory_move`. Emm automatically rewrites canonical tokens (`work:40`, `memory:memory_work/40` wiki links, `app/memory#memory_work-40` URLs) across every memory, output, and instruction when an item moves — so a canonical reference stays correct for free. **Prose mentions ("memory 40") carry no category and cannot be rewritten safely** — after a move they silently point at the wrong item. The `memory_move` response returns a `prose_candidates` list of documents that still mention a moved ID in prose so you can fix them by hand, but you avoid the cleanup entirely by writing canonical tokens from the start.

## What NOT to Store

- Full documents or raw meeting transcripts
- Short-lived to-dos or transient reminders
- Information that changes frequently without meaningful signal
- Anything you wouldn't search for in 3–12 months
