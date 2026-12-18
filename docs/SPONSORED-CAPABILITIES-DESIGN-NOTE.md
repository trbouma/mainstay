# Sponsored Capabilities

**17 December 2026 · Common architecture proposal · First application in Grove**

## Decision under consideration

Allow a service operator to trust a small set of sponsors for a specific
operation. A sponsor can then authorize a particular client key to request
that operation within agreed limits. The receiving service keeps the final
admission decision. A community can add members without distributing its
membership list to every service it uses.

The first use case is
[Grove’s Sponsored Storage and Delegated Upload Authorization](https://github.com/trbouma/grove/blob/main/docs/specs/SPONSORED-STORAGE-AND-DELEGATED-UPLOAD-AUTHORIZATION.md).
No common wire format or runtime dependency is introduced by this note.

## Three decisions, three authorities

| Decision | Who makes it in the storage example? | Evidence |
| --- | --- | --- |
| Who may sponsor uploads here? | The Grove operator | Local policy pinning OakGate’s service key, permitted operations and limits |
| Will this sponsor cover this request? | OakGate | A short-lived grant signed with the OakGate service key after checking the account and allowance |
| Did the uploader authorize the operation? | The Acorn controlling the upload key | A signed Blossom upload authorization for the same digest |

Grove verifies the evidence and applies its own capacity, abuse and
retention rules. The grant and uploader proof must agree. A sponsor
cannot use its grant to impersonate an uploader. A client cannot nominate
a different sponsor or substitute a different object.

The [service identity and operator attestation model](SERVICE-IDENTITY-AND-OPERATOR-ATTESTATION-DESIGN-NOTE.md)
helps identify a service and its operator. Commissioning, a verified
descriptor, shared deployment or a working network route alone confers
no sponsorship authority. Installing two services together must never
silently create trust between them.

## How one upload crosses the ecosystem

1. **OakGate** authenticates the user and checks the current wallet binding
   and eligibility. It remains responsible for account admission and
   preventing abusive accounts from consuming its shared allocation.
2. **Safebox Acorn** prepares the encrypted object and identifies the actual
   upload key. It provides the digest, length, destination and public key
   through a narrow interface. A temporary transfer key may differ from
   the wallet’s main key.
3. **OakGate** derives the grant from that authorized operation. Its
   service key signs the grant. Acorn signs the ordinary upload request.
   Neither component needs the other’s private key for this exchange.
4. **Grove** checks both signatures locally. It verifies the intended
   service, uploader, operation, object, time window and limits before
   admitting the write. It records the owner and sponsor separately.
5. **Mainstay** can help an operator configure trust, rotate keys and
   review aggregate usage. It does not issue a global credential or
   participate in each request. Standalone installations can apply the
   same policy.

The issuer must be available to create a new grant. A receiver can verify
an existing grant without contacting the issuer or querying a public
relay. This reduces dependencies during verification and creates a
bounded delay before an issuer’s change of mind takes effect.

## Shared design rules

- **Narrow scope.** Sign the purpose, version, issuer, subject key,
  audience service, operation, resource, limits, issue time, expiry and
  unique grant ID. Require proof from the subject for the same operation.
  Prohibit onward delegation in the initial profile.
- **Explicit trust.** Resolve the sponsor against local policy for this
  operation. A service key trusted for storage gains no authority over
  relay publication, wallet sign-in, payments or credit issuance.
- **Separate identity from routing.** Use stable service keys for identity.
  Check the destination required by the protocol before sending proofs.
  Do not forward credentials to a newly discovered host or redirect on
  the strength of reachability alone.
- **Bounded accounting.** Apply the stricter of local and signed limits.
  Reserve capacity before work, persist outcomes and make retries safe
  across restarts. Keep sponsor budgets separate from physical utilization.
- **Privacy.** Deliver grants directly. Limit what is retained to the
  evidence needed for ownership, accounting, recovery and abuse review.
  A receiver can associate an upload with a sponsor. Avoid personal
  identifiers and exclude individual associations from public metrics.
- **Shared implementation.** Use Stroma for Nostr event operations. Each
  provider defines the exact meaning of its capability, proof requirements
  and failure responses. Agree on versioned test vectors across producers
  and consumers before reuse.

## Withdrawal, incidents and continuity

| Event | Expected result |
| --- | --- |
| A member leaves | The sponsor stops issuing grants. Already signed grants can remain valid until expiry. |
| A sponsor key is compromised | The provider disables that key, checks pending operations and rejects unused grants. Verify any replacement independently. |
| A sponsor is unreachable | No new grants from that sponsor. Locally verifiable unexpired grants may still be accepted. |
| A service restarts after accepting a request | Recover the recorded outcome. A retry cannot create a second charge. |
| An operator ends a sponsorship agreement | Stop new admissions and apply the previously disclosed retention and export terms to existing data. |

An approved signer can still sponsor harmful material. The provider
needs independent controls for reports, suspension, quarantine and
removal. Losing sponsorship alone must not erase a user’s records or
transfer ownership to the sponsor.

## Development sequence

Use the [Cascade Development Methodology](../website/development-methodology.md)
and [ecosystem responsibility boundaries](ECOSYSTEM-RESPONSIBILITY-BOUNDARIES-AND-ITERATION.md)
to test the proposal.

1. **Possibility.** A new OakGate user stores an attachment without the
   Grove operator registering an individual key.
2. **Feasibility.** Test one Grove, one sponsor and two Acorns. Verify a
   correct upload, a mismatched key, a rejected replay and a suspended
   sponsor. Preserve ordinary signed uploads on independent servers.
3. **Scalability.** Exercise concurrent reservations, exhausted budgets,
   independent sponsors, large batches, restart recovery and key rotation.
4. **Usability.** Check that a user can distinguish an expired grant from
   exhausted storage and that an operator can suspend one sponsor without
   interrupting others.

Only consider another service after establishing its own admission
problem. For example, Spurline could explore sponsorship for a bounded
publication allowance. Grove’s storage grant would never authorize a
relay write. A Clear service-access grant could never authorize minting
or spending credits.
