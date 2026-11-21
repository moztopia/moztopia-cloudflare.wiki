# Optional credential-free additions

These seven candidates belong to [#17](https://github.com/moztopia/moztopia-cloudflare/issues/17) and the [unscheduled optional milestone](https://github.com/moztopia/moztopia-cloudflare/milestone/4). They are not approved implementation, assigned release dates or prerequisites for 1.0. Select and review them individually. Other 1.x versions remain possible without opening credential-backed scope.

## Consider an explicit public IP-range provider with last-known-good retention

[#31](https://github.com/moztopia/moztopia-cloudflare/issues/31) · Priority Medium · M · 10h (8–16h active human effort).

Recommend first among optional additions for direct-to-origin users; Tunnel consumers may not benefit. Borrow Monica’s public-range refresh/inspection pattern, but keep downloads explicit, validated and separate from trust activation. No plan-specific paid API is required for public lists. Deployment still needs verified origin restrictions; range freshness does not authenticate a zone.

Acceptance boundary:

- Select this candidate separately; it is not necessary for Tunnel topologies and cannot gate 1.0.
- Refresh only explicitly from fixed official IPv4/IPv6 sources with bounded timeouts/retries, nonempty CIDR validation and atomic last-known-good retention.
- Expose inspection/freshness/stale/removal policy; activation into trust is explicit and empty-by-default behavior is preserved.
- Test offline/corrupt/partial/stale downloads without network in ordinary reads; do not replace Laravel TrustProxies automatically.

Sources: [monica](https://github.com/monicahq/laravel-cloudflare/blob/df946c579eead576327a9f0f4c73fa9b463a3485/README.md).

## Consider an opt-in Web Analytics Blade include

[#32](https://github.com/moztopia/moztopia-cloudflare/issues/32) · Priority Medium · S · 6h (4–10h active human effort).

Recommend a small opt-in browser helper when there is a consumer need. Borrow the dedicated Analytics package’s inclusion pattern; omit its application/settings persistence requirements. The beacon identifier is public configuration. The host owns consent and CSP policy and must avoid duplicate automatic/manual injection. This does not retrieve reports.

Acceptance boundary:

- Select independently and review a small public-beacon configuration/Blade contract without a settings database or API secret.
- Require explicit host-controlled consent/enablement, CSP nonce support, escaping and duplicate-injection avoidance.
- Document dashboard snippet/zone injection prerequisites and browser I/O/privacy decisions; do not claim authenticated reporting.
- Test disabled/consent-denied/missing configuration paths and preserve normal application behavior.

Sources: [analytics](https://github.com/jeffersongoncalves/laravel-cloudflare-web-analytics/blob/main/README.md).

## Consider offline WAF-expression previews for human review

[#33](https://github.com/moztopia/moztopia-cloudflare/issues/33) · Priority Low · M · 12h (8–20h active human effort).

Recommend later. Borrow local expression generation from leknoppix, rather than authenticated rule synchronization. Offline generation needs no API credential, but the rules a person can deploy depend on their Cloudflare product/plan. Review route/URI encoding, exceptions and limits before promising useful coverage.

Acceptance boundary:

- Approve scope before implementation; generate local expressions for review/manual use only, not enforcement or API synchronization.
- Review route domains, methods, dynamic parameters, assets, health checks, webhooks, URI encoding and size limits.
- Document unsupported constructs and plan-specific rule availability without claiming generated expressions are deployed or comprehensive protection.
- Provide deterministic preview/escaping tests and explicit exclusions; keep remote rules management in v2 discovery.

Sources: [cache](https://github.com/leknoppix/laravel-cloudflare/blob/3ac70a501bacc2e9ebf12e1847458d11e5b7d555/README.md).

## Review credential-free Cloudflare Access verification as a separate authentication scope

[#34](https://github.com/moztopia/moztopia-cloudflare/issues/34) · Priority Low · M · 8h (6–12h active human effort).

Recommend deferring implementation until an explicit authentication-scope decision. Existing Access packages show a separate responsibility from visitor context. Public signing keys do not require an API secret, but trusted signature/issuer/audience/expiry and key rotation/failure policy do. A JWKS refresh can involve network I/O and must not be hidden inside ordinary context reads. The current estimate is discovery only.

Acceptance boundary:

- Owner must explicitly decide whether authentication belongs in this package before any implementation; preserve verified needs-owner-review hold.
- Design signature/algorithm, issuer, audience, expiry and public-key rotation/cache/failure handling against official Access docs.
- Distinguish public JWKS retrieval from network-free context reads; decoded claims/email headers never establish verified identity.
- Document deployment prerequisites, principal isolation/privacy and reject-path tests; recommend reuse of existing Access packages where appropriate. Estimate covers discovery/contract review only; implementation must be estimated after scope approval.

Sources: [access](https://github.com/jimbojsb/laravel-cloudflare-access/blob/b540b54e6fbe3a6e398f38aded826a575b1afc14/README.md), [accessDocs](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/).

## Consider nullable trusted bot signals where the origin receives them

[#35](https://github.com/moztopia/moztopia-cloudflare/issues/35) · Priority Low · M · 8h (6–12h active human effort).

Recommend only where a consumer actually has the upstream product. Cloudflare’s currently documented Add bot protection headers transform requires Enterprise Bot Management. Accept supplied values only after ingress trust, keep absent/invalid values unknown and never turn a score into an automatic authorization decision. No SDK API token is needed to read already supplied headers.

Acceptance boundary:

- Select independently and verify exact Cloudflare product/plan and Managed Transform prerequisites; currently documented bot-protection headers require Enterprise Bot Management.
- Read supported score/verified-bot signals only from accepted ingress, with strict type/range validation and predictable unknown values.
- Do not treat absent signals as disabled protection or make authorization/automatic blocking decisions.
- Document privacy, forged-header limitations and tests for trusted/untrusted/malformed/missing values without product emulation.

Sources: [geo](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/).

## Consider a Docker Quick Tunnel sharing recipe for the example

[#36](https://github.com/moztopia/moztopia-cloudflare/issues/36) · Priority Low · S · 4h (3–6h active human effort).

Recommend a documentation recipe when sharing the example is useful. PixoVoid illustrates tunnel preflight/topology needs but its archived named-tunnel/Herd tool is not our dependency. Official Quick Tunnels need no account/domain, are temporary development services and require cloudflared. They do not guarantee zone-managed location transforms. Keep local Docker startup and published loopback port unchanged.

Acceptance boundary:

- Keep the plain localhost:8080 Docker startup as the default; optional sharing uses official cloudflared without adding a library runtime dependency.
- Document temporary accountless development URLs, ingress/header limitations, exposure and shutdown; do not promise zone-managed location fields.
- Do not provision named tunnels/DNS/Herd or embed credentials; normal example ports remain permitted.
- Verify the recipe only against an owner-approved sharing session and label simulated versus live context correctly.

Sources: [pixo](https://github.com/PixoVoid/laravel-cloudflared/blob/0e4153ab319e5b15980eb4cbdda1f2b9043a6b96/README.md), [quickDocs](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/).

## Consider explicit server-side trace diagnostics

[#37](https://github.com/moztopia/moztopia-cloudflare/issues/37) · Priority Low · S · 6h (4–10h active human effort).

Recommend last unless operational diagnostics justify it. An explicit fetch of /cdn-cgi/trace can describe the server connection; it cannot locate the incoming browser. Define allowed targets, timeouts, partial results and redaction. No account token is inherently needed for public trace, but network activity must be deliberate and separate from context reads.

Acceptance boundary:

- Select separately and define an explicit diagnostic operation; never run during installation, resolution, visitor reads or routine health checks.
- A server-fetched /cdn-cgi/trace describes the server connection, not the incoming visitor's region.
- Use deliberate target restrictions, bounded requests, typed partial/error results and privacy/redaction rules.
- Test parsing/timeouts/invalid targets locally, document limits, and never advertise a generic enabled-products detector.

Sources: [ghost](https://github.com/ghostcompiler/laravel-cloudflare/blob/v1.0.6/README.md).

## Selection and estimates

Access’s estimate covers research/contract review. Other candidate estimates cover a bounded implementation with tests/docs/review if later selected; they remain provisional until design review. Do not total this mixed bucket as a committed delivery budget. All remain unscheduled Backlog. Check current upstream requirements when selecting work; public identifiers/keys are not secrets, but they still carry privacy, topology and availability responsibilities. See [Planning decisions](Planning-decisions) and [SDK contract](SDK-contract).

Maintained by-dolly.
