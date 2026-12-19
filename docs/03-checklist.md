# 3. Before you connect an AI to an inbox

Write the answers down before you build anything. Start with the rules that don't use AI.

## The account

- [ ] Which mailbox will it read? Does that mailbox have anything the model should never see?
- [ ] Where does the text of the emails go? (Here: the Anthropic API.) Is that allowed for this data?
- [ ] What can the credential do? Read, send, delete? Can you request less?
- [ ] What is the worst case if the credential or the workflow is misused?

## What the AI can do

- [ ] What is the smallest job the AI can have? (Here: pick one category.)
- [ ] Does it have tools or data it doesn't need? Remove them.
- [ ] Which emails can it answer alone? Only the ones where a wrong answer costs little.
- [ ] With what information does it answer? A fixed text you wrote, or whatever it comes up with?
- [ ] What does it do when it doesn't know? (Here: `NO_ANSWER` → a person.)

## What goes out

- [ ] What checks a reply before it leaves, without AI? Links, phone numbers, addresses, length.
- [ ] Who can receive a reply? Only the sender, never an address taken from the body or from `Reply-To`.
- [ ] What never gets an automatic answer? Money, personal data, upset customers.

## Who never gets a reply

- [ ] Automatic replies (`Auto-Submitted`), lists (`List-Id`), bulk email (`Precedence`), no-reply senders.
- [ ] How many automatic replies can one sender get per day?
- [ ] Senders that fail DMARC, or with a `Reply-To` somewhere else.
- [ ] Your own account.

## How you find out

- [ ] Can you tell, without opening each email, what the workflow did with it?
- [ ] Who gets an alert when something looks like an attack?
- [ ] Did you test it with an email that carries hidden instructions? And with the classifier forced to be wrong?

## Why

The OWASP Top 10 for LLM Applications (2025) names both risks:

- **LLM01 Prompt Injection.** The indirect kind: instructions inside content the model reads, like an email. You can't fully prevent it in the model, so limit what the model can cause.
- **LLM06 Excessive Agency.** Too many tools, too many permissions, too much autonomy. Give the AI the smallest job, and let code decide the rest.

Source: https://genai.owasp.org/llm-top-10/

A real case: in July 2025, researcher Marco Figueroa, from Mozilla's 0DIN program, showed that hidden text in an email (white text or zero font size) made Gemini for Workspace add a fake "your password was compromised" warning, with a phone number, to its summary of the email. Google said it was adding layered defenses and had no reports of real abuse.
Sources: https://www.bleepingcomputer.com/news/security/google-gemini-flaw-hijacks-email-summaries-for-phishing/ · https://www.securityweek.com/google-gemini-tricked-into-showing-phishing-message-hidden-in-email/
