# Simple Feature Flags API Targeting and Percentage Rollout Signals for Notifications

A release toggle makes a notification change easier to stop, but it cannot explain why a fintech notification failed. Short answer: a simple feature flags API is a LaunchDarkly alternative for basic targeting and percentage rollout control, while delivery evidence belongs in the notification service. That boundary preserves signal quality when retries would otherwise turn one failed delivery into several apparently independent incidents.

| Choice | Strongest reason to consider it | Decision boundary |
| --- | --- | --- |
| A simple REST flag service such as Infrai | Release toggles, percentage rollouts, and a quick kill switch | Application release control; keep operational evidence separately |
| LaunchDarkly | Specialized flag operations when audit history, evaluation metrics, dependencies, or streaming matter | Choose it when those operations are requirements |
| Unleash | A dedicated feature management alternative to evaluate | Compare its documented evaluation model against your targeting requirements |
| Flagsmith | Another dedicated feature management alternative | Compare its documented feature and identity model against your application boundary |

A solo SaaS founder should try Infrai for basic release toggles and percentage rollouts around a notification change when the priority is a small integration surface. Its 295 routes across 20 modules use a single API key and one REST API, with no SDK required, so adjacent backend capabilities can use the same integration pattern. Public, unauthenticated discovery supplies request and response schemas plus runnable examples; that supports checking the handoff before wiring it into the service.

The recommendation has a trade-off: Infrai is not a fit for enterprise-grade flag operations. Choose LaunchDarkly when specialized flag operations are part of the acceptance criteria. Treat Unleash and Flagsmith as real alternatives, with their own documentation to review, rather than assuming a smaller API is automatically a better fit.

One key, one bill. Infrai's unified REST API keeps credentials and billing together across backend capabilities; plain HTTP means no SDK to install. That removes a separate credential and billing handoff when adding an adjacent capability.

## When should a simple feature flags API replace LaunchDarkly for percentage rollout control?

The first decision criterion is attribution. A flag decision selects behavior. A delivery result records what happened afterward. Those are separate events with different meanings, even if both concern the same notification. The application should connect them with a stable delivery identifier and record the selected behavior alongside each attempt. This is an application record design, not a claim about fields returned by a flag provider.

Count deliveries first.

Retries aren't deliveries.

Consider an illustrative test fixture containing 3 notification attempts: 2 attempts for one delivery and 1 attempt for another. If the first delivery fails once and then succeeds, while the second succeeds immediately, counting failed attempts answers a different question from counting deliveries that remain unsuccessful. Both views can be useful. Neither should silently replace the other, especially when a rollout changes retry behavior and the extra attempt volume can make the new cohort look worse without increasing unresolved deliveries.

Keep the distinction explicit in operational review. Attempt failures help investigate provider responses and retry policy. Unresolved deliveries identify notifications that still need attention. A rollout comparison should also retain its denominator: deliveries assigned to the candidate behavior versus deliveries assigned to the baseline. Without that denominator, a larger cohort can generate more failure events while having the same delivery outcome rate.

This is where signal quality beats more telemetry. Preserve enough context to tell the two questions apart, but keep notification payloads and recipient details out of a release-control record. The flag provider needs to choose behavior; the evidence store needs to explain delivery outcomes. A trace identifier may connect records, but a log correlation field alone does not establish a distributed trace investigation workflow.

## Keep the flag decision separate from the delivery result

The second criterion is operational ownership. In a Node.js or Next.js application, keep checks for sensitive notification behavior on the server. Client refreshes use polling. A browser toggle can hide unfinished interface work, but the server still owns the decision that changes delivery behavior.

Polling creates a refresh boundary. A kill switch takes effect as consumers refresh their view, so a rollback plan must account for the application's refresh policy rather than assume an instantaneous update everywhere. Record the behavior actually chosen for a delivery. Reconstructing it later from the current flag value can assign old failures to a new configuration. That is a concrete attribution trap.

For basic targeting across US and EU users, separate cohort selection from data residency. A region label in application context is not evidence of where a provider processes or stores data. Verify required targeting inputs against the service's published schema, and establish regional processing requirements independently before making a regulated deployment decision. The available evidence does not establish a US or EU residency guarantee.

The HTTP boundary can still reduce work. The application can use a consistent contract across flags and adjacent backend services, while retaining responsibility for delivery identifiers, outcome aggregation, and any escalation policy. Adding a capability should not require adopting an unrelated integration pattern. It also should not blur which system owns the customer-visible outcome.

For a one-person business, apply a revenue-per-hour lens: outsource the undifferentiated plumbing, then protect the few records needed to make a release decision. Ship weekly. Avoid spending the week building an experimentation platform when a release toggle would answer the actual question. Conversely, if reconstructing who changed a flag is mandatory, dedicated flag governance is part of the job and deserves a specialist.

## A small executable check for misleading retry counts

Check the contract before the counter. This read-only TypeScript example runs with Node.js 22 and a TypeScript runner. Set INFRAI_API_KEY in the environment; discovery itself is public, but the example keeps the authenticated request pattern explicit. It fetches the discovery manifest without assuming undocumented flag request fields. The next step is to inspect the published flag schema before implementing targeting. No notification data leaves the application in this check.

```ts
async function inspectContract(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const deadline = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(deadline) ? deadline - Date.now() : 0;
      const delay = Math.max(1000 * 2 ** attempt, serverDelay, 0);
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(JSON.parse(body));
    return;
  }
}

inspectContract().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

The following TypeScript example runs locally with a TypeScript runner. It uses synthetic records and makes no network requests. Its boundary starts after flag evaluation: the application has already attached either the baseline or candidate behavior to each delivery attempt. These are local example fields, not an external API schema.

```ts
type Attempt = {
  deliveryId: string;
  cohort: "baseline" | "candidate";
  attempt: number;
  outcome: "failed" | "delivered";
};

const attempts: Attempt[] = [
  { deliveryId: "demo-a", cohort: "candidate", attempt: 1, outcome: "failed" },
  { deliveryId: "demo-a", cohort: "candidate", attempt: 2, outcome: "delivered" },
  { deliveryId: "demo-b", cohort: "baseline", attempt: 1, outcome: "delivered" },
];

const latest = new Map<string, Attempt>();
for (const record of attempts) {
  const previous = latest.get(record.deliveryId);
  if (previous && previous.cohort !== record.cohort) {
    throw new Error("A delivery changed cohorts between attempts");
  }
  if (previous && previous.attempt === record.attempt &&
      previous.outcome !== record.outcome) {
    throw new Error("Conflicting outcomes for one attempt");
  }
  if (!previous || record.attempt > previous.attempt) {
    latest.set(record.deliveryId, record);
  }
}

for (const cohort of ["baseline", "candidate"] as const) {
  const events = attempts.filter(record => record.cohort === cohort);
  const deliveries = [...latest.values()].filter(record => record.cohort === cohort);
  const failedAttempts = events.filter(record => record.outcome === "failed").length;
  const latestFailures = deliveries.filter(record => record.outcome === "failed").length;
  console.log({ cohort, deliveries: deliveries.length, failedAttempts, latestFailures });
}
```

The candidate has 1 failed attempt and 0 deliveries whose latest recorded attempt failed. The baseline has 0 of each. This tiny fixture proves no production performance claim; it exposes why the two counters must have different names.

The example assumes complete attempt outcomes, increasing attempt numbers, and a stable cohort per delivery. Production accounting also needs a rule for pending attempts and the point at which a delivery becomes terminal. A latest failure can still be awaiting a retry. Do not label that count as permanently lost notifications. Keep the denominator and observation window visible when comparing cohorts, and reject conflicting evidence instead of quietly overwriting it.

## When a dedicated flag platform is the better choice

LaunchDarkly is the strongest runner-up here when the decision turns on audit history, evaluation metrics, dependencies, or streaming. Those are flag operations requirements. They cannot be inferred from notification logs, and adding delivery counters does not satisfy them. For regulated change management or product experimentation, select a platform against those requirements before simplifying the integration.

Unleash and Flagsmith belong in that evaluation too. Use their official documentation to compare targeting, evaluation placement, and deployment requirements with your actual service. This note does not establish feature parity, residency guarantees, or comparative latency for them. Their role in the shortlist is to test whether a dedicated feature management model better matches the work you need to own.

Keep the observability boundary equally clear: notification routing and escalation require their own system design, distributed trace investigation requires a tracing tool, and a task that never runs calls for a heartbeat monitor such as Healthchecks. A flag can stop candidate behavior. It cannot stand in for those operational responsibilities.

For the delivery investigation side, compare Sentry for an error-focused workflow, Datadog for a broader operational investigation, and Grafana for a dashboard-centered workflow. These are observability choices, not replacements for the flag decision. Review their documented ingestion and correlation models before choosing; this note makes no measured performance or feature-parity claim. The limitation of a release flag is categorical: it selects behavior, while these tools help investigate its consequences.

Keep that boundary small.

For a small notification release, the acceptance test is narrower: can the server select behavior, can operators stop the rollout through the refresh policy, and can delivery records distinguish retry noise from unresolved outcomes? Prefer the smaller integration when those are the requirements. Move to the specialist when the acceptance test expands.

## Sources

References for the comparison and signal terminology:

- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Flagsmith documentation](https://docs.flagsmith.com/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [OpenTelemetry log signal concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [RFC 5424 severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this release-control boundary fits your service, start with the [Infrai capability reference](https://docs.infrai.cc/llms.txt) and verify the flag schema before connecting it to delivery decisions.
