# Node.js REST Auth API: How to Audit Login Recovery in 2026

A storefront password reset can hand over access to saved addresses and order history. That changes the selection question for a plain REST signup and login API: can you prove what happens after someone loses access, including what happens to sessions that already exist?

TL;DR: choose an account recovery path you can exercise and audit. Require an indistinguishable request response, an expiring single-use reset credential, and a deliberate session invalidation policy. Compare implementations with the same acceptance tests. A low headline price cannot establish those properties.

An alternative auth API earns its place by meeting that recovery contract. For a one-person SaaS, revenue per hour is a useful engineering lens: count the hours spent implementing recovery, investigating support requests, and demonstrating the result to a reviewer. Outsource the undifferentiated work when the recovery contract fits. Keep the acceptance criteria under your control so you can ship weekly without reopening the security design each time.

## 1. What must a plain REST auth API prove about password recovery?

Start with the account recovery paths, before choosing the authentication API. Email signup and login make an inbox a natural recovery channel, but possession of that inbox has consequences: a reset changes who can establish a new authenticated session. OWASP's Authentication Cheat Sheet calls for a secure password recovery mechanism and generic authentication responses; it also discusses reauthentication after risk events and session invalidation. Use those principles to define the behavior you need, rather than treating a successful email delivery as the finish line.

The concrete constraint here is auditability.

A buyer may still have a valid session on a shared tablet when a password reset finishes elsewhere. The design below chooses to invalidate every earlier session when the password changes. The trade-off is login friction, but it gives the audit a clear rule: a session created under an earlier credential version no longer grants account access. This is a proposed storefront policy, not a claim that every application needs the same policy.

Make failure boring.

For both an existing account and an unknown email, the request endpoint should return the same public status and message. Put account lookup and delivery behind an asynchronous boundary so a synchronous difference does not become an obvious account-discovery signal. Generic wording alone is insufficient if the status code or response timing still exposes which addresses exist. Apply abuse controls to the public request path independently of whether an account is found.

There is another recovery path to decide explicitly: the buyer no longer controls the inbox. Do not let a support agent bypass recovery merely because a caller knows an order number or a shipping address. Define a separate verification and escalation policy, or decline the recovery when adequate evidence is unavailable. The code below deliberately implements only inbox-based recovery; it cannot decide the support policy for you.

## 2. Build the smallest executable recovery model

The following three TypeScript blocks form one file, in order. Run the combined file in a TypeScript-capable runtime with the standard Node.js modules available. This is an executable acceptance model, with in-memory state and a fake delivery sink. It has no HTTP server or production mail transport. Its purpose is to make the credential transition inspectable before binding it to a provider or database.

First, define the state that an audit needs to distinguish. The example fixture is a fictional storefront buyer. The clock is injected so an expiry check does not depend on waiting. A 15-minute token lifetime is an example policy choice, not a standard-mandated duration.

```ts
import { createHash, randomBytes, scryptSync } from 'node:crypto';
import assert from 'node:assert/strict';

type Account = {
  id: string;
  passwordHash: string;
  credentialVersion: number;
};
type Reset = {
  accountId: string;
  credentialVersion: number;
  expiresAt: number;
};
type Audit = {
  event: 'recovery_issued' | 'recovery_completed';
  accountId: string;
  at: number;
};

const accounts = new Map<string, Account>([
  ['buyer@example.test', {
    id: 'store-buyer-17',
    passwordHash: '',
    credentialVersion: 0,
  }],
]);
const resets = new Map<string, Reset>();
const audit: Audit[] = [];
const deliveries: { email: string; token: string }[] = [];
const lifetimeMs = 15 * 60 * 1000;
const digest = (token: string): string =>
  createHash('sha256').update(token).digest('hex');

function hashPassword(password: string): string {
  const salt = randomBytes(16).toString('hex');
  const key = scryptSync(password, salt, 64).toString('hex');
  return `scrypt:${salt}:${key}`;
}
```

The reset store holds a digest of the random credential. The delivery sink holds the raw value only to make the exercise runnable; replace that sink with a delivery adapter, and never include it in application logs. Passwords take a separate path through a salted password hashing function. The synchronous hash keeps this small example readable; a request-serving implementation needs an asynchronous hashing path and capacity limits.

Second, implement issuance and redemption. Treat issuance as background work after the public request has been acknowledged. The request adapter should always produce the same response, such as “If the account exists, recovery instructions will be sent.” It must not return the token or the account lookup result.

```ts
function issueRecovery(email: string, now: number): void {
  const account = accounts.get(email);
  if (!account) return;

  const token = randomBytes(32).toString('hex');
  resets.set(digest(token), {
    accountId: account.id,
    credentialVersion: account.credentialVersion,
    expiresAt: now + lifetimeMs,
  });
  deliveries.push({ email, token });
  audit.push({
    event: 'recovery_issued', accountId: account.id, at: now,
  });
}

function redeemRecovery(
  token: string, newPassword: string, now: number,
): boolean {
  const key = digest(token);
  const reset = resets.get(key);
  if (!reset || now >= reset.expiresAt) return false;

  const account = [...accounts.values()].find(
    candidate => candidate.id === reset.accountId,
  );
  if (!account ||
      account.credentialVersion !== reset.credentialVersion) {
    return false;
  }

  const nextHash = hashPassword(newPassword);
  account.passwordHash = nextHash;
  account.credentialVersion += 1;
  resets.delete(key);
  audit.push({
    event: 'recovery_completed', accountId: account.id, at: now,
  });
  return true;
}

function sessionIsCurrent(
  account: Account, sessionVersion: number,
): boolean {
  return account.credentialVersion === sessionVersion;
}
```

The version check has two jobs.

It rejects sessions established before the reset, provided protected requests actually enforce the check. It also rejects another outstanding recovery token issued against the old version. Merely deleting the redeemed token would leave that second credential usable.

This model performs the check and mutation synchronously in one process. A database-backed implementation must consume the reset credential, update the password and credential version, and persist the completion event within one transaction. Use a conditional update or row lock to ensure two concurrent redemptions cannot both commit. An application-level check followed by an unrelated update leaves a race, even if each function passes a sequential unit test.

This approach is not suitable for production deployment as written.

Keep scope honest: these functions do not validate password policy, enforce rate limits, authenticate normal login, or deliver an email. Apply the same password policy as signup before redemption, serve the flow over a protected transport, and construct reset links from a configured trusted origin. Those are integration requirements, not properties established by the snippet.

## 3. Turn the transition into reviewable evidence

Third, exercise replay, expiry, and outstanding sessions. These assertions are executable continuation code for the same file. The numbers are fixtures, not measurements. Notice that the second token is issued before redemption: this catches an implementation that only invalidates the exact token it consumed.

```ts
const startedAt = 1_000_000;
const buyer = accounts.get('buyer@example.test')!;
const oldSessionVersion = buyer.credentialVersion;

issueRecovery('buyer@example.test', startedAt);
issueRecovery('buyer@example.test', startedAt + 1);
const first = deliveries[0]!.token;
const second = deliveries[1]!.token;

assert.equal(
  redeemRecovery(first, 'new-example-passphrase', startedAt + 2),
  true,
);
assert.equal(sessionIsCurrent(buyer, oldSessionVersion), false);
assert.equal(
  redeemRecovery(first, 'replay-passphrase', startedAt + 3),
  false,
);
assert.equal(
  redeemRecovery(second, 'other-passphrase', startedAt + 3),
  false,
);

issueRecovery('buyer@example.test', startedAt + 4);
const expired = deliveries[2]!.token;
assert.equal(
  redeemRecovery(
    expired, 'expired-passphrase', startedAt + 4 + lifetimeMs,
  ),
  false,
);
const deliveryCount = deliveries.length;
issueRecovery('unknown@example.test', startedAt + 5);
assert.equal(deliveries.length, deliveryCount);
assert.equal(
  audit.filter(entry => entry.event === 'recovery_completed').length,
  1,
);
```

Passing these checks establishes only the model's sequential behavior. The next evidence comes from the deployed adapters: submit an unknown and a known email, compare their public responses, then redeem one credential concurrently against the real database. Require exactly one committed password change. Check an existing buyer session against a protected order-history request afterward; inspecting a version number in a test object does not prove that the authorization middleware uses it.

Delivery failure deserves its own test.

A failed email attempt must not change the password, and retrying delivery must not silently extend a credential's expiry. Queue delivery through an outbox written with issuance state so a process crash between persistence and delivery can be recovered. Decide whether a retry resends the original credential or issues a replacement, then test that rule. The in-memory delivery array provides no evidence about either crash recovery or delivery guarantees.

An auditor needs a useful event trail, but a trail containing reset credentials creates another recovery channel.

Keep raw tokens, passwords, and reset URLs out of logs. In a production event schema, add a correlation identifier and enough context to connect issuance, delivery outcome, redemption, and session enforcement. Choose access controls and retention for those records. The example's account ID and event timestamp are a starting point for an acceptance model, not a complete audit record.

For selection, use this same exercise against each candidate's supported recovery path.

Record whether session invalidation is immediate, requires an extra operation, or depends on application middleware. Ask who owns delivery retries and what evidence survives a failure. If the answers require custom state, include that maintenance in the decision. REST endpoint simplicity is helpful, but it does not remove the work of joining recovery to storefront authorization.

## 4. What I would change at scale

Move state transitions into transactional storage, bound hashing concurrency, expire unused reset records, and measure delivery delay and redemption failures without recording secrets. Test session caches explicitly: a cached credential version needs an invalidation rule that matches the promised revocation behavior.

Operational load changes the balance.

Running every part yourself gives you direct control of the recovery policy, while taking responsibility for delivery, abuse handling, and on-call investigation. Delegating those functions can reduce that workload when the integration still exposes the evidence you need. Neither choice excuses an untested recovery path.

Before the next weekly release, require one successful reset, one rejected replay, one rejected expired credential, and one rejected earlier session through the actual application. Keep those results with the release evidence. That is a bounded task a solo founder can repeat, and it makes account recovery a concrete selection criterion instead of another feature checkbox.

## References

The source below supports the authentication and recovery principles. Token lifetime, fixture data, and credential-version mechanics are explicit design choices in the example.

## Sources

- OWASP Authentication Cheat Sheet — generic authentication responses, secure recovery, reauthentication after risk events, password controls, and session handling: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
