# Node.js SMS Code for Fintech Signup — Generating Expiring One-Time Passwords

Before generating one-time passwords in Node.js code and sending them via an SMS API, choose who owns challenge verification. For a one-person fintech SaaS, that decision determines how much authentication work competes with the next weekly release.

| Approach | Application work | Main trade-off |
| --- | --- | --- |
| Application-owned OTP plus an SMS transport API | Generate, store, expire, throttle, and consume challenges | More control; more security behavior to maintain |
| Delegated challenge verification | Connect signup state to a documented challenge lifecycle | Less challenge logic; external lifecycle constraints |

Short answer: generate a six-digit SMS OTP with a cryptographic random generator, send it through an authenticated server-side API adapter, and accept it only through an expiring, attempt-limited, atomic verification operation. For fintech account signup, send a verification link that opens the pending signup screen alongside the code. Treat phone verification as one enrollment step; it does not establish a customer's legal identity.

The recommendation is to choose delegated verification when its documented lifecycle fits the signup flow and integration effort is the deciding constraint. Use application-owned challenges when a concrete requirement justifies their maintenance. The code below illustrates that second choice without tying the signup process to a commercial service.

## What must the signup link actually prove?

Keep enrollment pending.

A link can take the user to a verification screen without carrying the secret that completes enrollment. In this design, the signup session identifies the pending account, the link opens the screen, and the user enters the separately displayed SMS code there. Opening the link alone cannot verify the phone. This avoids designing a bearer-token link while still delivering the requested verification link during signup.

That costs a little interaction. It also makes the acceptance rule explicit: a valid challenge must match the pending signup, the intended phone number, and the enrollment purpose. A password-reset challenge must never complete account signup. Cross-device behavior needs a separate decision because a browser opened from an SMS may not have the original signup session; define an authenticated handoff before promising that experience.

NIST's digital identity guidance treats authentication over the public telephone network as restricted and says out-of-band authentication is not phishing resistant. For a fintech product, successful SMS verification should therefore update a narrowly scoped phone-verification state. Identity proofing, access to funds, and subsequent authentication policy remain separate decisions. These are security boundaries, not claims that a particular enrollment design satisfies a regulatory regime.

## Criterion one: count the work required to ship weekly

Measure integration effort in maintained behaviors.

A successful API request is a small part of the job. The application still has to connect the delivery attempt to a signup, decide whether a resend replaces the challenge, protect verification attempts, and explain what the customer should do after a timeout. Those decisions exist with either approach, although a delegated service may own some of their enforcement.

Before outsourcing challenge verification, check the documented expiration rules, resend behavior, attempt limits, and verification result semantics. A lifecycle mismatch can create application glue that erases the expected reduction in work. Before owning it, budget for concurrency tests and shared storage. Outsource the undifferentiated work when the contract fits.

Use a revenue-per-hour lens: compare the engineering hours needed to launch and maintain each path with the feature work those hours would displace. This is a decision method, not a claim about a provider's price or a measured conversion lift. The useful question is which implementation leaves enough capacity to ship weekly while keeping enrollment failures diagnosable.

## Criterion two: make acceptance independent of delivery

An SMS API accepting a request does not prove the user received the message. A delivery notification does not prove the user entered the code. Only the verification operation should move the pending signup into a phone-verified state.

For the example, choose a six-digit code, a 300-second lifetime, and a maximum of five failed guesses per challenge. These are explicit example settings, not a universal fintech policy. NIST specifies at least six decimal digits for this kind of secret and requires rate limiting for short secrets. The exact expiry and abuse controls need a product security decision. Add issuance limits by account and destination, with network signals as supporting evidence; creating a fresh challenge must not give an attacker an unlimited new guessing budget.

Store a keyed digest instead of a plaintext code.

A six-digit space is small enough that an unkeyed hash alone offers little protection against offline enumeration. Keep the digest key separate from the challenge records. Expiration and successful consumption must be checked in the storage operation itself, so two simultaneous submissions cannot both succeed.

Resends deserve a defined rule. This example replaces the active challenge for the signup before sending. If transport fails, the previous code is already invalid. That is a deliberate simplicity trade-off; the UI should offer a controlled retry instead of claiming the old code still works.

## How does Node.js code send one-time passwords through an SMS API?

The following TypeScript targets Node.js and uses its built-in cryptographic functions and Fetch API. The storage interface is an implementation boundary: its comments describe required atomic behavior, not behavior supplied by this snippet. Use a shared transactional store for deployed workers. An in-memory map would lose challenges on restart and would not coordinate multiple processes.

The HTTP request builder is also supplied by the integration. Map the chosen transport's documented URL, authentication, and payload there. This avoids presenting an invented generic JSON body as a real SMS API contract.

```ts
import { createHmac, randomInt, randomUUID } from "node:crypto";

type Challenge = {
  id: string;
  signupId: string;
  phone: string;
  digest: string;
  expiresAt: number;
  maxFailures: number;
};

type Store = {
  // Atomically replace the active enrollment challenge for this signup.
  replace(record: Challenge): Promise<void>;
  // Atomically check binding, expiry, failure count, and digest.
  // Count a mismatch; consume a match once; use constant-time comparison.
  consume(input: {
    id: string;
    signupId: string;
    phone: string;
    digest: string;
    now: number;
  }): Promise<boolean>;
};

export function enrollmentOtp(deps: {
  store: Store;
  digestKey: Buffer;
  verificationPage: URL;
  makeSmsRequest: (phone: string, text: string) => Request;
}) {
  if (deps.digestKey.length < 32) throw new Error("Digest key too short");
  if (deps.verificationPage.protocol !== "https:") {
    throw new Error("Verification page requires HTTPS");
  }

  const digest = (id: string, code: string): string =>
    createHmac("sha256", deps.digestKey)
      .update(JSON.stringify(["signup-phone", id, code]))
      .digest("hex");

  return {
    async issue(signupId: string, phone: string): Promise<string> {
      // The caller must authorize this signup and enforce issuance limits.
      const id = randomUUID();
      const code = randomInt(0, 1_000_000).toString().padStart(6, "0");
      await deps.store.replace({
        id, signupId, phone, digest: digest(id, code),
        expiresAt: Date.now() + 300_000, maxFailures: 5,
      });
      const text = `Verify your signup: ${deps.verificationPage.href} ` +
        `Code: ${code}. Expires in 5 minutes. Do not share this code.`;
      const request = deps.makeSmsRequest(phone, text);
      if (new URL(request.url).protocol !== "https:") {
        throw new Error("SMS API requires HTTPS");
      }
      const response = await fetch(request, {
        signal: AbortSignal.timeout(5_000), redirect: "error",
      });
      await response.body?.cancel();
      if (!response.ok) throw new Error("SMS request was not accepted");
      return id;
    },

    async verify(
      signupId: string, phone: string, id: string, code: string,
    ): Promise<boolean> {
      // Bind signupId and phone to server-side signup state.
      if (!/^[0-9]{6}$/.test(code)) return false;
      return deps.store.consume({
        id, signupId, phone, digest: digest(id, code), now: Date.now(),
      });
    },
  };
}
```

Provision the digest key from a secret store; the 32-byte minimum above is an example configuration requirement. Keep both the SMS API credentials and the request builder on the server. The verification page should be a fixed application-controlled destination, not a URL supplied by a signup request. Validate and normalize the phone number before calling `issue`.

There are two contracts to finish before deploying this example. First, the transport adapter must interpret the service's documented acceptance response: if it reports a message rejection inside a successful HTTP response, inspect that body instead of using the illustrated status-only check. Second, challenge consumption must lead to a durable signup transition. Make the phone-verification update and consumption transactional, or preserve a durable success record that lets a retry complete the same transition. Otherwise, a crash between those writes can strand a user with a consumed code and an unverified account. Consider a test signup with two browser tabs: both submit the same correct code before either response arrives. The store must serialize acceptance so only one request consumes the challenge, while the other request can read the durable signup status without granting a second authorization. If the successful request loses its response, a subsequent status check must still show the verified phone. This is a test scenario, not an observed production incident; it exposes the transaction requirement before deployment.

Don't skip that test.

## When owning the challenge is worth the work

Application-owned verification is the runner-up when integration effort alone decides. It becomes reasonable when an explicit enrollment requirement needs application-controlled expiry, challenge binding, or transactional acceptance that a delegated lifecycle cannot express. Confirm that limitation from the relevant service contract before building around it.

Test the awkward paths first: a code beginning with zero, a wrong phone binding, expiry at the boundary, five failed guesses, resend invalidation, and two concurrent correct submissions. The concurrent case must produce one successful consumption. Test malformed inputs too; the early format rejection in the example does not replace endpoint throttling.

Stage deployment with a transport stub and controlled test destinations. Verify that a timeout leaves signup pending. A timeout is ambiguous: the remote service may have accepted the message before the response was lost. Automatic retries therefore need documented transport idempotency or an explicit duplicate-message policy.

Do not silently regenerate a different code inside a network retry.

Keep observability small and useful. Record an internal challenge identifier, issuance outcome, verification outcome, expiry, and transport latency. Exclude the OTP, message body, authorization headers, and full phone number from logs. Separate transport acceptance from signup completion so support can identify the failing step without seeing a customer's secret.

For a solo founder, the acceptance test is practical: can a customer finish signup, can failures be explained, and can the next weekly release proceed without another custom authentication subsystem to maintain? Choose the lifecycle that meets those conditions with the least ongoing integration work.

## References

- Node.js cryptographic random integers, UUIDs, HMAC, and constant-time comparison: https://nodejs.org/api/crypto.html
- Node.js Fetch API and abort signals: https://nodejs.org/api/globals.html
- NIST digital identity guidance, out-of-band secrets and restricted authenticators: https://pages.nist.gov/800-63-4/sp800-63b.html
- OWASP authentication guidance, throttling and generic responses: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP logging guidance, sensitive data exclusions: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
