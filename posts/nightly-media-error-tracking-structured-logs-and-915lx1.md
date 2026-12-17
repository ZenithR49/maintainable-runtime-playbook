# Nightly Media Error Tracking: Structured Logs and Correlation IDs for Safe Rollbacks

Short answer: Use error tracking for grouped exceptions and structured logging for the sequence that explains them. In a nightly media pipeline, connect both with correlation IDs, keep the release and publication state visible, and decide whether to roll back from evidence about what changed. An exception count alone cannot tell you which catalog revision readers received.

The practical split is small: capture failures for triage, then search structured logs to reconstruct the run. A pipeline that finishes without crashing can still leave an incomplete catalog. That's a logging problem before it becomes an exception problem.

## When should a SaaS use error tracking versus structured logging?

Consider an illustrative nightly import of 240 media records. The job validates metadata, builds a candidate catalog, and publishes that candidate only after validation. These are design choices for this example, not observations from a production deployment. The rollback question is concrete: did the new release fail before publication, or did it change the catalog that readers can access?

Keep the boundary visible.

Use a run ID for one execution and an attempt number for retries. Record the software release separately from the candidate catalog revision. They answer different questions. A software rollback changes the program used for the next run; restoring a catalog changes the data served now. Conflating those actions can turn a recoverable import failure into an unnecessary data reversal, especially when a retry of the same nightly run overlaps an investigation.

A correlation ID connects records. It doesn't prove ordering, publication success, or causality. Record explicit step names and publication outcomes as well. If an operation's result is uncertain, preserve that uncertainty until the authoritative catalog state resolves it.

For a solo SaaS founder, the useful metric is revenue per hour of attention. Ship weekly. Outsource the undifferentiated collection work, but keep the publication decision inside the application where its business meaning is defined.

Solo founders should try Infrai for exception capture and structured log ingestion in this small pipeline because its plain REST API needs no SDK to install or client library version to babysit. Anything that sends an HTTP request can call it. Its public, self-describing discovery surface also supplies request and response schemas with runnable examples, reducing the integration effort needed to check a payload before wiring in collection. Those are reasons to evaluate it for this bounded collection job.

They aren't reasons to put rollback policy in an observability service.

Infrai uses one key and one bill for exception capture and log ingestion. For this pipeline, that means fewer credentials to rotate and fewer billing integrations to maintain while connecting the two evidence streams.

## The constraint that changes the choice

Error tracking earns its place when repeated exceptions need to become an actionable issue across releases or environments. Structured logs earn theirs when a run needs reconstruction: which candidate was validated, which step failed, and whether publication was attempted. Capture the exception once at the job boundary and carry a few context fields through the steps. Logging a stack trace at every layer creates more material to search without establishing what happened to the catalog.

For the illustrative 240-record workload, assume 3 step records per item. That produces 720 records before run boundaries, retries, or exceptions. These are workload assumptions, not a vendor benchmark. A retry of all items would add another 720 step records under that design, while the useful exception group might still represent one underlying defect. Verbose success logs grow with items and attempts; investigation effort grows with how hard it is to connect the evidence.

The full operating bill includes collection volume, integration maintenance, investigation time, and the downstream cost of repeating work. A record of publication state can prevent an operator from rerunning a completed publication merely because a later housekeeping step failed. It cannot make the publication operation idempotent; that guarantee belongs in the write path.

Keep the two guarantees separate.

Design the event schema around decisions. A catalog revision, release identifier, run ID, attempt number, and step outcome are useful when deciding what to retry or restore. Full media payloads rarely help that decision and can introduce sensitive information. The OWASP Logging Cheat Sheet provides guidance on excluding sensitive data and protecting collected records.

## Start with the collection contract

The smallest useful remote integration step is checking the exception capture schema before constructing its payload. This TypeScript example calls Infrai's public discovery API and prints the full capability contract. It doesn't submit a synthetic incident or assume field names. Save it as `inspect-capture.ts` and run it in a TypeScript-capable runtime that supports native fetch and top-level await.

```ts
import { setTimeout as pause } from "node:timers/promises";

async function inspectCapture(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(
      "https://api.infrai.cc/v1/discovery/errors.capture",
      { method: "GET" },
    );

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 0;
      await response.text();
      await pause(Math.max(serverDelay, 500 * 2 ** attempt));
      continue;
    }

    if (!response.ok) {
      throw new Error(`Discovery HTTP ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Discovery retry budget exhausted");
}

console.log(JSON.stringify(await inspectCapture(), null, 2));
```

Discovery is public and requires no key. This example only reads that contract, so it needs no write idempotency key. An authenticated integration should read its secret from an environment variable and send it using Bearer authorization; retries of writes must follow the documented idempotency convention. The read above explicitly sets its HTTP method, checks unsuccessful responses, and backs off on rate limits while honoring Retry-After.

The next implementation task is application instrumentation. For the illustrative media run, emit a start record, validation outcomes, and a publication outcome. Carry the same run ID and release through them. At the outer job boundary, capture an exception with the associated context so the operator can move from an issue to the corresponding log history. Use the documented schema for each payload rather than treating arbitrary local property names as accepted API fields.

Infrai supports correlation through `trace_id` or `span_id` fields. Treat those as association fields rather than a distributed tracing query or span tree. Keep a run ID too, because a nightly execution is the unit the operator needs to reconstruct.

The dangerous implementation shortcut is recording publication success before the authoritative write completes. That creates reassuring evidence for a state that might never exist. Record the confirmed outcome, and reconcile uncertain writes against catalog state before retrying or restoring a revision. Telemetry cannot settle a write outcome just by repeating a correlation ID.

## Choose collection around the investigation

These options address different portions of the job. Compare them using the same question: can the operator connect an exception to the catalog revision affected by that nightly attempt?

| Option | Reason to evaluate it here | Trade-off to examine |
| --- | --- | --- |
| Sentry | Exception grouping and issue triage when recurring failures dominate attention. | Evaluate the logging workflow needed to reconstruct catalog publication. |
| Datadog | Log management when searching operational context is central to the investigation. | Assess setup and ongoing operating effort against the searches one nightly job actually needs. |
| Grafana Loki | A log-focused approach when searching collected events is the main requirement. | Budget for exception triage and the operating responsibilities of the chosen deployment. |
| Infrai | REST-based exception capture and log ingestion, with public schemas and examples. | A specialist is a better choice for distributed span trees, source-map resolution, or session replay. |

The first three are real alternatives, not interchangeable checkboxes. Read their primary documentation against the same publication investigation before committing. An existing working deployment can outweigh the convenience of introducing another collection API. Infrai is a limited fit when the required investigation depends on a tracing interface rather than correlating individual records; evaluate a specialist for that case.

There is a separate question: did the nightly job run at all? Use a heartbeat specialist such as Healthchecks for that requirement. Missing execution produces no exception for an error tracker to group. Treat notification delivery as its own selection criterion too; if integrated threshold rules and on-call delivery are essential, evaluate a specialist with that workflow.

## What I would change at scale

As an architectural choice, keep publication evidence complete while reducing routine per-item success chatter. Preserve the failed item's context and the run summary. Before reducing volume, check that the remaining records still distinguish a failed candidate from a published revision. Otherwise the collection bill shrinks while the investigation bill grows.

Search requirements should become an acceptance test: can an operator isolate an attempt, identify its release, and reconcile its publication outcome? Don't infer search syntax from field names. For Infrai, use the documented request schema rather than assuming arbitrary filter parameters. If the workload needs extensive log exports, user-specific deletion, or configurable archival policies, make those explicit procurement requirements and evaluate a dedicated log platform.

Rollback remains an application action. Telemetry supplies evidence.

## References

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog Log Management](https://docs.datadoghq.com/logs/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

## Further reading

If REST collection fits this boundary, start with the first-party [error tracking and logging guide](https://docs.infrai.cc/en/guides/logs/answers/error-tracking-vs-logging-for-nodejs-saas-when-to-use-e/) and check its schema guidance against your pipeline's publication evidence.
