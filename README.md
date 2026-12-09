# Syncflow

**Know when your integrations break, before your customers do.**

Syncflow is an open-source, self-hosted service that sits beside the third-party APIs your app depends on (Stripe, QuickBooks, Salesforce, HubSpot, Slack, Gmail and others). It keeps tokens alive, catches revoked access, stops duplicate webhooks and alerts you when a connection fails or goes quiet.

Your integration code stays yours. Syncflow handles the parts that break.

> **Status: early design.** Nothing here is production-ready yet. We're deciding what to build first, based on what developers tell us. [Join the waitlist](https://syncflowapp.netlify.app) or [start a discussion](https://github.com/strawhatx/syncflow/discussions).

---

## The problem

Building an integration is usually the easy part. Keeping it working is where the time goes:

- **Tokens die quietly.** A refresh token gets revoked, rotated by another process, or expires after a period of inactivity. Requests start failing, and often nobody notices for days.
- **Webhooks arrive twice, late, or out of order.** Providers like Stripe deliver events at least once and don't guarantee order. A naive handler creates duplicate records or applies stale state.
- **Failures look like generic errors.** A revoked grant surfaces as a 500 or "internal server error", so it's hard to tell "the customer needs to reconnect" from "the network blipped".
- **Nobody owns the alert.** Logs fill up with failed refreshes, but nothing tells you which customer is affected.

Some recent examples from public GitHub issues:

- An app's campaign emails failed silently for months because every stored Gmail refresh token had been revoked, and the error was swallowed at every layer.
- A Xero connection was dead for about 39 hours, with hundreds of failed refresh attempts logged and no alert.
- A delayed Stripe webhook led to a customer getting two subscriptions and two charges.

## Token rules are changing

| Provider | Change | When |
|---|---|---|
| Salesforce | Refresh tokens unused for 30 days expire | Rolling out since Nov 4, 2026 |
| HubSpot | v1 OAuth endpoints stop working | Feb 16, 2027 |
| QuickBooks | First hard refresh-token expiries | From Feb 2027 |

If your integrations store long-lived tokens, now is a good time to check how they'd fail.

## What Syncflow will do (planned)

| Feature | What it does |
|---|---|
| **Token lifecycle** | Refreshes before expiry, stores rotated tokens safely (no refresh races), and marks revoked access as "reconnect needed" |
| **Webhook safety** | Verifies signatures, deduplicates by event ID, handles out-of-order delivery |
| **Health and alerts** | Detects failing or silent connections and alerts you (Slack, email, webhook) with the affected customer |
| **Replay** | Records requests and events so you can replay what failed after a fix |

What it **won't** be: a workflow builder, a no-code tool, or a catalog of thousands of connectors you have to adopt. Wrap the integrations you already have.

## Planned API (subject to change)

Syncflow runs as a small service with an HTTP API, so it works from any language. SDKs start with TypeScript; Python, Go and C# to follow.

```ts
import { Syncflow } from "@syncflow/sdk";

const syncflow = new Syncflow({ url: process.env.SYNCFLOW_URL });

// Call any API. Syncflow keeps the token fresh.
const qb = syncflow.connection("quickbooks", { tenant: customer.id });
const invoice = await qb.post("/invoice", body);

// Receive webhooks once, verified, in a safe order.
app.post("/webhooks/stripe", syncflow.webhook("stripe", handleStripeEvent));

// Get told when something breaks.
syncflow.on("connection.unhealthy", (event) => notifyOps(event));
```

Self-hosting (planned):

```bash
git clone https://github.com/strawhatx/syncflow
cd syncflow
docker compose up -d
```

## Roadmap

- [ ] Token manager: proactive refresh, rotation-safe storage, revoked-token detection
- [ ] Health checks and alerts (Slack, email, webhook)
- [ ] Webhook receiver: signature checks, dedupe, ordering
- [ ] Request and event log with replay
- [ ] First providers: QuickBooks, Salesforce, HubSpot, Stripe, Google
- [ ] SDKs: TypeScript, then Python, Go, C#

The order depends on what you tell us. Vote or comment in [Discussions](https://github.com/strawhatx/syncflow/discussions).

## Help shape it

We'd love to hear:

1. Which integration breaks most often for you?
2. How do you find out today?
3. What have you already built to deal with it?

Open a [discussion](https://github.com/strawhatx/syncflow/discussions) or reply on the waitlist email. Horror stories welcome.

## License

Apache 2.0
