# Acorn Connect

**Common architectural specification · Draft 1 · Taskwell is the first planned reference implementation**

[Visitor walkthrough](../website/acorn-connect.md) · [Invariant Identity and Dynamic Resolution](INVARIANT-IDENTITY-AND-DYNAMIC-RESOLUTION.md) · [Mainstay privacy model](MAINSTAY-PRIVACY-MODEL.md)

## Decision

Let a person give an application continuing access to a defined collection
of records in an existing Acorn. The person approves the application,
operations, record types and duration in their wallet. The wallet enforces
that decision at each use. The application never needs to import the Acorn.

A connection grants **record access only**. Signing in, connecting storage,
sending work to a model and funding a purchase are separate decisions.
An application must work without assuming that their authorities coincide.

This document specifies behaviour and trust boundaries. Endpoint names,
message encodings, credential formats and production limits remain open.
The requirements below apply to future implementations.

## What exists today

[Hosted Taskwell](https://taskwell.safebox.dev/) has its own Keycloak client
in the OakGate realm, temporary sessions and a simulated assignment.
The private Taskwell harness runs funded assignments and keeps local
reports and recovery journals. Acorn already supports
[encrypted records](https://github.com/trbouma/safebox-acorn/blob/main/docs/ACORN-RECORD-MODEL.md).
The proposed invitation, scoped grant and record gateway still need to be
built. [Reconstructing an Acorn from recovery credentials](https://github.com/trbouma/safebox-acorn/blob/main/docs/STATELESS-WEB-INTEGRATION.md)
would give the application more authority than this specification permits.

## Responsibilities

| Participant | Authority in the Taskwell pilot |
| --- | --- |
| Person | Chooses an existing Acorn, checks the application and approves or revokes access in OakGate. |
| Identity provider | Authenticates the person to each application. Taskwell identifies its local account by validated issuer and subject. |
| Application | Taskwell authenticates as a registered service, binds the grant to one local account and requests only approved operations. |
| Wallet and record gateway | OakGate verifies control of the Acorn, records consent, enforces access and invokes Acorn record operations. |
| Acorn and storage services | Acorn handles keys, encryption and record versions. Spurline can retain encrypted events. Grove can hold encrypted attachments under a separate storage policy. |
| Inference and payment services | Clear402 receives only separately authorized work and payment. It receives no connection credential. |

The common contract does not require Keycloak, a particular relay or an
OakGate account in every deployment. Each wallet implementation must
provide equivalent consent and enforcement. In this pilot OakGate remains
online for access and can see the records it handles. Taskwell can see the
plaintext it receives. Neither service may assume a relay will enforce
application permissions.

## Pair an existing Acorn

1. **Invite.** In an authenticated wallet session, the holder selects
   Acorn Connect and the intended Acorn. OakGate creates a random, single-use
   invitation with a short expiry. The QR carries a protocol version,
   trusted issuer reference and opaque invitation handle. It contains no
   private key, recovery phrase, record protection key, reusable credential,
   user profile, grant or spendable proof.
2. **Request.** The signed-in user scans the QR in Taskwell. Taskwell
   resolves the issuer through configured trust, never by following an
   arbitrary QR URL. Its backend authenticates to the gateway with its own
   registered application credential. It binds a fresh transaction to the
   initiating session, a pairwise account reference and the requested
   resources. The wallet atomically reserves the invitation for one request.
3. **Compare.** Both screens show a short matching code. OakGate displays
   the verified application name, origin, intended account reference,
   chosen wallet, requested record types, operations and expiry. The
   holder checks both screens and explicitly approves or denies the request.
   A scan, a shared login or knowledge of the matching code cannot approve it.
4. **Bind.** On approval OakGate issues a grant bound to the authenticated
   application and account reference. Only that backend can redeem the
   one-time result. Taskwell must recheck the initiating account and session
   before linking. A different account, expired session, cancelled request
   or existing conflicting connection requires a fresh pairing. Never
   silently replace an existing binding.
5. **Reopen.** A later verified sign-in to the same Taskwell account may
   resume an active grant. Recheck its status with OakGate before access.
   A reconnect to the same Acorn and application must find the same
   approved collection even when the grant ID changes.

Expired, denied, cancelled and consumed invitations cannot be reused.
A lost response may be reconciled by the authenticated initiator using
the same transaction ID. A duplicate request must never create a second
grant. Rate-limit initiation, approval attempts and status polling. Keep
invitation values, credentials and record bodies out of logs and URLs.

## Grant and record contract

The gateway must keep an authoritative, revocable grant. An opaque handle
alone is insufficient to exercise it.

| Binding | Required meaning |
| --- | --- |
| Grant | Unique ID, issuing authority, issue time, expiry, status and consent version |
| Target | Stable Acorn identity and application collection, resolved by the gateway |
| Caller | Registered application identity, verified origin and authenticated backend proof |
| Account | Pairwise reference bound to one application user, independent of email and display name |
| Scope | Explicit record types, operations, size limits and quotas |

Keep the Acorn public key inside the gateway when an application-specific
reference suffices. A changed relay, blob host or application URL cannot
transfer authority. Verify the responsible service before accepting a new
route. Replacing the Acorn or expanding scope requires fresh consent.

For every read or write the gateway must verify the caller, account,
active grant, target, operation and limits. Derive the collection from the
grant. Never trust client-supplied paths, raw event kinds, signing requests
or arbitrary relay queries. Apply the same rule to indexes, attachments,
pagination and exports. Reject unknown operations by default.

- **List and read** return only approved records and permitted metadata.
  A guessed ID must not reveal the existence of another user's records.
- **Create** takes an application record ID, schema version, content and
  idempotency key. Repeating the same request returns its original result.
  Reusing the key with different content fails.
- **Update** requires the expected record version. Reject stale writes
  and let the person reconcile conflicting edits. Never silently overwrite
  another device's work.
- **Durability** requires a record ID, version and confirmation under the
  configured storage policy. If confirmation is uncertain, show the save
  as pending and reconcile by request ID before retrying. A storage retry
  must never repeat an inference purchase.

The gateway must not expose general signing, decryption, key export,
wallet balances, proof state, token issuance or spending through this
contract. Record categories must have bounded, validated schemas.
Applications must exclude credentials, bearer tokens and payment journals
from saved content.

## Taskwell reference implementation

Start with a private collection for the connected account. The gateway
maps it to a stable collection under the selected Acorn. The following
names describe logical resources, independent of the eventual event format.

| Record | Initial access | Example |
| --- | --- | --- |
| Preferences | Read, create and update | Language and report format |
| Completed reports | List, read and create | A community event plan with title, creation time and Markdown body |
| Assignments, drafts and revisions | Deferred, separate consent | An unfinished plan and its revision history |
| Other applications, personal records and wallet state | None | Identity documents, Cash and Clear proofs |

A first test should save a report the person selects, sign out, clear
Taskwell's temporary session and retrieve the same version on another
device. Treat retrieved Markdown as untrusted content. Reading a report
must not automatically send it to a model. A request to revise it must
show the selected content, service and cost before sending work.

Taskwell needs a durable, protected mapping from its local account to the
wallet authority, pairwise reference and grant. Keep credentials encrypted
outside browser storage and model context. Redis sessions may disappear
without destroying the connection. The gateway must support listing and
revoking grants even if Taskwell loses its mapping.

Taskwell's transactional payment journal remains authoritative for pending
purchases, retry identifiers, change and settlement. An Acorn report
cannot serve as evidence of payment or authorize replay. A report save
can fail after an answer was paid for. Preserve the answer privately for
retry under a disclosed retention policy. Show **Paid · Save pending**
and retry only storage. The pilot must not expose the local single-user
workspace to hosted users.

## Disconnect, revoke and recover

Signing out ends the application session. The pilot permits no unattended
record access. **Disconnect** requests revocation and stops local use
immediately. If OakGate is unreachable, retain only what is needed to
retry revocation and show it as unconfirmed. The holder can also revoke
directly in OakGate. Expired and revoked grants cannot be reactivated.

OakGate must deny new requests immediately after revocation, recheck
queued work before committing it and reconcile writes already committed.
On loss of access Taskwell clears cached record content and credentials
under its retention policy. Revocation cannot recall exported copies,
prior model disclosures or completed writes. It does not delete Acorn
records, cancel a completed payment or erase recovery obligations.

## Acceptance tests before a pilot

1. Pair two accounts and two Acorns. Swap invitation results, browser
   sessions, record IDs and application credentials. Reject each mismatch.
2. Race two scans, replay an approval, deny a request and expire a code.
   Only one approved transaction can yield a usable grant.
3. Restart the application and discard Redis sessions. Require fresh
   login, then recover the right report without requesting wallet keys.
4. Attempt cross-collection reads, generic signing and payment operations.
   Verify denial and check logs for secrets and record content.
5. Interrupt a write after storage, retry it and race two revisions.
   Verify one record, a visible conflict and no duplicate charge.
6. Revoke while disconnected and during a queued write. Verify immediate
   local blocking, accurate pending status and enforcement on reconnection.
7. Repeat with a second application. Its new grant must not expose
   Taskwell's records. Verify that existing OakGate login, wallet ownership,
   NFC payments and Taskwell payment recovery remain unchanged.
