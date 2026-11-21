# Roadmap

The current release is **0.9.0 — Cirrus**. The owner agreed to three planned releases toward 1.0. This is intended future scope, not a claim that these capabilities are already available or that a release date has been committed.

**Cirrus remains the release name for every release through and including 1.0.0.** Numeric version increments and promotions do not change the name. The planned releases are **0.10.0 — Cirrus**, **0.11.0 — Cirrus** and **1.0.0 — Cirrus**. The source `RELEASE_NAME` already records Cirrus; preserve it throughout this sequence. A later name requires a separate explicit owner decision.

## Phase 1: 0.10.0 — strengthen the core

- Resolve package alias/configuration/publishing coexistence with a deliberate compatibility path.
- Add understandable context diagnostics and configuration checks.
- Provide convenient consumer-testing fixtures and guidance, including a supported approach to the current final-service facade-mocking limitation.
- Add remaining supplied location fields: postal code, approximate coordinates and metro code.
- Validate the example through a controlled live Cloudflare ingress and automate the supported PHP/Laravel checks in CI.

The outcome should be a consuming application that can configure real ingress, use the existing API confidently, test regional/fallback behavior and understand missing metadata.

A future console doctor checks configuration and synthetic samples. It cannot observe the current browser request. Runtime diagnostic output needs its own appropriate host integration; no always-public debug endpoint is implied.

## Phase 2: 0.11.0 — application helpers

- Responsive image URL construction, presets and a Blade component.
- Explicit response-cache policies, with safe private/no-store handling and deliberate browser/edge lifetime configuration.

Image URL generation should be local; the browser performs image requests. Cloudflare transformations must be enabled separately. Cache helpers should express intentions without claiming to override every Cloudflare rule or create a geography-aware cache key automatically.

## Phase 3: 1.0.0 — stabilize the contract

- Test real consuming applications and resolve the resulting defects.
- Finish the installation, topology, API, testing and example guides.
- Verify compatibility and release workflows against the documented support contract.
- Establish a dependable public API and configuration commitment.

The gate is confidence in the SDK people use, not parity with every Cloudflare product. Earlier released guarantees still deserve compatibility assessment; pre-1.0 versioning is not permission to break documented usage silently.

## Optional work that does not delay 1.0

- Explicit public IP-range refresh/inspection, with validation, freshness information and last-known-good retention.
- An opt-in Web Analytics include using a public beacon identifier, with CSP and application-controlled consent handling.
- Offline WAF-expression previews for human review, without API synchronization.
- Public-key Cloudflare Access verification, only after an explicit authentication-scope decision.
- Additional trusted bot signals where the required Cloudflare products/plans provide them.
- An optional example-sharing recipe using official Quick Tunnels.

IP-range automation is not necessary for every Tunnel topology and must not become an implicit network dependency of visitor reads. These optional ideas need their own bounded decisions and acceptance before implementation.

## Not planned for the current credential-free scope

DNS/account/registrar management, authenticated cache purging, remote WAF synchronization, named-tunnel administration, complete Turnstile integrations, private-image signing, mail transports and authenticated R2/D1/KV/queue/AI drivers remain separate concerns.

Trace remains a possible explicit diagnostic tool rather than a foundation for the application API. A trace fetched by Laravel describes the server connection, not the original visitor.

## Contract review precedes each feature

Follow the [SDK contract](SDK-contract). Review intended consumer usage, grouping, naming, results, unknowns, effects, configuration, tests and compatibility before implementation. The exact API spelling of unimplemented features remains to be designed.

Track implementation and release evidence in the [owning GitHub Project](https://github.com/orgs/moztopia/projects/67). This wiki records product direction; it does not replace repository workflow instructions or claim that planned work is complete.

Maintained by-dolly.
