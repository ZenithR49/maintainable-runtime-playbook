# Property Error Tracking: 3 Evidence Checks for Cron Jobs, Workers, and API Failures

For a property management service, choose backend error tracking by the customer incident it lets you reconstruct. Capture exceptions, detect missing scheduled work, and verify the business outcome separately. Keep enough shared context to connect a tenant's request to a worker attempt and its resulting state. That evidence also makes investigation and telemetry costs attributable to the workflow that caused them.

TL;DR: Use 3 checks: did the work fail, did expected work happen, and did the intended result become visible? Exception capture answers the first question. A deadline check answers the second. A business outcome check answers the third. Evaluate search and resolution against all three before choosing a replacement for a heartbeat-only setup.

This note uses a proposed maintenance-request workflow as its example: an API accepts a request, a worker attempts to assign it, and a scheduled reconciliation checks for requests still awaiting assignment. The identifiers and thresholds below are design examples, not production measurements.

## How should backend error tracking explain silent cron jobs and workers?

Start with the question a customer would ask: why is this request still waiting? A stack trace may explain an assignment exception. It cannot explain a scheduled reconciliation that never started, because there was no executing process to capture an exception. Nor does a successful request acknowledgment establish that the later assignment completed. These are different evidence gaps, even when they produce the same customer complaint.

The monitoring distinction matters here. The SRE monitoring chapter separates symptoms from causes and describes latency, traffic, errors, and saturation as the four golden signals. It also discusses explicit failures, implicit failures, and failures defined by policy. A property workflow needs that wider interpretation of errors: an accepted request can still miss the outcome the customer needs.

Keep the receipt.

For this proposed design, retain an opaque account reference, an opaque maintenance-request reference, the operation, the attempt, the release, the timestamp, and the observed outcome. Give retries distinct attempt references while preserving the request reference across them. A retry should add evidence rather than overwrite the earlier attempt. Keep tenant messages and property addresses out of the default exception payload; the join keys should be sufficient for the first investigation.

There is a useful boundary here.

A successful assignment event proves what the instrumented code observed. An independent read of the assignment state provides a different check. Neither should be described as proof that a person received a notification unless that separate outcome was actually observed.

## The constraint that changes the choice: attribution before volume

For a one-person SaaS, the scarce resource is time that could go toward the next release. A revenue-per-hour lens favors evidence that reduces the time spent answering a customer, together with enough attribution to explain which workflow consumes retention and investigation effort. Counting stored events alone misses that constraint.

Suppose the example workflow uses the operation names `maintenance.accept`, `maintenance.assign`, and `maintenance.reconcile`. Attribute retained evidence to an account and operation, then distinguish attempts from logical requests. Otherwise a noisy retry loop can make one request look like a surge in customer demand. Keep account references available for scoped investigation; avoid automatically turning every request identifier into a separate metric dimension. Searchable evidence and aggregate monitoring have different jobs.

More evidence has a cost.

Retaining every successful attempt forever would make reconstruction easier in principle, but it also creates more material to store, govern, and search. The proposed compromise is to retain a compact terminal record for successful work and fuller diagnostic context for failures, with an explicit retention policy for each. The right windows depend on when customers report incidents and what the service is allowed to retain. There is no justified universal duration in the available technical guidance.

This changes the selection exercise. Ask whether an incident can be searched by account, request, attempt, operation, and release, and whether the retained data supports the promised investigation window. Then ask how attribution and export work. An attractive exception screen is insufficient if the missing scheduled run leaves no searchable record.

## Smallest working implementation: preserve the attempt outcome

The following TypeScript example defines a narrow contract for recording one assignment attempt. It deliberately accepts an evidence writer as a dependency. Persistence, authentication, retention, and exception grouping belong behind that interface; the example makes no claim to implement those systems.

```ts
type Attempt = {
  accountRef: string;
  requestRef: string;
  attemptRef: string;
  release: string;
};

type Evidence = Attempt & {
  operation: "maintenance.assign";
  recordedAt: string;
  outcome: "succeeded" | "failed";
};

type Result<T> =
  | { ok: true; value: T }
  | { ok: false; error: unknown };

async function recordAssignment<T>(
  attempt: Attempt,
  assign: () => Promise<T>,
  write: (event: Evidence) => Promise<void>,
): Promise<Result<T>> {
  let result: Result<T>;
  try {
    result = { ok: true, value: await assign() };
  } catch (error: unknown) {
    result = { ok: false, error };
  }

  await write({
    ...attempt,
    operation: "maintenance.assign",
    recordedAt: new Date().toISOString(),
    outcome: result.ok ? "succeeded" : "failed",
  });
  return result;
}
```

The caller must inspect the returned result. A failed assignment returns its original error for exception capture and retry policy; the compact evidence record contains no raw exception message. A rejected evidence write rejects the wrapper instead. That is a separate failure path which the caller must handle. In particular, it must not blindly repeat an assignment that already succeeded merely because recording its evidence failed.

That trade-off is intentional and small enough to review. The wrapper captures an exception from the assignment function, but it cannot capture process termination, work that never started, or an incorrect success result. It also does not make the business write and evidence write atomic. Where that gap is unacceptable, choose a durable recording strategy coordinated with the business state rather than assuming this wrapper provides one. Consider the exact sequence: assignment commits, recording rejects, and the caller receives a rejection without a returned assignment result. Retrying the entire operation on that rejection can duplicate work unless the assignment itself safely handles repetition. The evidence writer's failure policy therefore belongs in the caller's contract before this helper is used.

The appender manual is relevant to the recording boundary: it describes appenders as the components that deliver logging events to destinations, including the option of writing a custom appender. That supports treating delivery as an explicit integration concern. It does not establish that a particular destination has durably retained an event merely because application code attempted to emit it.

Add the other checks outside this wrapper. Maintain an expectation for each scheduled reconciliation and compare its deadline with observed completion. Separately query for maintenance requests that remain unassigned beyond the application's agreed interval. The first check asks about execution; the second asks about customer state. A completion heartbeat should be tied to the defined completion boundary, not emitted immediately after dispatching background work.

## Ship weekly with a reconstruction exercise

Use a deliberately synthetic maintenance request before deployment. Make the assignment dependency throw, omit a scheduled completion, and return from the API while leaving the request unassigned. These are 3 distinct test cases. Check that each produces the expected evidence and a searchable path back to the same request without needing its message text.

Then test the awkward case: assignment succeeds and evidence delivery fails. Verify that the caller distinguishes this from assignment failure. This catches a concrete retry trap that an exception-only happy-path demonstration would miss. Also verify that a later successful attempt preserves the earlier failure record, since a customer incident may have spanned both releases and retries.

Resolution should name what recovered. A closed exception group is not sufficient evidence that an overdue assignment happened. For this workflow, require the relevant assignment state to be visible and the scheduled check to show that the backlog condition has cleared before describing the customer symptom as resolved. Preserve the references needed to reconstruct the sequence after closing the investigation.

Keep the release gate short. If an ordinary deployment needs a new monitoring subsystem, the scope is probably too wide for the immediate evidence gap. Ship weekly, and outsource the undifferentiated storage and delivery work when its operating burden would displace product work. Keep the definitions of completion, attribution, and recovery under application control.

## What I would change at scale

At higher volume, I would separate aggregate symptom monitoring from detailed incident evidence and add durable delivery where losing the terminal record would break the investigation promise. This is a proposed next step, not a claim about a deployed system. The trade-off is more delivery state to operate and reconcile.

Retention would then become an explicit allocation decision by operation and evidence type. Sampling routine successes may reduce storage, but it also weakens reconstruction for an otherwise quiet customer incident. Preserve the minimum evidence promised to customers before tuning volume. The useful selection criterion remains whether silent jobs, worker exceptions, and incomplete API workflows can be explained within that evidence budget.

## Further reading

References:

- Google SRE Book, Monitoring Distributed Systems: symptoms and causes, black-box and white-box monitoring, and the four golden signals. https://sre.google/sre-book/monitoring-distributed-systems/
- Logback manual, Appenders: event delivery boundaries and custom appenders. https://logback.qos.ch/manual/appenders.html
