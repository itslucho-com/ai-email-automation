# 1. Gmail OAuth setup

Use a **new Gmail account that exists only for this lab**. Two reasons:

- The Gmail credential of n8n asks for full access to the mailbox (see below).
- The text of every email goes to the model through the Anthropic API.

## Google Cloud

1. Create a new project in https://console.cloud.google.com.
2. Enable the **Gmail API**.
3. OAuth consent screen: user type **External**, publishing status **Testing**. Add the lab account as a **test user**.
4. Create an OAuth client of type **Web application**. As redirect URI, copy the *OAuth Redirect URL* that n8n shows in the credential. On this lab it is `http://localhost:5678/rest/oauth2-credential/callback`.
5. In n8n: *Credentials → Create credential → Gmail OAuth2 API*. Paste the Client ID and the Client secret, then **Sign in with Google** with the lab account.

## In Testing mode the authorization lasts 7 days

A project in *Testing* can have up to 100 test users, and the authorization of a test user expires after 7 days (the refresh token too). When the Gmail nodes start to fail with an authorization error, open the credential and sign in again.
Source: https://support.google.com/cloud/answer/15549945

## What the n8n credential asks for

By default the Gmail credential of n8n requests these scopes:

- `gmail.labels`
- `gmail.addons.current.action.compose`
- `gmail.addons.current.message.action`
- `https://mail.google.com/`
- `gmail.modify`
- `gmail.compose`

`https://mail.google.com/` is the widest Gmail scope: read, compose, send and **permanently delete** all the email. `gmail.modify` reads, composes and sends, without permanent deletion.

The credential has a **Custom Scopes** switch to request less. n8n warns that nodes may stop working if you change the scopes, so test every node of the workflow if you do.

That is why the account is only for this: whatever the workflow or the model does, the worst case stays inside a mailbox with nothing but test emails.

Sources:
- n8n credential: https://github.com/n8n-io/n8n/blob/master/packages/nodes-base/credentials/GmailOAuth2Api.credentials.ts
- Gmail scopes: https://developers.google.com/workspace/gmail/api/auth/scopes

## Labels and data table

Create these before importing the workflow.

Gmail labels (lab account): `AI/Replied`, `AI/Draft`, `AI/Ignored`, `AI/Unverified`, `AI/Suspicious`.
The workflow finds them by name with the *Get labels* node, so the names must match exactly.

n8n data table `email_log`, six text columns: `date`, `sender`, `subject`, `category`, `action`, `reason`.
