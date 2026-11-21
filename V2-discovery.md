# V2 discovery

Parent [#18](https://github.com/moztopia/moztopia-cloudflare/issues/18) · [discovery milestone](https://github.com/moztopia/moztopia-cloudflare/milestone/5). This is a research backlog, not approved implementation or a commitment to all Cloudflare products. Keep one Laravel package unless the owner explicitly approves a split. The credential-free core must still install and work without tokens, remote calls or eager authentication.

## Suggested release groupings, subject to selection

1. **Possible 2.0 minimum:** the optional API foundation [#38](https://github.com/moztopia/moztopia-cloudflare/issues/38), selected explicit cache purging [#39](https://github.com/moztopia/moztopia-cloudflare/issues/39) and narrowly selected DNS/zone operations [#40](https://github.com/moztopia/moztopia-cloudflare/issues/40). These are candidates, not a promised bundle.
2. **Later v2.x application/security group:** rules/WAF [#41](https://github.com/moztopia/moztopia-cloudflare/issues/41), complete Turnstile [#42](https://github.com/moztopia/moztopia-cloudflare/issues/42) and private-image signing [#43](https://github.com/moztopia/moztopia-cloudflare/issues/43), selected individually. No specific 2.1 date or scope is assigned.
3. **Deferred infrastructure/services:** tunnels [#44](https://github.com/moztopia/moztopia-cloudflare/issues/44), R2 [#45](https://github.com/moztopia/moztopia-cloudflare/issues/45), KV [#46](https://github.com/moztopia/moztopia-cloudflare/issues/46), D1 [#47](https://github.com/moztopia/moztopia-cloudflare/issues/47), Queues [#48](https://github.com/moztopia/moztopia-cloudflare/issues/48) and Workers AI [#49](https://github.com/moztopia/moztopia-cloudflare/issues/49). Prefer recipes/reuse when they serve the consumer without another driver.

Owner selection and release-line policy are tracked separately in [#50](https://github.com/moztopia/moztopia-cloudflare/issues/50). The post-1.0 name is undecided; do not replace Cirrus automatically.

## Individual candidate assessments

### Discover an optional authenticated Laravel API foundation

[#38](https://github.com/moztopia/moztopia-cloudflare/issues/38) · Priority High within discovery · 6h (4–8h), discovery only.

Recommend the foundation as the first v2 discovery, comparing a thin Laravel HTTP integration with reuse of an existing SDK. Hampel supplies a useful Laravel-native testing pattern; GhostCompiler supplies structured resource/error/retry patterns. A shared transport should not force unrelated service APIs through one authentication scheme. Installation/context reads must never eagerly authenticate.

Required discovery outcome:

- Propose the smallest shared transport/configuration/failure contract using Laravel HTTP and Http::fake; evaluate wrapping an existing SDK rather than duplicating all endpoints.
- Cover least-privilege named credentials, account/zone scoping, redaction, pagination, rate-limit signals, bounded idempotency-aware retries and structured failures.
- Prove the design leaves credential-free installation/context reads operational without tokens or remote calls, including no eager authentication.
- Present a minimal 2.0 recommendation and unresolved module/maintenance decisions for owner approval.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [hampel](https://github.com/hampel/cloudflare-api-laravel/blob/c9aee412c0a00e4bceb6614c12966564734ff6cf/README.md), [ghost](https://github.com/ghostcompiler/laravel-cloudflare/blob/v1.0.6/README.md), [tokenDocs](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/), [limitsDocs](https://developers.cloudflare.com/fundamentals/api/reference/limits/).

### Discover explicit authenticated cache-purge operations

[#39](https://github.com/moztopia/moztopia-cloudflare/issues/39) · Priority High within discovery · 4h (3–5h), discovery only.

Recommend as an initial 2.0 candidate only after owner selection. It addresses explicit application cache invalidation missing from local response policies. Start with selected URL purging and document broader operations, rates and permissions from current docs. API acceptance is not proof that cached content existed or was evicted.

Required discovery outcome:

- Recommend URL-first purge scope and deliberate broad invalidation safeguards; verify current endpoint permissions, plans and rate limits rather than copying historical assumptions.
- Distinguish accepted API requests from proven eviction, define dry-run/preview semantics and per-zone isolation.
- Review batching/retries, application event integration opt-in and failure tests; keep local response policies independently usable.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [cache](https://github.com/leknoppix/laravel-cloudflare/blob/3ac70a501bacc2e9ebf12e1847458d11e5b7d555/README.md), [ghost](https://github.com/ghostcompiler/laravel-cloudflare/blob/v1.0.6/README.md).

### Discover selected DNS and zone operations

[#40](https://github.com/moztopia/moztopia-cloudflare/issues/40) · Priority Medium within discovery · 4h (3–5h), discovery only.

Recommend a small selected DNS/zone surface as a possible initial 2.0 companion. kaankilic/Hampel motivate scoped administration, not a full account SDK. Review read versus mutation permissions, zone selection, previews and idempotency. Registrar transactions and bulk account automation remain excluded.

Required discovery outcome:

- Choose a small useful record/zone read/update scope, explicit zone selection and least-privilege permissions.
- Assess safe update previews, identifier validation, pagination, idempotency and clear mutation boundaries.
- Exclude registrar purchases/transfers, bulk account administration and autonomous DNS reconciliation from the initial proposal.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [kaankilic](https://github.com/kaankilic/laravel-cloudflare/blob/b1abcd1e1f765cddad3b63e5e13587ca59d05134/readme.md), [hampel](https://github.com/hampel/cloudflare-api-laravel/blob/c9aee412c0a00e4bceb6614c12966564734ff6cf/README.md).

### Discover authenticated rules and WAF management

[#41](https://github.com/moztopia/moztopia-cloudflare/issues/41) · Priority Medium within discovery · 5h (4–6h), discovery only.

Recommend later than minimal transport/purge/DNS. leknoppix and GhostCompiler motivate an explicit remote operation distinct from offline preview. Ruleset ordering, plan entitlements, conflicts and rollback make this more than sending an expression string. No automatic synchronization proposal is approved.

Required discovery outcome:

- Select a bounded rule/ruleset use case and document plan permissions, ordering, deployment/rollback and expression validation.
- Separate local preview from remote synchronization; require human review for broad or disruptive changes.
- Define audit/redaction, conflict handling and testable failure behavior without promising full WAF coverage.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [cache](https://github.com/leknoppix/laravel-cloudflare/blob/3ac70a501bacc2e9ebf12e1847458d11e5b7d555/README.md), [ghost](https://github.com/ghostcompiler/laravel-cloudflare/blob/v1.0.6/README.md).

### Discover a complete optional Turnstile integration

[#42](https://github.com/moztopia/moztopia-cloudflare/issues/42) · Priority Medium within discovery · 4h (3–5h), discovery only.

Recommend a later application-security group if consumer demand warrants maintaining another integration. Dedicated Turnstile packages show Laravel validation/Blade usage. Official Siteverify is mandatory and uses a secret; a public site key/widget alone is incomplete. Review reuse before creating a module.

Required discovery outcome:

- Include mandatory server-side Siteverify using a secret, with host/action checks, token expiry/reuse behavior, error handling and Laravel validation/Blade usage.
- Treat a client widget alone as incomplete protection; no token or secret may enter visitor context or client logs.
- Compare focused existing packages and define fakeable tests and outage behavior before deciding to add the module.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [turnstile](https://github.com/coderflexx/laravel-turnstile/blob/main/README.md), [turnstileDocs](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/).

### Discover optional private-image URL signing

[#43](https://github.com/moztopia/moztopia-cloudflare/issues/43) · Priority Medium within discovery · 4h (3–5h), discovery only.

Recommend alongside the later image/security group. Public delivery/transformation URLs remain credential-free; private image signing needs a secret signing key even though signing itself can be local. Define expiry/rotation and restricted targets and keep upload/management outside this bounded candidate.

Required discovery outcome:

- Design local expiring URL signing with configured secret keys, restricted image IDs/origins and explicit expiry/rotation policy.
- Distinguish signing from credential-free public transformations and authenticated image upload/management.
- Verify current Cloudflare signing format/prerequisites and define tamper/expiry tests and key redaction; do not fetch/upload during signing.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [images](https://github.com/alexbuckham/CloudflareImagesLaravel/blob/0449e217a5fe287c73d8ce868c75dd05f5679485/README.md), [privateDocs](https://developers.cloudflare.com/images/optimization/hosted-images/serve-private-images/).

### Discover the boundary for named-tunnel administration

[#44](https://github.com/moztopia/moztopia-cloudflare/issues/44) · Priority Low within discovery · 6h (4–8h), discovery only.

Recommend defer or reuse external tooling. PixoVoid’s named-tunnel/DNS/Herd lifecycle demonstrates OS/process and provisioning responsibilities beyond an application SDK. Research a narrowly justified API operation or recipe before accepting lifecycle ownership. Accountless Quick Tunnel example sharing is a separate credential-free item.

Required discovery outcome:

- Compare optional API administration or operational recipes against keeping lifecycle management outside the application package.
- Account for cloudflared process/OS dependencies, scoped tokens, DNS effects, routing safety and removal/rollback; avoid Herd-specific runtime requirements.
- Recommend defer/reuse by default unless a concrete application use case justifies ownership. Keep accountless example sharing separate.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [pixo](https://github.com/PixoVoid/laravel-cloudflared/blob/0e4153ab319e5b15980eb4cbdda1f2b9043a6b96/README.md), [tokenDocs](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).

### Discover R2 integration using existing Laravel storage support

[#45](https://github.com/moztopia/moztopia-cloudflare/issues/45) · Priority Low within discovery · 4h (3–5h), discovery only.

Recommend a Laravel S3-compatible storage recipe first, not a new driver. The R2-specific credential/endpoint/bucket/jurisdiction configuration is useful, while Laravel already supplies storage abstractions. Any proposed code must demonstrate value beyond existing integrations and account for signing/privacy.

Required discovery outcome:

- Prefer a documented Laravel S3-compatible disk recipe over a new filesystem driver; assess any narrowly missing value.
- Document R2-specific access-key/secret, endpoint/jurisdiction, bucket scoping and signed/public delivery boundaries.
- Review stream/error/test semantics and costs/entitlements without provisioning buckets; recommend reuse unless evidence supports more.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [r2](https://github.com/godscodes/r2-laravel/blob/f6a135f437a107ade44e3d5f950ad7bc0f443170/README.md), [r2Docs](https://developers.cloudflare.com/r2/api/tokens/).

### Discover bounded Workers KV access without overpromising cache semantics

[#46](https://github.com/moztopia/moztopia-cloudflare/issues/46) · Priority Low within discovery · 4h (3–5h), discovery only.

Recommend defer/reuse. A narrow authenticated adapter may be useful to a proven consumer, but remote KV consistency/limits and Laravel cache locks/atomicity must not be conflated. This is not a dependency of visitor context or local response policies.

Required discovery outcome:

- Compare a small authenticated KV API adapter or recipe with existing packages and Laravel cache requirements.
- Document namespace scoping, eventual consistency, TTL/size/limit/error behavior and unsupported atomic/locking guarantees.
- Recommend deferral unless a consumer needs remote KV; normal context and local cache helpers must not depend on it.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [kv](https://github.com/paingsoeko/laravel-cloudflare-kv/blob/58e5fec75d67fc51f7e0e95039a38821f096b6cc/README.md), [services](https://github.com/AdamRollinson/laravel-cloudflare-driver/blob/00e0461b0d4113d8ca5c5eb9a0a7f21c5c81c1e6/README.md).

### Discover D1 access without assuming Laravel database-driver parity

[#47](https://github.com/moztopia/moztopia-cloudflare/issues/47) · Priority Low within discovery · 5h (4–6h), discovery only.

Recommend defer/reuse. Existing D1 integrations show demand, but PHP HTTP query access is distinct from a Workers binding and from a general Laravel database driver. Do not promise Eloquent, transactions or migration parity without evidence.

Required discovery outcome:

- Evaluate bounded authenticated query access versus existing D1 packages; distinguish remote HTTP APIs from Workers bindings.
- Assess prepared inputs, result/error typing, migrations, transactions, query-builder expectations and service limits.
- Recommend deferral/reuse unless a concrete consumer case justifies maintenance; no universal Eloquent compatibility claim.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [d1](https://github.com/erimeilis/laravel-cloudflare-d1/blob/c9dd80ecd0b60b8970c934ba72447010a966c526/README.md), [services](https://github.com/AdamRollinson/laravel-cloudflare-driver/blob/00e0461b0d4113d8ca5c5eb9a0a7f21c5c81c1e6/README.md).

### Discover an optional Cloudflare Queues integration

[#48](https://github.com/moztopia/moztopia-cloudflare/issues/48) · Priority Low within discovery · 5h (4–6h), discovery only.

Recommend defer/reuse until a consumer needs Cloudflare’s HTTP pull/ack model from PHP. Existing queue packages motivate integration research; delivery, visibility, retries, dead letters and worker lifecycle need explicit contracts. The official pull consumer needs scoped read/write permissions to receive and acknowledge.

Required discovery outcome:

- Evaluate PHP HTTP pull/ack/retry/dead-letter behavior versus existing queues packages and Laravel worker contracts.
- Record account/queue token permissions, delivery/visibility/retry semantics, idempotency and operational limits.
- Recommend deferral unless a concrete consumer use case and supported worker model justify a driver; no exactly-once guarantee.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [queues](https://github.com/ossycodes/laravel-cloudflare-queue/blob/14ca36d17d99ad513a4ff7d756dbbaba332404d7/README.md), [queueDocs](https://developers.cloudflare.com/queues/configuration/pull-consumers/).

### Discover a small optional Workers AI integration

[#49](https://github.com/moztopia/moztopia-cloudflare/issues/49) · Priority Low within discovery · 4h (3–5h), discovery only.

Recommend defer/reuse unless a specific application use case needs a narrow Workers AI client. Existing AI/service packages motivate comparison with Laravel AI integrations. API account/token/model, metering, prompt privacy and streaming/error semantics belong in discovery; a generic AI/vector framework does not.

Required discovery outcome:

- Compare a narrow explicit HTTP client with existing Laravel AI integrations; do not build a generic AI framework.
- Document account/token/model requirements, metering/budget controls, timeouts/streaming, prompt/response privacy and fakeable failures.
- Recommend defer/reuse by default; keep Vectorize and broader data/AI frameworks separately excluded pending demand.
- Discovery only: produce a scoped design, consumer examples, entitlement/permission/deployment evidence, failure/test strategy, alternatives and a go/defer/reuse/exclude recommendation. Do not implement or provision anything; re-estimate implementation only after owner selection.

Sources: [ai](https://github.com/meirdick/laravel-cf-workersai/blob/6bb696e44cac618122401e6ace5dc9dc6d9431df/README.md), [aiDocs](https://developers.cloudflare.com/workers-ai/get-started/rest-api/).

## Cross-module prerequisites and exclusions

Every selected remote module must document current product entitlement/usage limits, endpoint permissions, secret versus public identifiers, account/zone/resource isolation, privacy, failure/retry/idempotency policy and deployment prerequisites. Token creation and rate-limit guidance: [tokenDocs](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/), [limitsDocs](https://developers.cloudflare.com/fundamentals/api/reference/limits/). An API token is not interchangeable with R2 S3 credentials, a Turnstile secret or an Images signing key.

No credentials will be acquired or services provisioned during planning/discovery. Product availability and billing are not inferred from installing this SDK. Recheck entitlement and pricing evidence when selecting each module; the plan does not promise any unverified free tier or quota.

Registrar transactions, broad account administration, mail transports/provisioning, Vectorize and generic AI/data frameworks remain outside the initial proposal. Do not add issues promising every endpoint for parity. They need a separate demonstrated consumer need and owner scope decision.

## Estimates and readiness

All estimates on this page cover bounded research/design/comparison, consumer examples, testing strategy and a documented recommendation. They are not implementation estimates or delivery dates. Re-estimate selected modules before implementation. All remain unscheduled Backlog; the manual owner-review holds on the parent/foundation/selection task must not be mistaken for an automated access control. See [Planning decisions](Planning-decisions).

Maintained by-dolly.
