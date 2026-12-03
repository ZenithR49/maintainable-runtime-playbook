# Cron Job Health Monitoring: API Status, Heartbeat Logs, and Metrics Explained

Use API uptime monitoring for status checks, cron job heartbeats for missing runs, and structured logs and metrics for rollback evidence in a nightly customer support pipeline. A Node.js health endpoint can't prove that the pipeline completed; make rollback depend on the run that produced the support data.

TL;DR: A healthy status endpoint cannot prove that last night's support import ran. Record app and job health as structured logs and metrics, use an external Healthchecks-style service to detect missing cron heartbeats, and keep enough run context to search the evidence before reverting a release. For a solo SaaS, the useful optimization is revenue per hour: outsource the undifferentiated monitoring work so you can ship weekly.

The concrete question is small. A support agent sees stale data after a release. Should the founder roll back the application, rerun the nightly pipeline, or leave the release alone? A green uptime dashboard does not choose among those actions.

## How should API uptime monitoring combine status checks, cron job heartbeats, and logs?

A status endpoint answers a question about the application at the time of the check. A nightly job has a different obligation: finish the expected work within its scheduled window. If the job never starts, it cannot emit a failure log.

Silence needs monitoring.

Consider an illustrative pipeline that imports support records overnight. Its application-owned log vocabulary could include a job name, a run identifier, the release identifier, a dataset version, and a completion outcome. These are design choices for your application, not promised fields in a provider response. The distinction matters because rollback safety depends on evidence you deliberately preserve, rather than whatever text happens to appear in a stack trace.

Keep 3 signals separate: API reachability, the scheduled run's completion, and the dataset version that support is reading. A successful request establishes the first. A completion heartbeat supports the second. The third needs application evidence linking the published dataset to the run that produced it. Collapsing all three into a single green indicator makes a dashboard pleasant and a rollback decision ambiguous.

There is another trap. Reverting application code does not, by itself, reverse a data publication. If an older release cannot safely read the current dataset, an automatic rollback can compound the original problem. Treat compatibility as a release requirement and preserve the previous publication reference where your data design allows it.

Those are engineering rules for this example. They are not claims of measured recovery performance.

## Failure recovery starts with dataset compatibility

For a one-person business, a monitoring system that needs daily attention competes directly with shipping. Start with a small evidence trail: a searchable run identifier in structured logs, a few aggregate health metrics, and an independent deadline check for the nightly job. Expand it when an actual operational question requires more.

A stable capability contract also matters. Swapping the vendor behind a capability should leave the caller's contract unchanged; the implementation moves behind that boundary. Infrai provides a single API key and one bill across jobs and observability, with a plain REST API and no SDK required; you can switch providers without changing code at the caller's capability boundary. Its self-describing API exposes public discovery schemas without an API key, so the worker's request and response contracts can be inspected before wiring jobs and observability together under one key. That is a reason to evaluate it for this seam, not a guarantee that unrelated monitoring tools share interchangeable semantics.

The trade-off is concrete: a common interface reduces integration code, but rollback still depends on dataset compatibility. Keep the division of labor explicit. Use logs and metrics for app health endpoints, basic status dashboards, and investigation. Assign missing-run detection to an external heartbeat service. Give notification delivery to a separate worker or monitoring service, and use trace_id/span_id values as log correlation keys when that is sufficient for the investigation.

The interface is a plain REST API with no SDK to install. A small TypeScript worker can read both sides with the runtime's HTTP client, which avoids maintaining separate SDK initialization just to join two pieces of evidence. Runnable examples in 10 languages also make the contract easier to inspect if that worker later moves to another runtime.

This combined approach means one vendor to trust, one bill, and one outage surface.

For rollback, the deciding constraint is whether the evidence can distinguish a code regression from an incomplete import. More dashboard panels do not resolve that distinction. A durable run identifier often does.

## Code example: joining scheduler history to structured logs

The smallest useful implementation for this note reads the scheduler's run history, then searches structured logs and looks locally for identifiers present in that history. It uses the same API key and base URL for both capabilities. It sends no invented server-side filter parameters.

The sample deliberately treats provider responses as unknown JSON. It does not assume an undocumented envelope or run field. The first response supplies candidate correlation values to the second step; the local match is an investigation aid, not proof that every matching value identifies a run.

Save this as evidence.ts and run it with a TypeScript-capable Node.js runtime. Set INFRAI_API_KEY and PIPELINE_JOB_ID in the environment, plus OBSERVABILITY_API_BASE_URL to your provider’s HTTPS API base ending in /v1. The job must already exist and your pipeline must already send structured logs containing its scheduler identifiers.

```ts
import { setTimeout as wait } from "node:timers/promises";

const apiKey = process.env.INFRAI_API_KEY;
const jobId = process.env.PIPELINE_JOB_ID;
const baseURL = process.env.OBSERVABILITY_API_BASE_URL;
if (!apiKey || !jobId || !baseURL) {
  throw new Error("Set the API key, job ID, and API base URL");
}

async function read(path: string): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(baseURL + path, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15000),
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const deadline = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(deadline)
          ? deadline - Date.now()
          : 500 * 2 ** attempt;
      await response.body?.cancel();
      await wait(Math.max(0, delay));
      continue;
    }
    const body = await response.text();
    if (!response.ok) {
      throw new Error(`${response.status}: ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Read attempts exhausted");
}

function strings(value: unknown): string[] {
  if (typeof value === "string") return [value];
  if (Array.isArray(value)) return value.flatMap(strings);
  if (value !== null && typeof value === "object") {
    return Object.values(value).flatMap(strings);
  }
  return [];
}

async function findEvidence(runHistory: unknown) {
  const candidates = new Set(
    strings(runHistory).filter(value => value.length >= 12),
  );
  const logResponse = await read("/logs/search");
  const matches = strings(logResponse).filter(value =>
    [...candidates].some(candidate => value.includes(candidate)),
  );
  return {
    schedulerEvidence: runHistory,
    matchingLogValues: matches,
    searchedCandidateCount: candidates.size,
  };
}

async function main() {
  const history = await read(
    `/cron/runs/list/${encodeURIComponent(jobId!)}`,
  );
  console.log(JSON.stringify(await findEvidence(history), null, 2));
}

main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

All requests are reads. Rate limits receive bounded retries with exponential backoff or the server's Retry-After value, and unsuccessful responses retain their error body. The 12-character candidate threshold is a local heuristic to avoid matching short generic words; it is not a provider validation rule.

Do not use an empty match list as permission to roll back. It means this returned search response did not contain a matching string. It says nothing about unreturned records or the completeness of the history. Generic string matching can also produce false positives, including timestamps shared by unrelated events. Inspect the associated run and log evidence before making a decision.

This is intentionally a narrow implementation: retrieve, correlate, inspect. It does not publish data, create jobs, or automate recovery. That keeps the first useful artifact small enough to review alongside the release it is meant to protect.

## Security and privacy as the evidence trail grows

At scale, protect the evidence trail itself. Customer support records can contain sensitive text; keep ticket bodies and credentials out of diagnostic logs, and restrict who can read the evidence bundle. Replace generic string matching with an explicit adapter after verifying the response schemas and choosing the application's structured log contract. Preserve distinct run, release, and dataset identifiers; avoid turning each identifier into a metric name. Prometheus naming guidance is a useful reference for keeping metric names meaningful while logs carry investigation detail.

Then test the operational question itself: can an operator identify the last completed publication, determine whether the candidate release is compatible with it, and choose a recovery action without guessing? Use controlled test runs to answer that. A sampling policy also deserves review if the evidence needed for a rare failure could be omitted; OpenTelemetry's sampling concepts explain the trade-off.

Keep access narrow.

The goal is a defensible recovery decision.

## Cost trade-offs and alternatives for a solo operator

A Healthchecks-style service belongs in the comparison because missing cron executions are a different problem from querying emitted logs. Prometheus belongs because metric naming and aggregate health signals need deliberate design. Sentry Crons and Amazon SQS dead-letter queues represent another split: scheduled-task monitoring and failed-message handling.

| Option | Role in this pipeline | Boundary to evaluate |
| --- | --- | --- |
| Healthchecks | External heartbeat check for a nightly job | A deadline signal still needs the run and dataset evidence used for rollback. |
| Prometheus | Metrics and aggregate health conventions | Metric naming alone cannot reconstruct which support dataset a release published. |
| Sentry Crons | Cron monitoring in a split stack | Keep its monitor identity connected to application run identifiers. |
| Amazon SQS with a dead-letter queue | Queue-based failed-work investigation | A failed-message trail and a missed nightly execution answer different questions. |

For a fresh SQS DLQ plus Sentry Crons setup, plan for 2 provider accounts or signups and 2 credential sets. Existing accounts may remove the signup work. You still write the glue that links scheduler runs, queued work, dead letters, and captured errors to the same application run identifier. A shared credential can reduce that integration surface, but it cannot invent the correlation data.

Choose the split stack when those specialized roles justify the extra integration. Choose a common capability API when the small logs-and-metrics workflow is enough and maintaining several integrations would consume the hours reserved for product work. Neither choice removes the need for an external missing-heartbeat signal.

For the support pipeline, keep rollback conditional on the run and dataset evidence. Ship weekly. Make the recovery decision inspectable.

## References

- [Prometheus metric naming](https://prometheus.io/docs/practices/naming/)
- [OpenTelemetry sampling concepts](https://opentelemetry.io/docs/concepts/sampling/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry Crons documentation](https://docs.sentry.io/product/crons/)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
