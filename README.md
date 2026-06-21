# ai-support-deflection
# AI Support Deflection (RAG) — n8n Workflow

An AI customer-support assistant built in [n8n](https://n8n.io/) that answers customer questions **only** from a company's own knowledge base, and automatically escalates anything it isn't sure about — or anything sensitive — to a human.

It's designed for small online businesses drowning in repetitive support questions ("Where's my order?", "How do I return this?", "Do you ship here?"). The assistant handles the routine questions instantly, around the clock, so a human team only deals with the conversations that actually need them.

---

## Why this exists

Support is a cost that grows with every new customer. More customers means more tickets, which means more hours or more hires. This workflow breaks that link: a well-tuned knowledge base can deflect a large share of repetitive questions with no human time, while still routing complaints, refunds, and edge cases to a person.

The core design principle is **safety over cleverness**. The assistant is instructed to answer *only* from retrieved knowledge. If the answer isn't clearly in the knowledge base, or the question involves a complaint, refund, anything emotional, legal, or account-specific, it returns a polite holding reply and notifies a human instead of guessing. A bot that confidently gives wrong answers is worse than no bot — the "I don't know, let me get a human" path is what makes it safe to put in front of real customers.

---

## How it works

The workflow has two independent halves living in one file.

### 1. Build the Knowledge Base (ingestion)

Run once, on demand.

```
Manual Trigger → Sample FAQ Docs → Split Into Documents → Knowledge Base (Insert)
```

The FAQ entries are chunked, converted to embeddings with Google Gemini, and stored in an in-memory vector store keyed as `support_kb`. Replace the contents of the **Sample FAQ Docs** node with the client's real FAQ/policy text and re-run.

### 2. Live Support Chat (answering)

Triggered by an incoming chat message.

```
Customer Chat → Support Agent ──→ Chat Reply (answer back to customer)
                      │
                      └──→ Needs Human? ──(true)──→ Notify Human Agent (email)
```

The **Support Agent** searches the knowledge base via a retrieval tool, then returns a structured response: the answer text, a confidence score, a `needsHuman` flag, and a short reason. Confident answers go straight back to the customer. When `needsHuman` is true, a parallel branch emails the support inbox while the customer still receives a polite holding reply.

---

## Retrieval-Augmented Generation (RAG)

The assistant doesn't rely on the model's general knowledge. It uses RAG:

1. **Ingest** — documentation is chunked and embedded into a vector store.
2. **Retrieve** — an incoming question is embedded and matched against the most relevant chunks.
3. **Generate** — those chunks plus the question go to the model with strict instructions to answer only from the provided context.

This grounding is what keeps answers accurate and prevents the assistant from inventing policies or prices.

---

## Tech stack

| Component | Used for | Cost |
|---|---|---|
| n8n (self-hosted or Cloud) | Orchestration | Free self-hosted |
| Google Gemini (`gemini-2.5-flash`) | Chat / reasoning | Free tier |
| Google Gemini (`text-embedding-004`) | Embeddings | Free tier |
| In-Memory Vector Store | Knowledge base | Free |
| Gmail | Escalation notifications | Free |

The entire workflow can be built, tested, and demoed at near-zero cost.

---

## Setup

### Prerequisites

- A running n8n instance
- A Google Gemini API key ([Google AI Studio](https://aistudio.google.com/))
- A Gmail account connected to n8n (for escalation emails)

### Steps

1. **Import the workflow** into n8n.
2. **Add a Gemini credential.** In n8n: *Credentials → Add → Google Gemini (PaLM) API*, paste your key, and name it `Gemini`. Attach it to the three Gemini nodes (Embeddings Ingest, Embeddings Query, Support Model / KB Tool Model) if not auto-filled.
3. **Connect Gmail** to the **Notify Human Agent** node and set the escalation recipient address.
4. **Build the knowledge base.** Run the **Build Knowledge Base** trigger once. (Re-run after any n8n restart, since the store is in-memory.)
5. **Test the chat** (see below).

---

## Testing

Open the **Customer Chat** node and try two contrasting questions:

| Question | Expected behavior |
|---|---|
| "How long does express shipping take?" | Confident answer pulled from the FAQ. No email. |
| "My order arrived broken, I want a refund." | Polite holding reply in chat **and** an escalation email to the support inbox. |

That contrast — answering what it knows, handing off what it shouldn't touch — demonstrates the whole value of the system.

---

## Customizing for a client

- **Knowledge base:** replace the text in **Sample FAQ Docs** with the client's real FAQs, policies, and past answers.
- **Escalation rules:** edit the **Support Agent** system message to adjust what counts as "needs a human."
- **Channel:** the chat trigger can be swapped for email, a website widget, Telegram, or WhatsApp.

---

## Production notes

- **Persistence:** the in-memory vector store resets when n8n restarts. For production, swap the **Knowledge Base** nodes for a persistent store such as **Supabase / pgvector** so the knowledge base survives restarts. The rest of the workflow is unchanged.
- **Confidence threshold:** tune the escalation logic in the agent prompt to match how cautious the client wants to be.
- **Logging:** add a logging step after the agent to record deflection rate and escalations — useful for reporting ROI to the client.

---

## License

MIT — use freely.
## Video link that how agents work:

https://www.loom.com/share/55616ff8a68e4a5894ddaaa7ba9b8a7d
https://www.loom.com/share/24de2429fe0e4a77a6011e412710aaed


