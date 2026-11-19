# SaaS Health Monitoring — Readiness, Liveness, Startup Probe Metrics for Support Tests

A support experiment can look worse simply because its tenant cohort spent more time unable to serve requests. For a simple SaaS app, health monitoring needs readiness, liveness, and startup probe evidence alongside metrics and logs before an outcome difference becomes a product decision.

TL;DR: For a containerized Node.js app, give startup, readiness, and liveness separate meanings, then mirror failed checks into logs and metric counters. Track current readiness with a gauge. Compare customer-support outcomes across tenant cohorts only alongside that operational evidence. Kubernetes can act on probes; a dashboard helps explain what happened. Neither establishes that the experiment caused the outcome.

Keep the evidence small. The useful unit is a decision per engineering hour, with revenue-per-hour as the constraint: enough signal to ship weekly without turning every release into a monitoring project.

## How should app health monitoring separate readiness, liveness, and startup probes?

Consider an illustrative experiment with two tenant cohorts, control and treatment. Both use the same support service, while a feature toggle selects the experiment behavior. Suppose the treatment cohort's support workflow depends on a component that is temporarily unable to accept work. Comparing its outcomes with control without accounting for that availability difference mixes product behavior with service availability. These are hypothetical conditions, not measured results.

Start with boundaries.

Readiness asks whether this instance should receive traffic. Liveness asks whether this process needs restarting. Startup asks whether initialization has finished. Putting a shared dependency check into liveness can turn a dependency interruption into repeated application restarts; making readiness always succeed hides the traffic decision that the experiment analysis needs. The Kubernetes probe documentation describes the distinct actions and how a startup probe gates the other checks.

There is a second trap: a pod serves requests from multiple tenants. Its readiness is an instance signal, not a tenant outcome. Attach cohort context to actual support-workflow events, then correlate their timestamps with instance health. Do not stamp every pod health event with whichever tenant happened to make the last request. That creates false attribution before the analysis even starts.

## Build the smallest useful health contract

The following TypeScript program is a local demonstration of the contract. Save it as `health.ts` and run it with `npx tsx health.ts` in a Node.js environment. It uses one health path with three query values and a separate metrics path. The state transition after 1,000 milliseconds is deliberately synthetic initialization. Replace that timer with completion of the application's real initialization before using the pattern in a service.

The read-only query also retrieves a remote metric snapshot without inventing cohort filters or assuming a response shape. Set `INFRAI_API_ORIGIN` to the service's documented HTTPS API origin and `INFRAI_API_KEY` to your credential. The program requires both. It prints the returned JSON as received; it doesn't claim that these local counters have already been ingested. Connecting their exporter is a separate integration task.

Each failed health request increments its own counter and emits a JSON log. The metrics response includes a readiness gauge. This is application-owned instrumentation; it makes no assumption about a telemetry vendor's ingestion schema.

```ts
import { createServer } from "node:http";

const origin = process.env.INFRAI_API_ORIGIN;
const apiKey = process.env.INFRAI_API_KEY;
if (!origin || !apiKey || new URL(origin).protocol !== "https:") {
  throw new Error("Set INFRAI_API_ORIGIN (HTTPS) and INFRAI_API_KEY.");
}

async function readMetricSnapshot() {
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch(new URL("/v1/metrics/query", origin), {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10000),
    });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const delay = retryAfter === null ? 0 : Number.isFinite(seconds)
        ? seconds * 1000 : Date.parse(retryAfter) - Date.now();
      const wait = Math.max(1000 * 2 ** attempt,
        Number.isFinite(delay) ? delay : 0);
      await response.text();
      await new Promise(resolve => setTimeout(resolve, wait));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Metric query ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Metric query retry budget exhausted.");
}

const state = { started: false, accepting: false, live: true };
const failures = { startup: 0, readiness: 0, liveness: 0 };
type Probe = keyof typeof failures;

function log(event: string, fields: Record<string, unknown>) {
  process.stdout.write(JSON.stringify({
    timestamp: new Date().toISOString(),
    instance: process.env.HOSTNAME ?? "local",
    event,
    ...fields,
  }) + "\n");
}

const server = createServer((req, res) => {
  const url = new URL(req.url ?? "/", "http://localhost");
  if (req.method !== "GET") {
    res.writeHead(405, { Allow: "GET" });
    res.end();
    return;
  }

  if (url.pathname === "/metrics") {
    const lines = [
      "# TYPE app_readiness gauge",
      `app_readiness ${Number(state.started && state.accepting)}`,
      "# TYPE app_probe_failures_total counter",
      ...Object.entries(failures).map(([probe, count]) =>
        `app_probe_failures_total{probe="${probe}"} ${count}`),
    ];
    res.writeHead(200, { "Content-Type": "text/plain; version=0.0.4" });
    res.end(lines.join("\n") + "\n");
    return;
  }

  if (url.pathname !== "/health") {
    res.writeHead(404);
    res.end();
    return;
  }

  const probe = url.searchParams.get("probe");
  if (probe !== "startup" && probe !== "readiness" && probe !== "liveness") {
    res.writeHead(400);
    res.end("Choose startup, readiness, or liveness.\n");
    return;
  }

  const kind: Probe = probe;
  const healthy = kind === "startup" ? state.started
    : kind === "readiness" ? state.started && state.accepting
    : state.live;
  if (!healthy) {
    failures[kind] += 1;
    log("probe_failed", { probe: kind, ready: state.accepting });
  }
  res.writeHead(healthy ? 200 : 503, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ probe: kind, healthy }));
});

server.listen(3000, "0.0.0.0", () => {
  log("initializing", { ready: false });
  setTimeout(() => {
    state.started = true;
    state.accepting = true;
    log("readiness_changed", { ready: true });
  }, 1000);
});

process.once("SIGTERM", () => {
  state.accepting = false;
  log("readiness_changed", { ready: false });
  server.close();
});

readMetricSnapshot().then(snapshot => {
  log("remote_metric_snapshot", { snapshot });
}).catch(error => {
  log("remote_metric_query_failed", { error: String(error) });
});
```

Point the Kubernetes startup probe at `/health?probe=startup`, readiness at `/health?probe=readiness`, and liveness at `/health?probe=liveness`, using container port 3000. Set their periods, timeouts, and failure thresholds explicitly for the workload. Startup needs an initialization budget; readiness needs a traffic-removal budget; liveness needs a restart budget. Copying one threshold across all three obscures those different decisions. In Docker, the same endpoints provide health observations, but do not assume a health status alone configures a restart policy.

This sample's liveness predicate is intentionally narrow: a responding process is alive. It does not diagnose a blocked event loop from inside that same loop; the platform's request timeout supplies evidence the handler cannot emit. Likewise, an unreachable process cannot log its own failed probe request. Collect platform probe failures too. Otherwise a dashboard can look quiet during the most relevant interruption.

The shutdown handler demonstrates a state transition, not a complete deployment draining policy. Align termination grace and traffic draining with the platform before relying on it for live support requests.

## Read the counters without inventing experiment evidence

Probe failures are observations, not a count of affected customers. A shorter probe interval produces more failed observations during the same interruption. Restarts reset these in-memory counters. Compare counter increases over a consistent window, retaining instance identity and accounting for resets, rather than summing raw process totals and calling the result downtime.

For the support experiment, preserve the cohort assignment with each workflow outcome and its timestamp. Keep the assignment stable for the comparison window. The feature-toggle pattern helps separate deployment from exposure, but a flag alone does not supply an experiment analysis. Outcome definitions and the comparison window belong in the experiment plan.

A useful review asks whether control and treatment had comparable exposure to service degradation before interpreting their outcome difference. If an unhealthy instance served both cohorts, keep that shared exposure visible. If the evidence cannot distinguish exposure, say so and gather more before making a causal claim. A current readiness gauge cannot reconstruct last Tuesday's support queue.

Keep request correlation separate from health polling. Support-workflow logs can carry `trace_id` and `span_id` when those identifiers exist; probe requests usually do not represent a customer transaction. Timestamp correlation is useful, but timestamps and identifiers do not create a distributed tracing view or a span tree.

## What I would change at scale

At higher traffic, retain state transitions while reducing repetitive failure logs, and keep counters for the full observation stream. Avoid a tenant identifier on every metric series; put detailed tenant context in the workflow evidence instead. That preserves the ability to investigate a cohort without multiplying operational noise on each scrape.

Add external availability checks and a heartbeat tool for scheduled work. A healthy web process does not prove a support follow-up job ran. Before the experiment becomes operationally critical, define who receives a notification and what action they take; storing a metric does not deliver that notification.

## Choose the tool for the missing signal

Outsource the undifferentiated. Keeping collectors alive is a poor weekly feature goal for a one-person SaaS, though owning a small health contract is still useful. Choose tooling by the evidence it adds and the maintenance it removes.

| Option | Useful role in this build | Boundary to keep explicit |
| --- | --- | --- |
| Prometheus | Collect the sample's counters and readiness gauge as time series. | Metric collection alone does not explain a support workflow; preserve application logs and configure the surrounding operations. |
| Datadog | Consider it when a broader managed monitoring workflow is the main requirement. | It adds another monitoring system to configure; evaluate its fit against the actual investigation and notification workflow. |
| Grafana | Use dashboards to place cohort workflow evidence beside operational time series. | Visualization depends on the data sources you connect; it cannot repair missing cohort assignment or availability history. |
| Healthchecks | Monitor whether scheduled support jobs send their expected heartbeats. | A job heartbeat answers a different question from an HTTP readiness probe or a customer outcome comparison. |

Infrai offers one key, one bill, and a single REST API across backend capabilities; switching the vendor behind a capability keeps application code on that contract. Plain HTTP calls need no SDK, and public, self-describing discovery helps inspect request and response schemas before wiring an exporter. The trade-off is scope: this is not a full replacement for a dedicated uptime platform. For this workflow, treat logs and metrics as evidence storage; plan query polling and separate notification delivery, use log identifiers for cross-service correlation, and pair scheduled jobs with a dedicated heartbeat monitor. Choose Datadog for a broader managed monitoring workflow, or Healthchecks for scheduled-job heartbeats, when those are the deciding requirements.

The decision rule is practical: instrument the app's three health states first, preserve the cohort evidence needed for the support experiment, and add the service that closes the remaining observation gap. More dashboard panels cannot rescue a comparison whose availability exposure was never recorded.

## Sources

References for probe semantics, metric types, feature exposure, and the compared tools:

- [Kubernetes, configure liveness, readiness, and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Docker, HEALTHCHECK instruction](https://docs.docker.com/reference/dockerfile/#healthcheck)
- [Node.js, HTTP server API](https://nodejs.org/api/http.html)
- [Prometheus, metric types](https://prometheus.io/docs/concepts/metric_types/)
- [Prometheus, metric and label naming](https://prometheus.io/docs/practices/naming/)
- [Datadog, monitoring documentation](https://docs.datadoghq.com/monitors/)
- [Grafana, data sources](https://grafana.com/docs/grafana/latest/datasources/)
- [Healthchecks, heartbeat monitoring](https://healthchecks.io/docs/)
- [Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
