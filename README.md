# AI email automation, the safe way (n8n + Claude + Gmail)

Lab from the It's Lucho video about automating a support inbox with AI.
An n8n workflow reads the support email of a made-up coffee shop, classifies each message with Claude and answers on its own **only the low-risk ones**. Who gets a reply, what goes out and what waits for a person is decided by rules that are not AI.

*Laboratorio del video de It's Lucho sobre automatizar el correo con IA de forma segura. La tienda (Acme Coffee), las preguntas frecuentes y los correos son inventados. Úsalo con una cuenta de Gmail de prueba, nunca con tu correo personal.*

- 🎬 Video: https://www.youtube.com/watch?v=AwsIS-nH-t0 (YouTube, in Spanish)
- 📖 Written guide: https://www.itslucho.com/writing/ai-email-automation-n8n-gmail/ (English) · https://www.itslucho.com/es/writing/automatizar-correo-ia-n8n-gmail/ (Español)
- ▶️ It's Lucho on YouTube: https://www.youtube.com/@itslucho_com
- 🌐 https://www.itslucho.com

## What it does

```
Gmail Trigger → Rules (no AI) → Sender check → Text Classifier (Claude)
                    │                │              ├─ FAQ ─────────── Write FAQ reply → Check reply (no AI) → Reply
                    │                │              ├─ Order status ┐
                    │                │              ├─ Billing      ├─ Acknowledge (fixed template) → Draft for me
                    │                │              ├─ Complaint    │
                    │                │              ├─ Other ───────┘
                    │                │              └─ Suspicious ──── no reply → alert
                    │                └─ not verified → Draft for me (nothing automatic)
                    └─ automatic reply, list, bulk, no-reply → ignored
Every email ends with a Gmail label, marked as read, and one row in the email_log data table.
```

| Label | What happened |
|---|---|
| `AI/Replied` | FAQ question, answered with the shop's FAQ text, after passing **Check reply** |
| `AI/Draft` | Fixed acknowledgment to the customer + a draft waiting for a person |
| `AI/Ignored` | Automatic reply, mailing list, bulk email or no-reply sender. Nothing sent |
| `AI/Unverified` | DMARC did not pass, or `Reply-To` is different from the sender. Draft only |
| `AI/Suspicious` | Asks for data, passwords or payments, or has instructions for the assistant. No reply, alert sent |

The six controls:

1. **The AI only classifies.** Its only output is one of five categories (or "other"). No tools.
2. **It answers alone only the FAQ**, with the text in [`faq/acme-coffee-faq.md`](faq/acme-coffee-faq.md). If the answer is not there, it returns `NO_ANSWER` and the email goes to a person.
3. **Check reply** (code, no AI) stops any reply with links outside the shop's domain, phone numbers, email addresses or more than 900 characters.
4. **Never to automatic replies** (RFC 3834), and one automatic reply per sender every 24 hours.
5. **Only verified senders**: `dmarc=pass` and no `Reply-To` pointing somewhere else.
6. **Everything logged**: label, data table row and n8n execution.

Details and sources in [`docs/02-rules.md`](docs/02-rules.md).

## What you need

- Docker Desktop.
- A **new Gmail account only for this lab** (the support inbox), a second account to write as a customer, and an address for alerts.
- A Google Cloud project with the Gmail API ([`docs/01-gmail-oauth-setup.md`](docs/01-gmail-oauth-setup.md)).
- An Anthropic API key (set a low spending limit for labs). The text of every email goes through this API.

## Run it

```bash
cp .env.example .env
docker compose up -d        # n8n at http://localhost:5678, only reachable from this computer
```

Then, in n8n:

1. **Credentials**: create *Gmail OAuth2 API* (follow [`docs/01-gmail-oauth-setup.md`](docs/01-gmail-oauth-setup.md)) and *Anthropic*.
2. **Gmail labels**: in the lab account, create `AI/Replied`, `AI/Draft`, `AI/Ignored`, `AI/Unverified` and `AI/Suspicious`.
3. **Data table**: create `email_log` with six text columns: `date`, `sender`, `subject`, `category`, `action`, `reason`.
4. **Import** [`workflows/acme-support-inbox.json`](workflows/acme-support-inbox.json) (*Create workflow → ⋯ → Import from file*).
5. Open the **Config** node and set `supportAddress` (the lab account) and `alertAddress`.
6. Pick the Gmail credential in the Gmail nodes (trigger, *Get labels*, *Reply*, *Acknowledge*, *Draft for me*, *Send alert*, *Add label*, *Mark as read*) and the Anthropic credential in **Claude**.
7. Send the emails in [`test-emails/test-emails.md`](test-emails/test-emails.md) from the customer account and run the workflow by hand first. Publish it when every test ends where it should.

When you finish: `docker compose down -v` removes the container and its data.

## What's inside

- `docker-compose.yml`: n8n alone, pinned version, port published on `127.0.0.1` only.
- `workflows/acme-support-inbox.json`: the whole workflow. No credentials inside.
- `faq/acme-coffee-faq.md`: the only text the AI can answer with.
- `templates/acknowledgment.md`: the fixed acknowledgment (no AI).
- `test-emails/test-emails.md`: the test emails, including the one with hidden text.
- `docs/01-gmail-oauth-setup.md`: Google Cloud, Testing mode (7 days) and what the n8n Gmail credential asks for.
- `docs/02-rules.md`: every rule, why it exists and its source.
- `docs/03-checklist.md`: what to decide before you connect an AI to an inbox.

## Good to know

- The model in the **Claude** node is `claude-haiku-4-5-20251001`. Change it there.
- A classifier can be wrong and can be fooled. That is why the reply is checked by code and why money, data and upset customers never get an AI answer.
- The Gmail node can't add headers to what it sends, so the replies of this workflow don't carry `Auto-Submitted: auto-replied`. The one-reply-per-sender rule is what stops a loop with another robot.
- The hidden-text email in the tests uses a `.example` domain, reserved for documentation: it leads nowhere.

Use it only on your own accounts.

## Contact

🌐 https://www.itslucho.com · ▶️ https://www.youtube.com/@itslucho_com · 💻 https://github.com/itslucho-com · 💼 https://www.linkedin.com/in/itslucho-com/ · ✈️ https://t.me/itslucho_com · 📩 contact@itslucho.com
