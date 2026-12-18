---
title: "Meta WhatsApp Cloud API: Complete App Setup"
slug: "meta-whatsapp-cloud-api-setup"
status: published
created: 2026-12-17
updated: 2026-12-17
content_category: "Real-World Software Engineering"
topics: [meta, whatsapp-cloud-api, webhooks, authentication]
level: intermediate
summary: "A practical, end-to-end checklist for creating a Meta business app, connecting a WhatsApp number, generating production credentials, approving templates, and receiving replies through a webhook."
---

# Meta WhatsApp Cloud API: Complete App Setup

> A practical path through Meta's app, business, token, template, billing, and webhook settings.

## Introduction

![Meta WhatsApp setup, from the business app and account through the phone number, approved templates, webhook, and the backend](../../assets/images/whatsapp-meta/whatsapp-meta.png)

I integrated WhatsApp messaging with Odoo for my field-sales workflow, but the Meta setup is a separate system with its own lifecycle. Before Odoo—or any backend—can send or receive a message, the Meta side needs a business app, WhatsApp Business Account, phone-number identity, access token, approved templates, billing, and webhook subscription.

This workflow is difficult the first time because those settings are spread across the Meta App Dashboard, Business Settings, and WhatsApp Manager. Similar names also refer to different values: the display phone number is not the Phone Number ID, and the webhook verify token is not the API access token.

This guide brings the whole setup into one sequence. It is intentionally backend-neutral: after completing it, the credentials can be used by Odoo, Python, or another server application.

Meta changes its dashboard labels and policies over time. Treat the screen names below as navigation hints and confirm current requirements in the official documentation before a production rollout.

## What this setup produces

- Meta App ID
- WhatsApp Business Account ID (WABA ID)
- Phone Number ID
- System User access token
- Approved message templates
- A verified and subscribed webhook
- A Meta app ready for its intended production use

```mermaid
flowchart LR
  app[Meta business app] --> waba[WhatsApp Business Account]
  waba --> phone[Phone Number ID]
  app --> token[System User access token]
  backend[Odoo or another backend] -->|send template| phone
  phone -->|customer reply| webhook[Public HTTPS webhook]
  webhook --> backend
```

## 1. Prepare the prerequisites

You need:

1. A Facebook login allowed to create a Meta app.
2. A Meta Business Portfolio (formerly called a Business account).
3. A phone number eligible for Cloud API registration. If it is already used by WhatsApp or the WhatsApp Business app, follow Meta's current migration or coexistence rules.
4. A public HTTPS webhook URL with a valid TLS certificate.
5. A public privacy-policy URL.
6. Access to complete business verification if Meta requires it for your use case or scale.

A smaller business often has a server that is only for internal use, and no domain name yet. Meta still has to reach the webhook from the public internet, so a private address is not enough. Create a free hostname at [DuckDNS](https://www.duckdns.org/), point it at that server, and serve the webhook over HTTPS with a valid certificate. Use the same hostname for the privacy policy. Meta asks for a public page, and `https://<domain>/privacy` is the usual address to enter in the app settings.

Do not use the temporary token from **WhatsApp → API Setup** as a production credential. It is intended for short-lived testing.

## 2. Create the Meta app

Open [Meta for Developers](https://developers.facebook.com/):

1. Select **My Apps → Create App**.
2. Choose the business-oriented use case shown by the current dashboard.
3. Select **Business** as the app type when prompted.
4. Enter the app name and contact email.
5. Connect the correct Meta Business Portfolio.
6. Create the app.

Record the **App ID**. The **App Secret** is under **App settings → Basic**; treat it as a secret and never commit it to source control.

## 3. Add WhatsApp and register the number

In the App Dashboard, open **Add product → WhatsApp → Set up**:

1. Select or create a WhatsApp Business Account.
2. Open **WhatsApp → API Setup**.
3. Use Meta's test number for an initial test, or add a business number for real use.
4. Verify the number by SMS or voice call.
5. Submit the display name for approval.

Record these distinct values:

| Value | Meaning |
| --- | --- |
| Phone Number ID | Numeric API identity used when sending messages |
| WABA ID | Numeric identity of the WhatsApp Business Account |
| Display phone number | The actual number people recognize |

API calls use the **Phone Number ID**, not the visible phone number.

## 4. Configure billing

In **Business Settings → WhatsApp accounts**, select the account and open its payment or billing settings. Add a valid payment method when required.

WhatsApp pricing and conversation categories change. Check Meta's current [pricing documentation](https://developers.facebook.com/docs/whatsapp/pricing) instead of building business logic around an old pricing assumption.

## 5. Generate a System User access token

Open [Meta Business Settings](https://business.facebook.com/settings):

1. Go to **Users → System users → Add**.
2. Create an admin System User.
3. Choose **Assign assets** and grant the System User access to:
   - the Meta app;
   - the WhatsApp Business Account.
4. Generate a token for the app using the longest appropriate expiration option allowed by the current dashboard.
5. Include the permissions required by the integration:
   - `whatsapp_business_management`
   - `whatsapp_business_messaging`
   - `business_management`, only when the operations you use require it
6. Copy the token and store it in a secret manager or protected environment variable.

The System User must have access to both assets. A token can contain the right permission names and still fail when its user was not assigned the app or WABA.

Keep these credentials separate:

| Credential | Purpose |
| --- | --- |
| Access token | Authorizes Graph API requests |
| App Secret | Proves the identity of the Meta app in flows that require it |
| Webhook verify token | Your own shared string used only during webhook verification |

## 6. Create message templates

Open **WhatsApp Manager → Message templates → Create template**.

Follow these rules:

- Use a lowercase name with numbers and underscores, such as `bill_reminder_en`.
- Select the exact language code the backend will send.
- Choose the category that accurately matches the message purpose.
- Use ordered variables: `{{1}}`, `{{2}}`, and so on.
- Supply fictional sample values for review; do not use customer data.
- Wait for **Approved** status before sending the template.
- If Meta rejects a template, use its current rejection reason and template guidance rather than repeatedly resubmitting unchanged content.

Example Utility template:

```text
Hello {{1}},
Your pending bills are:
{{2}}
Total pending: {{3}}
Please pay the pending amount.
```

The sending backend must use the approved template's exact name and language. Error `#132001` commonly indicates that Meta could not find that name-and-language combination for the WABA.

## 7. Build and verify the webhook

The callback must:

- be publicly reachable over HTTPS;
- have a valid certificate;
- handle Meta's verification request;
- return the challenge when the verify token matches;
- accept and validate webhook event payloads.

Choose a random webhook verify token and store the same value in the backend and Meta dashboard. This token is not the API access token.

In **App Dashboard → WhatsApp → Configuration**:

1. Edit the webhook.
2. Enter the callback URL and verify token.
3. Select **Verify and save**.
4. Subscribe to the **messages** field.

Verification proves that Meta can reach the endpoint. The app must also be subscribed to the WABA. Use the currently supported Graph API version from Meta's documentation:

```bash
curl -X POST \
  "https://graph.facebook.com/{GRAPH_API_VERSION}/{WABA_ID}/subscribed_apps" \
  -H "Authorization: Bearer {ACCESS_TOKEN}"
```

Confirm the subscription:

```bash
curl \
  "https://graph.facebook.com/{GRAPH_API_VERSION}/{WABA_ID}/subscribed_apps" \
  -H "Authorization: Bearer {ACCESS_TOKEN}"
```

Use the API access token as the Bearer token. The webhook verify token cannot authorize Graph API calls.

## 8. Complete production settings

In **App settings → Basic**, complete the required fields, including the privacy-policy URL (for example `https://<domain>/privacy`), category, and app icon if requested. Complete any access review, business verification, or other requirements shown for your app and intended recipients, then switch the app to **Live** when it is ready.

Development mode limits who can interact with the app. Do not assume a successful test with an app administrator proves that unrelated customer numbers can use the production integration.

Cloud API replies are delivered to your webhook. They are not guaranteed to appear as a normal chat inbox in the surfaces used by the mobile WhatsApp Business app.

## 9. Test the complete path

Test in this order:

1. Send Meta's test template to an allowed test phone.
2. Confirm the production template is approved.
3. Send that approved template through the intended backend.
4. Reply from the recipient phone.
5. Confirm the webhook receives and acknowledges the event.
6. Confirm the backend processes duplicate webhook deliveries safely.

If sending works but replies do not arrive, check:

- the callback URL is public HTTPS;
- webhook verification still succeeds;
- the **messages** field is subscribed;
- the WABA's `subscribed_apps` response includes this app;
- the app mode and recipient permissions fit the test;
- the backend logs the incoming request before applying business logic.

## Common failures

| Symptom | Likely place to check |
| --- | --- |
| Token expired | A temporary API Setup token was used, or the System User token was revoked/expired |
| `#132001` template not found | Template name, language, WABA, or approval status |
| Webhook verification fails | HTTPS/certificate, callback route, or verify-token mismatch |
| Replies never arrive | `messages` field or WABA app subscription |
| Cannot register the number | Existing registration or current migration/coexistence eligibility |
| Sending reaches a billing error | Payment method and WhatsApp billing account |
| Works for admins but not customers | App mode, access review, or production eligibility |
| API says permission denied | Token scopes plus System User asset assignments |

## Handover checklist

Record the identifiers and configuration in a secure handover:

- App ID
- WABA ID
- Phone Number ID
- display phone number
- callback URL
- approved template names and language codes
- where the access token, App Secret, and verify token are securely stored
- token owner, expiration/review date, and rotation procedure

Do not place secret values in this article, tickets, screenshots, chat, or email.

## Real-world application

In my field-sales system, Odoo owns customer and business records while Meta owns WhatsApp delivery. Odoo can decide that a reminder should be sent and can process a customer's reply, but it should not own the manual process of creating the Meta app, verifying the number, approving templates, or granting business assets.

That boundary makes failures easier to diagnose:

- If Meta rejects the credential or template, investigate the Meta configuration.
- If Meta accepts the message but Odoo records the wrong business state, investigate the application logic.
- If replies reach the webhook but are processed twice, fix backend idempotency.

## Key takeaways

- Meta setup is a separate infrastructure concern even when WhatsApp is integrated into Odoo.
- Phone Number ID, WABA ID, access token, and verify token are different values with different jobs.
- Webhook verification and WABA subscription are both required.
- A complete test includes the return path: send a template, reply, and observe the webhook.
- Meta's screens, policies, pricing, and API versions change; verify production assumptions against current official documentation.

## References

- [WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api) — API concepts and current setup documentation
- [Webhooks for WhatsApp Business Accounts](https://developers.facebook.com/docs/graph-api/webhooks/getting-started/webhooks-for-whatsapp) — webhook configuration
- [WhatsApp message templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates) — template management
- [WhatsApp pricing](https://developers.facebook.com/docs/whatsapp/pricing) — current charging model
- [Meta Business Settings](https://business.facebook.com/settings) — System Users and asset assignment
