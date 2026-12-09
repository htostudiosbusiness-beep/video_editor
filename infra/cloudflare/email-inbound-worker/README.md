# Cloudflare inbound email Worker

Status: **deployed** as `videosync-email-inbound`. The Email Routing rule for
`support@videosync.ink` now invokes this Worker, which forwards to Gmail and
posts a parsed reply to the VideoSync API.

This Worker receives mail for `support@videosync.ink`, forwards it to Gmail,
and posts a parsed reply to the VideoSync API.

## Deploy

```bash
cd infra/cloudflare/email-inbound-worker
npm install
npx wrangler secret put EMAIL_WEBHOOK_SECRET
npx wrangler deploy
```

Use the same `EMAIL_WEBHOOK_SECRET` that is set on the Render API service.

## Email Routing

In the Cloudflare dashboard for `videosync.ink`:

1. Email Routing → Email Workers.
2. Create/route `support@videosync.ink` to `videosync-email-inbound`.
3. Keep the Worker's Gmail forward as the human destination.

The Worker also posts to:

```text
https://vs-api-pro.onrender.com/api/webhooks/email/inbound
```

The API token now has **Email Routing Rules:Edit**, **Workers Scripts:Edit**,
and **Workers Routes:Edit**, so the Worker and route can be maintained through
the API. The Worker's `EMAIL_WEBHOOK_SECRET` is the same value set on the
Render API service.
