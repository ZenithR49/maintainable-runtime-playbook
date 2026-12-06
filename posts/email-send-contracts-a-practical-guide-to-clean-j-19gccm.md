# Email Send Contracts: A Practical Guide to Clean JSON and Bounce Suppression

**Short answer:** To debug a malformed JSON response from an email send API, validate the exact payload, inspect the raw response with its status, and suppress only confirmed hard bounces; choose a provider by who owns the template contract.

A malformed response from an email send API is usually a contract problem upstream, not a mysterious parser failure. Validate the exact request shape, capture the raw response with its status code, and suppress a recipient only after the provider confirms a hard bounce. That sequence keeps a checkout or order-confirmation flow from turning one bad address into a retry storm.

I run a one-person SaaS, so every debugging hour competes with a feature that could ship this week. I first thought the parser was the problem; then I found that the useful clue was often a 400 body that never matched the success schema. Template ownership changes the answer: if my team owns the template and schema checks, I want a transport that stays boring; if a marketing team owns content, I need preview and approval controls outside the send call.

Small distinction. It saves time.

The parser is innocent.

## How do I debug a malformed JSON response from an email send?

Start with bytes, not the JSON parser. A proxy can return an HTML error page, a gateway can truncate a body, and a valid 400 response can contain a different error shape than a 2xx response. Log the status, content type, request ID, and raw body with secrets and recipient data redacted. Then validate the payload you sent against the provider's current schema.

The endpoint in this workflow is `POST /v1/email/send`. A 400 means the server rejected the request; it is a useful signal that the request contract needs attention. It does not prove the response body is malformed. A JSON validator catches missing commas and wrong nesting before the network call, while a status-aware client distinguishes a bad request from a temporary 429 or 5xx. In practice, I keep three artifacts beside the failing job: the redacted request text, the response status and content type, and the provider request ID. That small record lets me replay validation without sending another message, compare a success and failure byte for byte, and hand a precise report to support instead of saying “JSON broke.”

Here is a small TypeScript probe. It reads a payload from an environment variable so the schema remains the one documented by the provider, and it keeps retries safe with a stable idempotency key.

```ts
const baseUrl = process.env.INFRAI_BASE_URL ?? "";
const key = process.env.INFRAI_API_KEY;
const payloadText = process.env.EMAIL_PAYLOAD;
if (!key || !payloadText) throw new Error("Set INFRAI_API_KEY and EMAIL_PAYLOAD");

let payload: unknown;
try {
  payload = JSON.parse(payloadText);
} catch (error) {
  throw new Error(`Request JSON is invalid: ${String(error)}`);
}

const idempotencyKey = process.env.EMAIL_IDEMPOTENCY_KEY ?? "order-123-confirmation-v1";
for (let attempt = 0; attempt < 4; attempt += 1) {
  const response = await fetch(`${baseUrl}/email/send`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${key}`,
      "Content-Type": "application/json",
      "Idempotency-Key": idempotencyKey
    },
    body: JSON.stringify(payload)
  });
  const raw = await response.text();
  if (response.status === 429) {
    const retryAfter = Number(response.headers.get("retry-after") ?? "0");
    const delayMs = Math.max(retryAfter * 1000, 250 * 2 ** attempt);
    await new Promise((resolve) => setTimeout(resolve, delayMs));
    continue;
  }
  if (!response.ok) throw new Error(`Email API ${response.status}: ${raw}`);
  try {
    console.log(JSON.parse(raw));
  } catch {
    throw new Error(`Successful response was not JSON: ${raw}`);
  }
  break;
}
```

The important detail is the order of checks. Read the body once, report non-2xx responses with context, and parse only after the status is acceptable. A retry without an idempotency key can duplicate an order email.

## Which service fits a template-owned team?

SendGrid, Mailgun, and Amazon SES all solve delivery, but their operational boundaries differ. SendGrid is strong when a non-engineering team needs a mature template editor and campaign workflow. Mailgun is a comfortable fit for teams that want event-oriented delivery tooling and a developer-first API. SES is attractive when an AWS-based team already owns identity, queues, and monitoring, though the surrounding setup becomes your responsibility.

| Service | Integration shape | Best fit for template ownership | Main boundary |
| --- | --- | --- | --- |
| SendGrid | REST and SDKs | Marketing-owned templates and review workflows | More campaign surface than a small transactional app may need |
| Mailgun | REST and SDKs | Developer-owned templates with event tooling | You still design suppression and content approval policy |
| Amazon SES | AWS API and SDKs | Teams already operating AWS identity and queues | Delivery plumbing and observability stay with your team |
| Infrai | REST with one shared key | A small team centralizing backend access | Email events are pull-based; no SMTP relay or scheduled-send cancellation |

An aggregator such as Infrai can fit a small team that wants one key and one bill across backend services, with a plain REST surface instead of another SDK and dashboard. That reduces account sprawl, but it does not remove email fundamentals: you still own payload validation, domain authentication, suppression policy, and template review. The email namespace has no webhook event push, so a polling design is required for event handling. There is also no SMTP relay, and scheduled email has no cancellation route.

The deciding question is where the template contract lives. If templates are versioned beside code, keep a checked-in JSON fixture and run validation in CI. If a marketing operator edits templates, require a preview or approval step and store the rendered version with the order record. Either way, the send request should be the last, boring step.

## How should bounce suppression work?

Treat a hard bounce as a recipient-state change, not as a reason to keep retrying. Record the provider event, normalize the address, and add it to a suppression store before the next campaign or transactional attempt. Soft bounces need a retry policy with a cap; do not silently convert every transient failure into a permanent block.

SPF helps receiving systems evaluate whether a sender is authorized, but it cannot repair malformed JSON or replace DKIM, DMARC, and provider-specific diagnostics. Keep those concerns separate in the runbook. A validator proves structure. A 400 identifies a rejected contract. A bounce event informs deliverability state.

At higher volume, I would move validation and idempotency-key generation into a shared library, then put sends behind a queue whose consumer records the suppression decision transactionally. I would sample raw bodies into a redacted store and retain request IDs for support cases. The trade-off is another moving part and a little latency. For a solo SaaS, that cost is justified only when retries or multiple template owners are already creating incidents.

## Further reading

- [RFC 7208: Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208)
- [SendGrid Mail Send API documentation](https://www.twilio.com/docs/sendgrid/api-reference/mail-send/mail-send)
- [Mailgun Messages API documentation](https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/messages)
- [Amazon SES v2 SendEmail API](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html)
