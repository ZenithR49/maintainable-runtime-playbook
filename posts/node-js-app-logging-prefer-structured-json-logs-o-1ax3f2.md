# Node.js App Logging — Prefer Structured JSON Logs over Text for Marketplace Evidence

Choose structured JSON logs for a Node.js app logging API when a marketplace incident must be reconstructed and its evidence volume attributed to an owner. Keep plain text for disposable local diagnostics. The deciding question is whether the next investigation needs a reliable join between a customer action, its execution attempts, and the evidence retained about them.

| Approach | Useful boundary | Decision |
| --- | --- | --- |
| Structured JSON events | Customer incident evidence that needs request, user, and cost attribution | Default for retained application events |
| Plain text messages | Temporary local inspection with no downstream correlation requirement | Keep outside the evidence contract |

TL;DR: Use JSON for the retained evidence stream, with separate request_id, user_id, and cost_owner_id fields. Define what backend ingest acknowledges before relying on it. Prefer text only where losing the structure will not compromise an investigation.

For a one-person SaaS, the revenue-per-hour lens favors a small contract that survives weekly releases. Outsource the undifferentiated storage and delivery work where appropriate; keep responsibility for event meaning, attribution, and retention. An incident cannot be reconstructed from a searchable message alone if the message never recorded whose action it described.

## How should a Node.js app logging API carry request and user IDs?

Start with the question support must answer: which authenticated customer action led to which marketplace operation, under which release, and which account should carry the resulting evidence volume? Treat that as a schema design exercise. The event needs a stable name, an occurrence time, a request identifier, an authenticated actor reference where available, an operation identifier, an outcome, a release identifier, and a cost owner. These are proposed contract fields, not a claim about an existing deployment.

Separate the identities.

A request_id identifies one request execution. A user_id identifies the actor. A cost_owner_id identifies the marketplace account to which the evidence belongs. Those can differ: a staff member might act for a seller, and a retry might produce another execution of the same operation. If the business operation needs to remain recognizable across requests or background work, give it its own operation_id and carry that value through each boundary.

Do not make one field answer all four questions.

This is the first decision criterion: evidence completeness at the operation boundary. Specify which transitions must remain reconstructable, then retain their events deliberately. For example, an investigation may require an accepted action and its terminal outcome. A stream of intermediate debug messages does not establish that either transition was recorded. Nor should an absent terminal event be interpreted as proof that the business operation failed; the application, delivery path, and retention policy are separate places to investigate.

Keep the vocabulary small enough to review during a weekly release. An event name such as marketplace.operation.finished states what happened; a free-form message can add context without becoming the join key. Reserve raw customer content for a separately justified collection policy. An opaque user reference is usually enough for this contract.

## Attribute evidence volume before choosing retention

The second criterion is attribution coverage. A logging bill or storage total cannot explain a disputed account allocation unless retained events carry an owner whose meaning stays consistent. Choose that owner from authenticated application context. Do not trust a caller-supplied user_id or account identifier as authorization evidence. For an unauthenticated request, define an explicit unattributed category instead of quietly assigning it to a seller.

Count what you actually mean to allocate.

Accepted event count, encoded event bytes, retained bytes, and invoiced usage are different quantities. Decide which one your internal report represents and name it accordingly. In the illustrative contract below, owner identity supports grouping events by account; it doesn't establish that event bytes equal the backend's billed usage. Any allocation based on bytes should disclose the measurement boundary and how shared overhead is handled. Consider a proposed test fixture with 2 sellers and 3 accepted records: one record belongs to seller A, and two belong to seller B. If the second record for B is a delivery duplicate, a raw record count and a deduplicated event count answer different questions. State which count the report uses before calling it a cost allocation. This is a test case, not a production measurement.

Keep that report distinct from the metric label design. The metric naming guidance in [1] cautions against high-cardinality labels such as user IDs. Preserve per-request and per-user identity in the evidence records; use bounded dimensions for aggregate operational metrics. The ability to group errors is also a separate concern: the grouping and fingerprint mechanics documented in [2] describe event grouping, which should not be treated as a replacement for your operation or cost-owner identifiers.

Retention follows the investigation requirement. Decide how far back a customer dispute must be explainable, which transition events that requires, and what access restrictions apply. Longer retention brings more material to manage. Shorter retention creates a sharper deadline for support investigations. Neither choice repairs missing identity at the time of emission.

## A small JSON contract with an explicit ingest boundary

This TypeScript example separates construction from delivery. The values are illustrative fixtures, not customer records or measured results. Supply request_id from server request context, user_id from authenticated identity, and cost_owner_id from the account allocation policy. The ingest function is an application-owned adapter, not a particular service API.

```ts
type EvidenceEvent = {
  schema_version: 1;
  event_id: string;
  occurred_at: string;
  event_name: "marketplace.operation.finished";
  request_id: string;
  user_id: string;
  cost_owner_id: string;
  operation_id: string;
  release_id: string;
  outcome: "succeeded" | "failed";
};

type Ingest = (jsonLine: string) => Promise<void>;

async function emitEvidence(
  event: EvidenceEvent,
  ingest: Ingest,
): Promise<void> {
  await ingest(JSON.stringify(event) + "\n");
}

const example: EvidenceEvent = {
  schema_version: 1,
  event_id: "evt_example_001",
  occurred_at: "2026-11-20T09:00:00.000Z",
  event_name: "marketplace.operation.finished",
  request_id: "req_example_017",
  user_id: "usr_example_004",
  cost_owner_id: "seller_example_009",
  operation_id: "op_example_012",
  release_id: "release_example_006",
  outcome: "succeeded",
};

async function demonstrate(ingest: Ingest): Promise<void> {
  await emitEvidence(example, ingest);
}
```

The adapter contract still needs a delivery policy. Define whether resolution means buffered locally, accepted remotely, or durably retained. A resolved promise is useful evidence only to the extent that its contract is precise. Decide how the caller handles rejection and how much delay evidence delivery may add to a customer request. The example intentionally propagates rejection; a production caller must choose its response rather than silently discarding the error.

Retries deserve their own rule.

Preserve event_id when retrying delivery of the same event, and specify deduplication at ingest or query time. Allocate a new event_id for a new execution event. Otherwise a delivery retry can inflate the apparent number of marketplace operations and distort account allocation, even though every individual JSON record looks valid. This is a concrete failure mode to exercise before shipping.

Type annotations don't validate received JSON.

Put runtime validation at the ingest boundary, constrain field sizes, and reject or quarantine malformed records under a documented policy. Set bounded buffering and backpressure behavior too. A storage outage should have an explicit operational response, with a way to detect exhausted buffers and lost evidence.

Test reconstruction, not merely serialization. Use two concurrent requests for different sellers, a delivery retry, a rejected ingest attempt, and a release change. Check that each operation can be followed without crossing account boundaries, that duplicate delivery does not become a second business action, and that attribution totals use the declared unit. Ship weekly, but review schema compatibility alongside the application change. A renamed owner field can break an investigation just as effectively as a missing event.

## When plain text is the better choice

Plain text remains a reasonable choice for a short-lived local diagnostic that nobody will use for account allocation or incident reconstruction. Its advantage is less schema work for that narrow task; the trade-off is losing reliable field-based joins. Structured JSON is not suitable for every disposable debug message if maintaining that event contract would consume more time than the investigation warrants. Once support, an ingest pipeline, or an attribution report depends on it, promote the useful information into the event contract.

For retained marketplace evidence, choose structured JSON and a small set of required transitions. Keep the scope maintainable: enough identity to reconstruct the action, enough ownership to explain the allocation, and a delivery contract that makes missing evidence detectable. That is a better use of a solo operator's limited hours than expanding a debug stream whose records cannot answer the customer question.

## References

1. Metric naming and label guidance: https://prometheus.io/docs/practices/naming/
2. Event grouping and fingerprint mechanics: https://docs.sentry.io/concepts/data-management/event-grouping/
