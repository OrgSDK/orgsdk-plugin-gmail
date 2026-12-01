# Gmail Plugin — Usage Patterns

(BYO only — restricted scope. Sheets/Tasks live in the separate `google` plugin.)

## Connecting

Gmail uses the `https://mail.google.com/` scope, which Google classifies as
**restricted**. It cannot use OrgSDK's first-party (one-click) OAuth. You must
supply your own Google OAuth client:

1. Create a Web-application OAuth client in Google Cloud Console.
2. Add `https://<your-relay>/plugins/gmail/callback` to its redirect URIs.
3. Add the `https://mail.google.com/` scope and complete the consent/CASA process.
4. Paste the client JSON in the Credentials tab, then connect.

A single BYO client granted all scopes (Gmail + Sheets + Tasks) serves both
this plugin and the `google` (sheets/tasks) plugin — credentials are stored
under the shared `google-oauth` provider key.

## Reading and triaging

```typescript
// Find messages that mention invoices in the last week.
const messages = await gmail.getMessages({
  query: "subject:invoice newer_than:7d",
  maxResults: 20,
});

// Return the subjects for review.
return messages.map((message) => message.subject);
```

- Use `query` to filter server-side before processing (label names, not IDs).
- Fetch a thread with `getThread` before `replyToMessage` to preserve
  context (threads keep quoted chains; `getMessages` truncates them).

## Composing with Sheets

Read invoices from Gmail, extract structured data, write to Sheets (google plugin):

1. Find recent messages with “invoice” in the subject using Gmail.
2. Extract the invoice fields you need with the LLM plugin.
3. Check the column order and append the reviewed rows to your sheet.
