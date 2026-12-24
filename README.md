# FlowBench AI — Free Workflow Starter Pack (4/4 Importable)

Four working n8n workflows built for small businesses. Zero community plugins required — every workflow uses built-in core nodes and includes a **$0 workaround** on the canvas.

## What's Inside

| File | What It Does | Real Catch + $0 Workaround |
| :--- | :--- | :--- |
| `01-n8n-video-pack-generator.json` | Generates structured video content packs from a topic | Swap in OpenRouter free models or local Ollama for $0 runs |
| `02-systeme-lead-capture.json` | Systeme.io opt-in webhook → Google Sheets log + Gmail alert | Bypasses Systeme.io's 1-rule free limit by fanning out in n8n |
| `03-focus-block-task-sync.json` | Converts incoming tasks into scheduled deep-work calendar blocks | Defaults to $0 Google Calendar blocking; toggle `use_reclaim: true` for Reclaim.ai |
| `04-brief-to-deck-pipeline.json` | Turns a raw project brief into Gamma-ready `---` slide Markdown via email | Works on Gamma's free plan via Paste-in-Text without paying for the Gamma API |

## Quick Import (2 Minutes)

1. Open n8n (self-hosted or Cloud) and create a blank workflow.
2. Click the top-right **`...` menu → Import from File** and select any `.json` file above.
3. Read the **Setup Note** sticky on the canvas, swap any `REPLACE_WITH_*` placeholders, connect your credentials, and toggle **Active**.

## Test Payloads (Paste into Terminal or Postman)

Replace `YOUR_N8N_WEBHOOK_URL` with the Test URL from each Webhook node:

**Workflow 02 (Lead Capture):**
```bash
curl -X POST YOUR_N8N_WEBHOOK_URL \
  -H "Content-Type: application/json" \
  -d '{"email":"alex@acmecorp.com","first_name":"Alex","source":"Starter Pack Test","tags":"lead"}'
```
Expected: one new row in your `Leads` sheet tab + a Gmail alert. The sheet needs a header row: `Timestamp, Email, First Name, Source, Tags`.

**Workflow 03 (Focus Block):**
```bash
curl -X POST YOUR_N8N_WEBHOOK_URL \
  -H "Content-Type: application/json" \
  -d '{"title":"Write proposal","duration_minutes":90,"priority":"P1","notes":"Starter Pack Test"}'
```
Expected: a `[Focus] Write proposal` event on your Google Calendar, next weekday 09:00 UTC. Add `"use_reclaim": true` only after replacing the Reclaim API key placeholder.

**Workflow 04 (Brief to Deck):**
```bash
curl -X POST YOUR_N8N_WEBHOOK_URL \
  -H "Content-Type: application/json" \
  -d '{"client_name":"Acme Corp","topic":"Automation Proposal","audience":"Operations managers","slide_count":8,"raw_brief":"We lose 6 hours a week copying leads between tools. Propose a 3-step automation with time savings and next steps.","recipient_email":"you@example.com"}'
```
Expected: an email containing Gamma-ready Markdown. In Gamma: **Create New → Paste in text → Card-by-card**. Note: the default model (`openai/gpt-4o-mini`) is paid on OpenRouter — swap in a `:free` model or local Ollama for a true $0 run.

## Honest Limits

- **02** has no duplicate protection and no webhook authentication — anyone with the URL can post a lead. Fine for a starter; add a secret header check before production use.
- **03** Reclaim.ai path is wired to Reclaim's API shape but untested against a live paid account; the Google Calendar path is the verified $0 default.
- **04** output quality depends on the model you plug in; always review slides before sending to a client.
- API keys live in node headers in 03/04. **Never share an exported workflow containing your real key.**

## Support

Guides and videos: https://flowbenchai.pages.dev
Built by FlowBench AI — practical AI/no-code systems for small businesses, with the real catch stated up front.

## The Tools, Explained in Plain Words

### n8n — the engine all four workflows run in
n8n is a free, open-source automation builder. Think of it as a set of connected blocks: something happens (a form is submitted, a webhook fires), and n8n passes that data block to block — clean it, check it, save it, email it. You can run it free on your own computer (self-hosted) or pay for n8n Cloud. Every workflow in this pack uses only n8n's built-in blocks, so there is nothing extra to install. Import a file, connect your accounts, flip it Active.

### Systeme.io — funnels and email on a free plan
Systeme.io is an all-in-one marketing tool: landing pages, opt-in forms, email campaigns, and simple automation rules. Its free plan is unusually generous (up to 2,000 contacts), which is why Workflow 02 starts there. The catch: the free plan allows only **one automation rule**, so instead of spending that rule on one action, Workflow 02 sends a single webhook to n8n and lets n8n fan out to Sheets, Gmail, and anything else — unlimited actions for $0.

### Make — visual automation with credits
Make (formerly Integromat) connects apps with drag-and-drop scenarios: a trigger module, then action modules. It is easier to learn than n8n but runs on **credits** — every module run costs credits, and the free plan includes 1,000/month. In our Video #2 test, one lead run used 3 credits. Make is the right start when you want speed; n8n is where you move when credit math starts to hurt.

### Google Sheets + Gmail — the free database and doorbell
Workflow 02 logs every lead into a Google Sheet (your free, searchable lead list — no CRM subscription) and sends a Gmail alert so a human actually sees the lead within seconds. Sheets is not a real CRM at scale, but for a small team capturing its first leads it beats paying for one, and every other tool can read a Sheet later.

### Reclaim.ai + Google Calendar — protecting focus time
Reclaim.ai is a smart calendar assistant that auto-schedules tasks into your free slots and defends focus blocks. Its free tier limits how many calendars/tasks sync. Workflow 03 defaults to plain Google Calendar blocking ($0, works today) and only calls Reclaim's API if you flip `use_reclaim: true` — so you get protected deep-work time now and can upgrade later without rebuilding.

### Gamma — decks without design work
Gamma turns text into polished presentation cards. Its API is a paid feature, but the free plan accepts pasted Markdown and splits it into cards on `---` lines. Workflow 04 generates exactly that format from a raw client brief and emails it to you — paste into Gamma, choose Card-by-card, done. You get 95% of the API speed on the free plan.

### OpenRouter / Ollama — the AI model behind Workflows 01 and 04
OpenRouter is one API key that reaches many AI models, including free ones (filter by "Free" at openrouter.ai/models). Ollama runs models locally on your own machine for $0 per run, at the cost of your computer's speed. Workflow 01 (video packs) and 04 (deck outlines) both let you swap the model — start free, upgrade only when output quality pays for itself.

### Which workflow should you run first?
- Capturing leads from a page? **02** — money-adjacent, five-minute setup.
- Losing deep-work time to meetings? **03**.
- Sending client proposals/decks weekly? **04**.
- Publishing tutorial videos? **01**.
