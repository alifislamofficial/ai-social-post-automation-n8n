# AI Social Post Automation — Research → Write → Approve → Publish

> An n8n workflow that researches fresh topics, writes a ready-to-publish post, generates an image, asks you to approve both on Telegram, then publishes to a Facebook Page and logs it. Nothing goes live without a human tapping **Approve**.

![n8n](https://img.shields.io/badge/built%20with-n8n-ea4b71) ![LLM](https://img.shields.io/badge/LLM-OpenAI%20GPT--4.1-412991) ![Images](https://img.shields.io/badge/images-Flux%20Schnell%20(Cloudflare)-f38020) ![Approval](https://img.shields.io/badge/approval-Telegram-26a5e4)

---

## 1. TL;DR

| | |
|---|---|
| **Problem** | Posting consistently takes daily effort: finding a topic, writing, designing an image, avoiding repeats. Fully automatic posting is risky because AI can invent facts or post something off-brand. |
| **Solution** | A scheduled pipeline does the research, writing and image generation. You review a Telegram message and tap ✅ or ❌ on the text, then on the image. Only approved content is published. |
| **Who it's for** | Solo founders, consultants, small agencies and social-media managers who need a steady content flow without a content team. |
| **Business value** | Turns a 30-45 minute daily task into two taps. Built-in duplicate protection, fact-check search, and an audit log of everything published. |
| **Stack** | n8n · OpenAI (GPT-4.1 mini / nano) · Tavily web search · Cloudflare Workers AI (Flux Schnell) · Telegram · Facebook Graph API · Google Sheets |

**Design principle:** *AI drafts, a human decides.* The approval gates are the product, not an afterthought.

---

## 2. Architecture & Data Flow

```mermaid
flowchart TD
    T1[Schedule 09:00] --> C
    T2[Manual run] --> C
    C[Config<br/>chat id, platform, page id,<br/>image size, max retries] --> P[Get past topics<br/>Google Sheet]
    P --> L[Build topic list]
    L --> TG[Topic Generator agent<br/>+ Tavily search]
    TG --> DW[Description Writer agent<br/>+ Tavily fact check]
    DW --> PP[Parse Post<br/>TOPIC and POST fields]
    PP --> V{Valid post?}
    V -- no --> RG1{Retry guard<br/>topic}
    V -- yes --> A1[Telegram: approve post?]
    A1 --> D1{Approved?}
    D1 -- no --> RG1
    RG1 -- under limit --> TG
    RG1 -- limit reached --> N1[Notify: stopped]
    D1 -- yes --> IP[Image Prompt agent]
    IP --> IMG[Cloudflare Flux Schnell]
    IMG -. error .-> N2[Notify: image failed]
    IMG --> A2[Telegram: photo + approve?]
    A2 --> D2{Approved?}
    D2 -- no --> RG2{Retry guard<br/>image}
    RG2 -- under limit --> IP
    RG2 -- limit reached --> N1
    D2 -- yes --> R[Rebuild image file]
    R --> FB[Post to Facebook Page]
    FB -. error .-> N3[Notify: publish failed]
    FB --> LOG[Log to Google Sheet]
    LOG --> OK[Telegram: published ✅]
```

### Step-by-step

1. **Trigger.** A daily schedule (09:00) or a manual run starts the flow.
2. **Config.** One Set node holds every environment value (chat ID, platform, Page ID, image size, retry limit).
3. **Past topics.** The Google Sheet is read **deterministically** and collapsed into a bullet list, so the model can't "forget" to check for repeats.
4. **Topic research.** An agent with a Tavily web-search tool proposes 6-8 fresh, verifiable topics, told not to repeat anything already published.
5. **Writing.** A second agent picks the best remaining topic, verifies claims with search, and writes the post (hook, body, CTA, hashtags) in a strict `TOPIC: / POST:` format. If everything is a repeat it returns `NO_NEW_TOPIC`.
6. **Parse & validate.** A Code node extracts topic and post and rejects malformed or too-short output.
7. **Human approval #1.** Telegram shows the topic and post with ✅/❌ buttons. ❌ restarts topic generation (max N attempts).
8. **Image.** An agent writes one image prompt; Cloudflare's Flux Schnell renders it; Telegram shows the photo for **approval #2**. ❌ regenerates (max N attempts).
9. **Publish.** The image is rebuilt from the generation result and posted with the caption to the Facebook Page.
10. **Log & confirm.** Topic, text, timestamp and Facebook post ID are appended to the sheet; Telegram confirms.

---

## 3. Node-by-Node Breakdown

### Triggers & setup

| Node | Type | Purpose & key details |
|---|---|---|
| **When clicking ‘Execute workflow’** | Manual Trigger | For testing and on-demand posts. |
| **Schedule Trigger (daily 09:00)** | Schedule Trigger | Runs daily; timezone set at workflow level (`Asia/Dhaka`). Delete/disable it for manual-only use. |
| **Config** | Set | `telegramChatId`, `platform`, `facebookPageId`, `graphVersion`, `cloudflareAccountId`, `imageWidth`, `imageHeight`, `maxRetries`. Every later node reads these via `$('Config').first().json.…`. |

### Research & writing

| Node | Type | Purpose & key details |
|---|---|---|
| **Get Past Topics** | Google Sheets (read) | Reads the log. `alwaysOutputData` so an empty sheet doesn't stop the run; 3 retries. |
| **Build Topic List** | Code | Maps `topic` → `- title` bullet list (or `(none yet)`). |
| **Topic Generator** | AI Agent | Input: today's date, platform, past-topics list. Tool: Tavily. Output: topic titles, one per line. Model: GPT-4.1 mini. |
| **Description Writer** | AI Agent | Input: ideas + past topics. Tool: Tavily (fact-check). Output: `TOPIC: …\nPOST:\n…` or `NO_NEW_TOPIC`. Model: GPT-4.1 mini. |
| **Parse Post** | Code | Regex-extracts `topic` and `post`, sets `valid` and `reason` (`bad_format`, `no_new_topic`, `too_short`). |
| **Is Valid Post?** | IF | `valid == true` continues; otherwise goes to the retry guard. |
| **OpenAI Chat Model (Writer)** | Chat model | GPT-4.1 mini for the two writing agents. |
| **Search in Tavily / (fact check)** | Tavily tool | Query is filled by the agent (`$fromAI`), not a fixed string. |

### Approval & image

| Node | Type | Purpose & key details |
|---|---|---|
| **Ask: Approve Post** | Telegram (send & wait) | Sends topic + post with ✅/❌ buttons; pauses the execution until you answer. |
| **Post Approved?** | IF | `data.approved == true`. |
| **Retry Guard: Topic** | IF | `$runIndex < maxRetries` caps how many times the topic loop can repeat. |
| **Notify: Retries Exhausted** | Telegram | Tells you the run stopped, the reason and the execution ID. |
| **Image Prompt** | AI Agent | One ≤80-word prompt in a chosen illustration style; no text, logos or photoreal people. Model: GPT-4.1 nano. |
| **Generate Image (Flux)** | HTTP Request | `POST …/accounts/{id}/ai/run/@cf/black-forest-labs/flux-1-schnell`; random seed; size from Config; 3 retries; error output on. |
| **Image to File** | Convert to File | Base64 `result.image` → binary `post-image.jpg`. |
| **Send Photo** | Telegram | Shows you the image. |
| **Ask: Approve Photo** | Telegram (send & wait) | ✅/❌ on the image. |
| **Photo Approved? / Retry Guard: Image** | IF / IF | ❌ regenerates, capped by `maxRetries`. |
| **Notify: Image Failed** | Telegram | Error branch of the image call. |

### Publish & log

| Node | Type | Purpose & key details |
|---|---|---|
| **Rebuild Image Data** | Set | Re-reads the base64 image from **Generate Image (Flux)**. The binary does not survive the Telegram approval nodes, so it is rebuilt here. |
| **Rebuild Image File** | Convert to File | Base64 → binary again. |
| **Post to Facebook** | HTTP Request | `POST /{version}/{page-id}/photos`, multipart: `message` + `source` (file). Uses a Facebook Graph API **credential**. **No retry** on purpose, since publishing isn't idempotent. |
| **Notify: Publish Failed** | Telegram | Error branch; nothing is logged. |
| **Log to Sheet** | Google Sheets (append) | `topic`, `Description `, `posted_at`, `post_id`. Runs **only after** a successful publish. |
| **Notify: Posted** | Telegram | Confirmation with topic and Post ID. |

---

## 4. Setup & Configuration Guide

### 4.1 Prerequisites

- n8n 1.x or later with AI Agent nodes and the Telegram *Send and Wait* operation.
- OpenAI API key · Tavily API key · Cloudflare account (Workers AI) · Telegram bot · Facebook Page + Meta developer app · Google account.

### 4.2 Google Sheet

One tab, with these header names in row 1:

| `topic` | `Description ` | `posted_at` | `post_id` |
|---|---|---|---|

> `Description ` keeps a trailing space because that is how the original sheet was set up. If you rename it, update the **Log to Sheet** mapping too. `posted_at` and `post_id` are new, so **add those two headers** before the first run.

### 4.3 Credentials

| Credential | Used by | How to get it |
|---|---|---|
| OpenAI API | Both chat-model nodes | platform.openai.com → API keys |
| Tavily API | Both search tools | tavily.com |
| HTTP Bearer Auth (Cloudflare) | Generate Image | Cloudflare dashboard → API tokens, with Workers AI permission |
| Telegram API | All Telegram nodes | Create a bot with @BotFather, copy the token |
| Google Sheets OAuth2 | Get Past Topics, Log to Sheet | n8n Google sign-in |
| **Facebook Graph API** | Post to Facebook | Page access token with permission to publish to the Page (`pages_manage_posts`, `pages_read_engagement`). Use a long-lived Page token. **Never type the token into a node field.** |

### 4.4 Edit the `Config` node

| Field | Example | Where to find it |
|---|---|---|
| `telegramChatId` | `123456789` | Message your bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` and read `chat.id` |
| `platform` | `Facebook Page` | Free text; guides the writing tone |
| `facebookPageId` | `1068…` | Page → About → Page transparency / Meta Business Suite |
| `graphVersion` | `v25.0` | Use a currently supported Graph API version |
| `cloudflareAccountId` | `abc123…` | Cloudflare dashboard → Workers AI (right sidebar) |
| `imageWidth` / `imageHeight` | `1024` | Square suits Facebook/LinkedIn; max about 1 megapixel |
| `maxRetries` | `3` | Max redo attempts per loop |

### 4.5 Run it

1. Select credentials on every node that shows a warning.
2. Click **Execute workflow** (manual trigger). Watch your Telegram.
3. When satisfied, **activate** the workflow so the 09:00 schedule runs.

### 4.6 Testing checklist

- [ ] Empty sheet → run works; topic list shows `(none yet)`.
- [ ] Telegram receives the post with ✅/❌ buttons.
- [ ] ❌ on the post → a new topic is generated; after `maxRetries` rejections you get the "stopped" message (no endless loop).
- [ ] ✅ → image arrives; ❌ → a new image; ✅ → publish.
- [ ] Facebook Page shows the **photo with the caption**.
- [ ] Sheet row has topic, text, timestamp and post ID.
- [ ] Second run does **not** repeat the first topic.
- [ ] Break the Cloudflare token → "Image failed" message, nothing posted.
- [ ] Break the Facebook token → "Publish failed" message, nothing logged.

---

## 5. Limitations & Future Enhancements

### Known limitations

| Limitation | Why it matters | Mitigation today |
|---|---|---|
| **AI can still get facts wrong** | Search-based checking reduces but doesn't eliminate errors. | Mandatory human approval; prompt forbids invented stats, quotes and incidents. |
| **Duplicate check is semantic, by the LLM** | A reworded old topic may slip through. | Past titles are injected into both prompts; roadmap #2 adds embeddings. |
| **Waiting approvals have no timeout** | An ignored Telegram message leaves the execution waiting. | Acceptable for a personal workflow; add a wait limit for production. |
| **Publishing isn't idempotent** | Retrying could double-post, so it's not retried. | Failure is reported on Telegram; check the Page before re-running. |
| **Facebook only** | Original destination. | Platform is a Config value; adding LinkedIn/X is a switch + node (see roadmap). |
| **Rejected topics are not remembered** | A rejected idea can reappear later. | Roadmap #3. |
| **Page tokens expire or get revoked** | Publishing stops. | Notify branch alerts you; use long-lived tokens. |
| **AI-generated imagery** | Platforms may label or require disclosure of AI images. | Prompt favours illustration over photorealism; add a disclosure line if your platform expects one. |

### Roadmap

1. **Multi-platform publishing:** Switch on `platform` → LinkedIn, X, Instagram.
2. **Embedding-based duplicate detection** (vector similarity against past topics).
3. **Log rejected topics** with the reviewer's free-text reason and feed it back into the prompt.
4. **Scheduled publishing:** use Facebook's `scheduled_publish_time` to post at the best hour.
5. **Analytics loop:** pull post insights into the sheet and bias topic selection toward what performs.
6. **Brand voice pack:** few-shot examples of past top posts in the writer prompt.
7. **Brand-kit images:** template overlays, fixed palette and logo placement.
8. **Error workflow** that reports any unhandled failure to Telegram.
9. **Approval timeout** with auto-skip after 24 h.

---

## 6. Repository Layout

```
/
├── post-automation.sanitized.json   # safe-to-share template (placeholders only)
├── README.md
├── CHANGES.md                       # what was fixed vs. the original and why
└── screenshots/                     # canvas, Telegram approval, Facebook result, sheet
```

*Keep your working export (with real IDs) out of the public repo.*
