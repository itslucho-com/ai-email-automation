# 2. The rules that are not AI

The AI reads and writes. Who gets a reply, what goes out and what waits for a person is decided here, in code and fixed settings that a hidden note in an email can't change.

## The Gmail Trigger

- **Poll Times: every minute**, **Read Status: unread only**, inbox only, spam and trash excluded.
- **Simplify: off.** With Simplify on you only get From, To, CC, BCC and Subject. With it off, the trigger returns the full message, with `text`, `html` and a `headers` object that has **every header**, keys in lowercase and the value as the full line (`"auto-submitted": "Auto-Submitted: auto-replied"`). The rules need those headers.

Sources: https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.gmailtrigger/ · `parseRawEmail` in https://github.com/n8n-io/n8n/blob/master/packages/nodes-base/nodes/Google/Gmail/GenericFunctions.ts

## Rules (no AI): who never gets a reply

Node **Rules (no AI)**, before the classifier. The email is ignored (`AI/Ignored`, marked as read, nothing sent) if:

| Rule | Header or field |
|---|---|
| It is an automatic reply | `Auto-Submitted` exists and is not `no` |
| It is bulk or list email | `Precedence` is `bulk`, `list` or `junk` |
| It comes from a mailing list | `List-Id` exists |
| The sender is a no-reply address | `no-reply`, `noreply`, `do-not-reply`, `mailer-daemon`, `postmaster` |
| The sender is the support account itself | `supportAddress` in the Config node |

These come from RFC 3834 (2004), the standard for automatic replies: don't answer an email whose `Auto-Submitted` is anything other than `no`, a responder may skip emails with `List-*` fields, and `Precedence: bulk/list/junk` is the older signal for the same thing.
Source: https://www.rfc-editor.org/rfc/rfc3834

**One automatic reply per sender every 24 hours.** The node *Auto replies (24 h)* reads the rows of `email_log` from the last 24 hours. If the sender already got an automatic reply (a FAQ answer or an acknowledgment), the new email is **not ignored**: it becomes a draft for a person, with nothing sent. The limit is `maxAutoRepliesPerSender24h` in the Config node.

Gmail does something similar with its vacation responder: it usually answers a sender once, and again only if that person writes after 4 days. Your workflow has no such limit until you add it.
Source: https://support.google.com/mail/answer/25922

RFC 3834 also says an automatic reply should carry `Auto-Submitted: auto-replied`. The Gmail node of n8n can't add headers to a reply, so this workflow can't set it. The one-per-sender rule is what stops a loop when the other side doesn't follow the standard either.
Source: https://github.com/n8n-io/n8n/blob/master/packages/nodes-base/nodes/Google/Gmail/v2/MessageDescription.ts

## Sender check: is it from who it says?

Node **Sender check**. No automatic reply (draft only, `AI/Unverified`) if:

- **`Authentication-Results` does not say `dmarc=pass`.** The receiving server writes the result of SPF, DKIM and DMARC in that header (RFC 8601). In Gmail you see it in *Show original*: `Authentication-Results: mx.google.com; dkim=pass …; spf=pass …; dmarc=pass … header.from=…`. The node also requires the line to start with `mx.google.com`, the name Gmail signs it with.
- **`Reply-To` exists and is different from the sender.** Since version 2.2, the *Reply* operation of the Gmail node sends the reply to `Reply-To` when the email has one. An email "from" a customer with a `Reply-To` somewhere else would send your answer to a stranger.

The *Reply* and *Acknowledge* nodes also have **Reply to Sender Only** on: no CC, no other recipients of the original email.

Known limit: n8n keeps one line per header name. If an email carries more than one `Authentication-Results` header, the node sees only one of them. For a real inbox, verify with a message from your own setup that the line you get is the one written by your mail server.

Sources: https://www.rfc-editor.org/rfc/rfc8601 · https://github.com/n8n-io/n8n/blob/master/packages/nodes-base/nodes/Google/Gmail/utils/replyToEmail.ts

## The AI only classifies

Node **Text Classifier**, with Claude through the Anthropic API.

- Input: subject + plain text (first 4,000 characters). No HTML, no attachments.
- Five categories: FAQ, Order status, Billing, Complaint, Suspicious. *Allow Multiple Classes To Be True* off: exactly one.
- *When No Clear Match*: output on the extra **Other** branch, which also goes to a person.
- No tools, no data, no way to send anything. If someone fools it, the worst it can do is put an email in the wrong tray.

Source: https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.text-classifier/

## What answers alone, and what checks it

Only **FAQ**. The node *Write FAQ reply* gets the email and the FAQ text, nothing else: no customers, no orders, no tools. If the answer isn't in the FAQ it must return exactly `NO_ANSWER`.

Then **Check reply** (code, no AI) reads what the AI wrote. The reply goes out only if:

- it has no links outside `acme-coffee.example`,
- it has no phone numbers,
- it has no email addresses,
- it is 900 characters or less,
- and it is not `NO_ANSWER`.

`NO_ANSWER` → acknowledgment + draft. Any other failure → draft only, nothing sent.

This is the control that matters when the classifier gets it wrong: an email with hidden instructions that lands in FAQ can make the AI write a phishing link, and the check stops it because the link is not the shop's.

## Everything else waits for a person

Order status, Billing, Complaint and Other: the customer gets the fixed acknowledgment in [`templates/acknowledgment.md`](../templates/acknowledgment.md) and the AI leaves a **draft** in the same thread. A person reads it, fixes it and sends it.

Suspicious: no reply, label `AI/Suspicious`, and an alert to `alertAddress`.

## The log

Every email ends with:

- a Gmail label (`AI/Replied`, `AI/Draft`, `AI/Ignored`, `AI/Unverified`, `AI/Suspicious`),
- a row in the `email_log` data table: `date`, `sender`, `subject`, `category`, `action`, `reason`,
- the n8n execution, with the email, what the model answered and every step.

`action` is one of `replied`, `acknowledged`, `draft`, `ignored`, `alert`.

Source: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.datatable/
