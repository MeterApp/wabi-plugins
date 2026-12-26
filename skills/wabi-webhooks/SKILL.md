---
name: wabi-webhooks
description: Receive AgentTexts's signed events in your own backend — add a webhook endpoint for message, conversation, template, Flow, AI agent and WhatsApp call events, verify Standard Webhooks signatures (the @meterapp/wabi-sdk helper or a few lines of code), test, read the delivery log, replay failures and rotate secrets. Use for "send WhatsApp events to our server", "our webhook isn't receiving", "verify AgentTexts webhook signatures", "answer WhatsApp calls with our voice server"; Meta's own webhooks are managed by AgentTexts and need nothing from you.
---

# Customer webhooks

Meta's webhooks for the WhatsApp account are AgentTexts's job (verified, stored,
deduplicated, normalized). Customer webhooks are AgentTexts's events to your HTTPS
endpoint, signed with the endpoint's secret.

## Workflow

1. **Events:** `list_webhook_event_types` lists every event with a sample
   body, the signature headers and the retry schedule (message.received,
   message.delivered, message.failed, conversation.needs_reply,
   window.expiring, template.approved, flow.submitted,
   agent.session.completed…).
2. **Add an endpoint:** `create_webhook_endpoint` with `url` and optional
   `event_types`. It returns the signing secret (`whsec_…`) **once**, and the
   person stores it in the receiver's secrets. Never repeat it in a reply, a
   file or code. If they cannot see the tool's result, have them add the
   endpoint at https://getwabi.dev/dashboard/integrations?ref=plugin instead,
   which shows it to them once.
3. **Verify every delivery** over the raw body, before parsing:

   ```ts
   import { verifyWebhook } from "@meterapp/wabi-sdk/webhooks";

   // signingSecret: the endpoint's whsec_… secret, kept on your server
   export async function POST(request: Request) {
     const event = await verifyWebhook(await request.text(), request.headers, signingSecret);
     // dedupe on event.id (webhook-id); answer 2xx fast, work afterwards
     return new Response(null, { status: 204 });
   }
   ```

   Without the SDK: HMAC-SHA256 of `${webhook-id}.${webhook-timestamp}.${body}`
   with the base64 secret after `whsec_`, compared to each `v1,<base64>` in
   `webhook-signature`; reject timestamps older than 5 minutes. Any Standard
   Webhooks library works as is.
4. **Test and debug:** `test_webhook_endpoint` sends a signed `webhook.test`
   now; `list_webhook_deliveries` and `get_webhook_delivery` show every attempt
   (status, latency, error, the exact signed body); `replay_webhook_delivery`
   or `replay_webhook_events` resend; `update_webhook_endpoint` changes the
   URL, filter or disables it.
5. **Rotate:** `rotate_webhook_secret` returns a new secret once, under the same
   rule as step 2; during `grace_hours` deliveries carry both signatures, so the
   person switches the receiver then.

## WhatsApp calls

A customer can call a connected number on WhatsApp. AgentTexts does everything with
Meta; your server does the audio (WebRTC) and answers through ops.

1. **Subscribe** an endpoint to `call.incoming`, `call.accepted` and
   `call.ended`, on its own URL so nothing slow sits in front of it.
2. **Enable calling** on the number: `get_calling_settings` shows the status
   and whether the number qualifies (Meta needs a messaging limit of at least
   2,000; the sandbox is exempt), `update_calling_settings` with
   `status: "ENABLED"` turns it on (admins only). Ask the person before
   enabling it on a live number: customers see a call button from then on.
3. **Answer:** `call.incoming` carries `data.call.id`, `data.call.sdp_offer`
   (Meta's SDP offer) and `data.call.accept_by`. Answer the webhook with a 2xx
   at once, build the SDP answer, then `accept_call` with `call_id` and `sdp`
   before `accept_by` (about a minute, sooner is better). Optional
   `pre_accept_call` with the same `sdp` first sets media up early.
   `reject_call` declines; `terminate_call` hangs up and is always safe to
   repeat. `call.ended` reports completed, missed, rejected or failed with
   `duration_seconds`.
4. **Try it without Meta:** enable calling on the sandbox number, then
   `simulate_inbound_call`; `list_calls` and `get_call` show what happened.

`call.incoming` arrives within about two seconds, is retried within seconds,
and is never sent after `accept_by`. Calls do not count as messages.

## Rules

- Delivery is at least once and unordered: deduplicate on `webhook-id`, order by
  `occurred_at`.
- Answer within 10 seconds with any 2xx; failures retry with backoff, then dead-letter.
