# Wasslago — Interactive Mockup + Automation

Built by **OussamaLabs** for Wasslago (wasslago.com). Brand matched to the live site
(indigo/violet `#4f39f6` / `#7c4dff` on white, spiral mark).

| File | What it is |
|------|------------|
| `index.html` | A single premium **phone-framed mockup** of the Wasslago mobile experience — working hamburger menu, a **live AI chat widget** (wired to your n8n), and a **booking flow** with a real automation hook. **FR / AR / EN** toggle (Arabic flips to RTL). Open in any browser. |
| `wasslago-chatbot.n8n.json` | The **chat assistant** workflow (Chat Trigger → AI Agent + **OpenAI gpt-4o-mini** + memory). Matches the live chat the widget calls. |
| `wasslago-booking-automation.n8n.json` | The **booking automation** — webhook → confirmation email + Google Calendar invite + translator notification. Makes the demo's automation panel real. |
| `knowledge-base.md` | The assistant's source of truth (baked into the chat agent's system prompt). |

---

## 1. The mockup — `index.html`

**Double-click it** (or drag into a browser). Works offline; on a phone it's full-screen.

- **Tap the hamburger** → menu opens with both CTAs (the flaw from the email, fixed).
- **Tap the chat bubble** → the assistant greets, qualifies you (client or translator), routes you. It talks to your **live n8n** (see §3); if the webhook is unreachable it falls back to a built-in scripted flow so the demo never breaks.
- **Tap "Find a Translator"** → booking: languages → matched translators → time slot → confirmation. The confirmation reveals a **"what just happened automatically"** panel. **Sandbox by default:** without `?live=1` nothing is sent (booking is simulated, badge reads "Demo mode — simulated"; chat uses scripted answers). Open the page with **`?live=1`** to call the n8n workflows; with `CONFIG.BOOKING_URL` set (§4) it shows a green **LIVE** badge and the emails/calendar invite are real.
- **FR / AR / EN** toggle, top-right. Arabic switches the whole page to right-to-left.

Config lives at the top of the `<script>` in `index.html`:
```js
const CONFIG = {
  USE_API: true,
  CHAT_URL: 'https://oussama19.app.n8n.cloud/webhook/wasslago-chat/chat', // your live chat
  BOOKING_URL: '',  // paste the booking workflow's Production URL here (§4)
};
```

---

## 2. The chat workflow — `wasslago-chatbot.n8n.json`

> **Heads up:** your current live chat endpoint returns **HTTP 500 ("Error in workflow")** — so the
> page has only ever shown its built-in fallback. CORS is fine; the workflow itself is erroring
> (most likely the OpenAI node/credential after the switch). **Re-import this corrected workflow** to fix it.

Steps: `Workflows → Import from File` → open the **OpenAI Chat Model** node → attach your **OpenAI API
credential** (model `gpt-4o-mini`, cheap) → **Save** → toggle **Active**. The **entire knowledge base**
(incl. the 0.30 DZD/word pricing) lives in the agent's *System Message* — edit there, or update
`knowledge-base.md` and paste it back.

Even while the workflow is down, **the page answers correctly from its own knowledge** (real pricing,
official/stamped, turnaround, payment, languages, real-time chat), so the demo is always accurate.

### CORS (already OK for you)
Both your endpoints already respond cross-origin in testing. If you ever move domains and see
*"Failed to fetch"*, set the trigger/webhook node's **Allowed Origins** to `*` (or your domain).

---

## 3. How the widget talks to n8n
The widget POSTs to `CHAT_URL`:
```json
{ "action": "sendMessage", "sessionId": "wg_xxx", "chatInput": "user text" }
```
and reads `{ "output": "assistant reply" }`. That's exactly the n8n Chat Trigger contract — no glue
code needed. **Is this efficient?** Yes: one webhook call → one Agent (OpenAI gpt-4o-mini) call per message,
with a 12-turn memory window. The only operational knob is the CORS setting above.

---

## 4. The booking automation — `wasslago-booking-automation.n8n.json`

Makes the automation panel real. **Already wired** in the demo — `CONFIG.BOOKING_URL` points at
`https://oussama19.app.n8n.cloud/webhook/wasslago-booking`, which returns **200** and runs an execution.
Import this workflow, then:
1. Attach a **Gmail** credential to both email nodes and a **Google Calendar** credential to the calendar node.
2. In **Normalize booking**, set the translator's real email (placeholder = `translator@wasslago.com`).
3. **Save → Active.**

The page POSTs as `text/plain` (a "simple" request → no CORS preflight), so the call always reaches the
webhook. The **Normalize booking** Code node parses both `text/plain` and JSON bodies. On a 200 the demo
shows a green **LIVE** badge on the automation panel.

Flow: `Webhook → normalize → (client email • calendar invite • translator email) → respond`.
CORS is preset to `*` on the webhook so the page can call it. The page POSTs:
```json
{ "event":"booking_confirmed", "clientEmail":"…", "pair":"AR → FR",
  "document":"Certificate", "slot":"Tomorrow 09:00",
  "translatorName":"Amina K.", "translatorLangs":"AR ↔ FR" }
```

---

## Notes
- Brand tokens are CSS variables at the top of `index.html` — recolor in one place.
- Chat model in the n8n workflow JSON is OpenAI `gpt-4o-mini`; swap as you like.
- API keys never live in the page — the live chat goes through n8n, which holds the credential server-side.

**OussamaLabs** · Oussama G · +213 659 86 65 17
