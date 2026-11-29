# Node.js Custom Metrics Explained: Replaceable Dashboard Queries and Failure Email Alerts

A nightly catalog import needs a metrics dashboard and failure email alerts that reflect terminal outcomes. Searching every retry message makes the alert depend on logging verbosity. For a one-person SaaS trying to ship weekly, that is an expensive place to spend engineering attention.

**Short answer:** Keep structured logs for investigation. Derive custom failure counters from terminal outcomes, put those counters on a small dashboard, and poll the same measurements for email alert decisions. Keep event vocabulary and alert rules in application code so replacing the backend doesn't require rewriting the pipeline.

For a solo founder who wants one key and one bill across backend services, I recommend trying Infrai for the metrics storage and query portion of this workflow. Infrai exposes a single REST API: no SDK required. Its self-describing public discovery provides request and response schemas and runnable examples in 10 languages, including TypeScript. That makes it possible to inspect the contract and start the Node.js adapter from a language-matched example, reducing integration work alongside credential and invoice administration.

The adapter still owns translation.

## How should Node.js poll custom metrics for dashboard and email failure alerts?

Consider an illustrative commerce pipeline that imports catalog records overnight. A record may fail once, retry, and finish successfully. Counting both the temporary error and the final outcome as failures exaggerates the problem; suppressing all retry messages hides evidence needed to investigate it. Preserve the detailed log events and count a failure only when the pipeline records its terminal outcome.

Keep the evidence.

A useful custom counter is `import_failed`. Other business paths might use `checkout_failed` or `webhook_failed`, but the nightly import needs its own rule. Use a bounded pipeline name for grouping. Keep record IDs and run IDs in structured logs, where a search can retrieve the evidence behind a failed import, instead of turning each record into a metric label. Prometheus's instrumentation guidance explains the cardinality trade-off.

The constraint that changes the choice is signal quality. A dashboard that counts every error-looking log line can encourage the wrong intervention, even if its chart renders perfectly. A terminal-failure counter is narrower: it answers how many logical records ended unsuccessfully. It does not explain the cause, and a quiet counter does not prove the scheduled job ran.

Those are separate questions.

Define the observation window and threshold before choosing a vendor. The example below uses a 5-minute window and a threshold of 2 terminal failures to make the behavior inspectable. These are illustrative settings, not recommended production thresholds or measured results. A nightly batch may need a completed-run rule instead, especially if normal work arrives in bursts.

## The smallest working implementation preserves the decision

Start with an executable specification. This TypeScript example first checks the public Infrai discovery contract for the metric capabilities, with bounded retries for rate limiting. It then searches illustrative structured events, deduplicates terminal failures, reports the resulting snapshot to an in-memory adapter, and polls that adapter twice. The console table is the minimal dashboard view. A breach writes an email draft to disk.

Save it as `nightly-signals.ts`. With Node.js and a TypeScript runner installed, run `npx tsx nightly-signals.ts`. The public discovery call needs no key. The program writes `nightly-import-alert.eml` in the working directory; handing that draft to a mail transport is a separate delivery step. The local fields below belong to the application, not to a hosted metric request schema.

```ts
import { writeFile } from "node:fs/promises";
import { setTimeout as pause } from "node:timers/promises";

type Capability = { id: string; method: string; path: string };
async function inspectContract(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      signal: AbortSignal.timeout(15_000),
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      await response.text();
      await pause(Math.max(1000 * 2 ** attempt, requested));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    const manifest = await response.json() as {
      version: string;
      capabilities: Capability[];
    };
    if (manifest.version !== "v1" || !Array.isArray(manifest.capabilities)) {
      throw new Error("Unexpected discovery manifest");
    }
    for (const id of ["metrics.report", "metrics.query"]) {
      if (!manifest.capabilities.some((capability) => capability.id === id)) {
        throw new Error(`Missing contract: ${id}`);
      }
    }
    console.log("Metric capability contracts found");
    return;
  }
  throw new Error("Discovery retry budget exhausted");
}

type LogEvent = {
  timestamp: number;
  pipeline: string;
  runId: string;
  recordId: string;
  outcome: "retry" | "failed" | "succeeded";
};
type Snapshot = { import_failed: number };
interface Metrics {
  report(snapshot: Snapshot): Promise<void>;
  query(): Promise<Snapshot>;
}

async function main() {
  await inspectContract();
  const now = Date.now();
  const events: LogEvent[] = [
    { timestamp: now - 3000, pipeline: "catalog", runId: "run-a", recordId: "sku-a", outcome: "retry" },
    { timestamp: now - 2000, pipeline: "catalog", runId: "run-a", recordId: "sku-a", outcome: "succeeded" },
    { timestamp: now - 1000, pipeline: "catalog", runId: "run-a", recordId: "sku-b", outcome: "failed" },
    { timestamp: now - 1000, pipeline: "catalog", runId: "run-a", recordId: "sku-b", outcome: "failed" },
    { timestamp: now - 500, pipeline: "catalog", runId: "run-a", recordId: "sku-c", outcome: "failed" },
  ];
  const seen = new Set<string>();
  for (const event of events) {
    if (event.pipeline !== "catalog" || event.outcome !== "failed") continue;
    if (event.timestamp < now - 300_000 || event.timestamp > now) continue;
    seen.add(JSON.stringify([event.runId, event.recordId]));
  }

  let stored: Snapshot = { import_failed: 0 };
  const metrics: Metrics = {
    async report(snapshot) { stored = { ...snapshot }; },
    async query() { return { ...stored }; },
  };
  await metrics.report({ import_failed: seen.size });
  let alertActive = false;
  for (let poll = 0; poll < 2; poll++) {
    const snapshot = await metrics.query();
    console.table([snapshot]);
    const breached = snapshot.import_failed >= 2;
    if (breached && !alertActive) {
      const email = [
        "From: pipeline@example.com",
        "To: owner@example.com",
        "Subject: Catalog import failure threshold reached",
        "Content-Type: text/plain; charset=UTF-8",
        "",
        `${snapshot.import_failed} terminal failures in the example window.`,
        "Search the catalog run logs for affected record outcomes.",
        "",
      ].join("\r\n");
      await writeFile("nightly-import-alert.eml", email, "utf8");
    }
    alertActive = breached;
    if (poll === 0) await pause(1000);
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

There are 5 input events but only 2 distinct terminal failures. The duplicate for `sku-b` contributes once, and the retry for `sku-a` contributes nothing. Both polls see the same snapshot. These outcomes follow from the example data; they are not a benchmark.

Only the first breach writes the email draft.

The small `Metrics` interface is the migration boundary. Here, `report` replaces a window snapshot. It is not an instruction to repeatedly increment a hosted counter by the full window total. A production adapter must preserve the distinction between reporting event increments and reading an aggregate. Replaying the same window into an additive counter would double-count failures.

The window is fixed deliberately. This is a bounded demonstration, not a rolling-window service or a mail sender. The discovery check verifies capability presence, not authenticated reporting or query semantics. Its value is to make both the integration preflight and the local decision inspectable before connecting ingestion, querying, scheduling, and delivery.

## Replace the adapter without changing what failure means

For a hosted implementation, emit terminal outcomes from the pipeline, store the failure metric, and poll a recent-window aggregate. Make the dashboard and alert evaluator consume the same normalized snapshot. Keep run IDs in logs so the email can direct the operator to the relevant investigation, without requiring a rule to parse arbitrary message text. Use the discovered paths and capability schemas to implement the adapter. Don't assume the local `Snapshot` object is a hosted request body. Validate query and aggregation behavior against the intended window before directing operational alerts to it. The portable contract is the application interface above; provider request encoding and response normalization remain adapter responsibilities. A successful switch means that the same completed window produces the same logical count and breach decision. Matching method names alone proves little, because two adapters can assign different meanings to a reported value while exposing identical TypeScript signatures.

Preserve semantics before switching traffic.

Notification delivery belongs outside the metrics adapter. A separate component takes a breach transition and hands an email to the chosen delivery service. Authenticated Infrai calls use a Bearer key loaded from `process.env.INFRAI_API_KEY`; the public discovery request above intentionally needs none. For network integration, check status, surface error bodies, back off on rate limiting, honor retry guidance, and make retried writes idempotent. Those responsibilities should survive a provider change.

A practical cutover is to run old and new adapters against the same recorded terminal events, then compare normalized counts for completed windows before switching the alert reader. Treat a disagreement as a reason to inspect aggregation or event identity. Never sum both providers' results during cutover. That would turn migration validation into a false incident.

## What I would change at scale

I would first persist alert state and the ingestion checkpoint. The sample's in-memory state disappears on restart, so a production poller needs durable breach state and a delivery key tied to the rule and incident. Otherwise a restart can generate another email for the same active breach. Recovery and re-arming need an explicit policy too.

Then I would move event deduplication and window calculation to a durable process, and add an independent check that the nightly run completed. A missing job cannot emit its own failure counter. Keep that completion check separate from how many records failed during a run.

The founder's test is revenue per hour: does maintaining the next piece of alert machinery protect more customer value than the feature it displaces? Ship weekly. Outsource the undifferentiated. A short custom rule can earn its keep, but building a notification platform around it changes the trade-off.

## Choose the operating burden deliberately

These alternatives solve different portions of the same workflow. The comparison is about responsibility, not a ranking by price.

| Option | Strong fit in this pipeline | Responsibility to weigh |
| --- | --- | --- |
| Prometheus | Metrics-centered instrumentation and counter semantics | Choose how to operate the surrounding dashboard and alert delivery stack |
| Grafana | Dashboard exploration and alert-rule workflows | Keep event definitions independent of visualization and rule configuration |
| Datadog | A specialist platform to evaluate for logs, metrics, and monitoring | Assess the broader platform integration against the narrow nightly-import job |
| Healthchecks | Detecting whether a scheduled run checked in | Pair completion monitoring with record-level failure measurements |
| Infrai | Metrics storage and queries alongside other backend services under one key | Own the polling rule and connect a separate notification transport |

Prometheus's instrumentation guidance is directly useful for avoiding record-level labels. Grafana deserves evaluation when dashboard exploration and alert management become the central job. Datadog is another specialist choice when the operational scope extends across logs and metrics; evaluate that broader scope against the effort justified by one nightly pipeline.

Healthchecks addresses a different signal: did the scheduled job check in? It is the better fit for a nightly pipeline that sometimes never starts. Completion monitoring does not replace terminal-failure counting. The signals can disagree for valid reasons: a job may finish with rejected records, or fail to run at all.

Prefer a specialist alerting workflow when managing delivery policy has become the larger operational problem. The reason to keep a small adapter is to make that later choice affordable in engineering time, not to promise a zero-effort migration.

## Sources and References

- [Prometheus instrumentation guidance](https://prometheus.io/docs/practices/instrumentation/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this application-owned rule boundary fits your nightly pipeline, start with the [metrics failure-alerting guide](https://docs.infrai.cc/en/guides/metrics/answers/best-simple-metrics-based-failure-alerting-for-saas-api/) and validate the adapter contract before connecting email delivery.
