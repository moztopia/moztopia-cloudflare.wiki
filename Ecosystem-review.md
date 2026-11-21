# Ecosystem review and feature decisions

This page preserves the source basis for the [Roadmap](Roadmap). It is a scope and consumer-value review, not a security, maintenance or runtime compatibility certification of other packages. Borrow useful contracts and Laravel integration patterns; do not add endpoint coverage for parity.

## Evidence recovered and rechecked

The recovered 2026-11-21 review contains **75 unique package names**: 74 collected from both live [Packalyst Cloudflare directory](https://www.packalyst.com/index.php/packages/tag/cloudflare) pages plus the owner-supplied GhostCompiler entry. Registry metadata was retrieved for all 75; 71 GitHub READMEs were screened and four entries had registry-only coverage. Forks can share upstream sources; 75 names are not 75 independently audited implementations.

The complete human-readable [Ecosystem inventory](Ecosystem-inventory) retains package/version snapshot, category, coverage and source links. Four registry-only entries are cryental/laravel-stackpath, dmits/laravel-d1, dustiiin/laravel-d1 and xlited/laravel-d1. Do not infer source behavior from their package descriptions alone.

For this planning pass, the five named comparison READMEs were rechecked through GitHub source metadata/content. PixoVoid's repository is still archived. Current official Cloudflare documentation was checked for supplied geography/bot headers, transformations, cache-control semantics, Quick Tunnels, Access JWTs, Analytics, token/rate-limit handling, Turnstile, Images signing, R2, Queues and Workers AI. Those checks support the boundaries below; no third-party package was installed or live-tested.

## Named comparisons

### kaankilic/laravel-cloudflare

[Reviewed README](https://github.com/kaankilic/laravel-cloudflare/blob/b1abcd1e1f765cddad3b63e5e13587ca59d05134/readme.md). Its zone/DNS administration supplies a useful comparison for explicit resource selection and operations. It contributes no reason to turn 1.0 visitor reads into account calls. Carry only a narrow selected DNS/zone candidate into v2 discovery ([#40](https://github.com/moztopia/moztopia-cloudflare/issues/40)); do not clone all management endpoints.

### MonicaHQ Laravel Cloudflare

[Reviewed source](https://github.com/monicahq/laravel-cloudflare/blob/df946c579eead576327a9f0f4c73fa9b463a3485/README.md); the owner originally supplied the [Laravel News package page](https://laravel-news.com/package/monicahq-laravel-cloudflare). Its public IP-range inspection/refresh and proxy-integration concerns motivate optional [#31](https://github.com/moztopia/moztopia-cloudflare/issues/31) and topology/diagnostic guidance. Preserve explicit downloads and activation, last-known-good data and Laravel TrustProxies independence. Ordinary context reads must never acquire a public-data network dependency.

### hampel/cloudflare-api-laravel

[Reviewed README](https://github.com/hampel/cloudflare-api-laravel/blob/c9aee412c0a00e4bceb6614c12966564734ff6cf/README.md); [registry entry](https://packagist.org/packages/hampel/cloudflare-api-laravel). Named credentials and a Laravel HTTP adapter visible to `Http::fake()` motivate the optional transport design ([#38](https://github.com/moztopia/moztopia-cloudflare/issues/38)). Its common Cloudflare alias/publishing surface also motivates compatible coexistence ([#19](https://github.com/moztopia/moztopia-cloudflare/issues/19)). Borrow a deliberate testing seam ([#9](https://github.com/moztopia/moztopia-cloudflare/issues/9)), while recognizing that HTTP faking cannot replace our current final local context service.

### GhostCompiler Laravel Cloudflare

[Reviewed README](https://github.com/ghostcompiler/laravel-cloudflare/blob/v1.0.6/README.md); the owner supplied its [LaravelPackages listing](https://laravelpackages.net/ghostcompiler/laravel-cloudflare). Structured resources/results/errors and explicit retry behavior motivate future remote-operation contracts ([#38](https://github.com/moztopia/moztopia-cloudflare/issues/38)). Its authenticated health check is not a visitor feature detector; local diagnostics ([#20](https://github.com/moztopia/moztopia-cloudflare/issues/20)) must say what was actually observed. Coexistence is part of [#19](https://github.com/moztopia/moztopia-cloudflare/issues/19). No full SDK dependency or endpoint-parity goal follows from the comparison.

### PixoVoid/laravel-cloudflared

[Reviewed README](https://github.com/PixoVoid/laravel-cloudflared/blob/0e4153ab319e5b15980eb4cbdda1f2b9043a6b96/README.md). The archived package manages named tunnels, DNS/Herd integration and a cloudflared process, with login credentials and operating-system prerequisites. Keep it outside the runtime dependency graph. Borrow explicit preflight/topology documentation for [#20](https://github.com/moztopia/moztopia-cloudflare/issues/20) and [#24](https://github.com/moztopia/moztopia-cloudflare/issues/24); consider the separate optional Quick Tunnel recipe ([#36](https://github.com/moztopia/moztopia-cloudflare/issues/36)). Named-tunnel administration remains a low-priority v2 discovery/reuse decision ([#44](https://github.com/moztopia/moztopia-cloudflare/issues/44)). An example recipe is not library process management.

## Why each committed upgrade belongs

- **Coexistence** ([#19](https://github.com/moztopia/moztopia-cloudflare/issues/19)): Hampel/GhostCompiler demonstrate overlapping identifiers; consumers should be able to use context and a management wrapper together without a silent configuration collision.
- **Consumer testing** ([#9](https://github.com/moztopia/moztopia-cloudflare/issues/9)): Hampel demonstrates the value of a Laravel-native test seam. Our actual final-class mocking failure is the direct gap evidence. Preserve owner contract review, immutable snapshots and fixture isolation.
- **Supplied geography** ([#21](https://github.com/moztopia/moztopia-cloudflare/issues/21)): this extends the package's existing region/UI purpose using the [official supplied headers](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/); it does not infer new fields from an external geolocation service.
- **Diagnostics** ([#20](https://github.com/moztopia/moztopia-cloudflare/issues/20)): GhostCompiler/PixoVoid motivate clear operational checks, but our doctor remains local and cannot inspect a browser request from CLI.
- **Trust and worker verification** ([#22](https://github.com/moztopia/moztopia-cloudflare/issues/22)): proxy-oriented packages in the inventory show why ingress provenance and framework proxy configuration need separate contracts. Our active-container guarantee is retained and verified rather than replaced with IP rewriting.
- **CI and live validation** ([#23](https://github.com/moztopia/moztopia-cloudflare/issues/23), [#24](https://github.com/moztopia/moztopia-cloudflare/issues/24)): existing package test workflows and tunnel/proxy deployment differences motivate closing our recorded verification gaps. Synthetic CI and a real approved ingress prove different things.
- **Public image URLs/Blade** ([#25](https://github.com/moztopia/moztopia-cloudflare/issues/25)): [Alex Buckham’s image integration](https://github.com/alexbuckham/CloudflareImagesLaravel/blob/0449e217a5fe287c73d8ce868c75dd05f5679485/README.md) supplies a public-delivery/preset/Blade pattern useful to applications. Borrow that credential-free subset, not uploads or signing.
- **Response-cache policies** ([#26](https://github.com/moztopia/moztopia-cloudflare/issues/26)): [leknoppix](https://github.com/leknoppix/laravel-cloudflare/blob/3ac70a501bacc2e9ebf12e1847458d11e5b7d555/README.md) motivates explicit origin response headers and local cache tags. Keep purging and synchronization separate, and do not claim headers override every zone rule.
- **Example harnesses** ([#27](https://github.com/moztopia/moztopia-cloudflare/issues/27)): demonstrate those application decisions in the existing isolated mobile-first consumer instead of exposing internal SDK implementation choices to end users.
- **Real consumers, stable contract and docs/release gates** ([#28](https://github.com/moztopia/moztopia-cloudflare/issues/28), [#29](https://github.com/moztopia/moztopia-cloudflare/issues/29), [#30](https://github.com/moztopia/moztopia-cloudflare/issues/30)): Laravel integration/testing patterns from the reviewed wrappers support a credible public contract rather than merely a larger feature list.

## Optional and v2 follow-through

Every optional candidate has a source/value assessment in [Optional credential-free additions](Optional-credential-free): Monica for ranges, the dedicated Web Analytics package for the beacon, leknoppix for offline rule previews, Access packages for public-key authentication review, official Managed Transforms for bot signals, PixoVoid/official Quick Tunnels for sharing, and explicit diagnostic semantics for trace.

Every authenticated candidate is evaluated individually in [V2 discovery](V2-discovery), with an issue and a source: Hampel/GhostCompiler for transport, leknoppix for purge/rules, kaankilic for DNS, dedicated Turnstile and Images packages for application security, PixoVoid for tunnels, and focused R2/KV/D1/Queues/Workers AI packages for service integration. Research, reuse and deferral are valid outcomes; creating an issue does not select implementation.

Registrar transactions, mail transports/provisioning, Vectorize and generic AI/data frameworks are not part of the initial v2 recommendation. Origin blocking remains primarily an ingress/infrastructure concern covered by the trust/live gates; no automatic middleware or secret-based origin mode is promised. Preserve application-owned language/currency/delivery choices and do not market a generic enabled-products detector.

## Official prerequisite boundaries

- **Geography:** [Managed Transforms](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/) documents supplied coordinate/metro headers and other optional fields. Postal-code support was removed from initial 1.x scope by owner decision; an available upstream header does not create a package requirement. Enable the applicable settings at a controlled ingress; unknown values remain valid. Bot-protection headers on that same reference currently require Enterprise Bot Management.
- **Public images:** [transformations overview](https://developers.cloudflare.com/images/optimization/transformations/overview/) requires enabling transformations on the selected zone. A generated URL is local intent, not proof of availability, entitlement or quota.
- **Response caching:** [Origin Cache Control](https://developers.cloudflare.com/cache/concepts/cache-control/) distinguishes origin directives and Cloudflare rules that may override them. A Blade condition or arbitrary Vary header does not itself establish geographic edge-cache variation.
- **Public-key identity:** [Access verification](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/) requires signature/key rotation and claim validation. Public keys avoid an API secret, not authentication responsibilities.
- **Optional browser/diagnostic operations:** [Web Analytics setup](https://developers.cloudflare.com/web-analytics/get-started/) uses explicit site/snippet configuration; consent/CSP stay host-owned. [Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) are accountless temporary development routes with runtime limitations, not managed-zone feature provisioning.
- **Remote operations:** [scoped API tokens](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) and [rate-limit handling](https://developers.cloudflare.com/fundamentals/api/reference/limits/) are per-operation design requirements. Do not assume every service uses the same credentials.
- **Secret-backed application features:** [Turnstile verification](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/) requires server-side validation, and [private Images signing](https://developers.cloudflare.com/images/optimization/hosted-images/serve-private-images/) requires a signing secret. Both stay outside required 1.0.
- **Service integrations:** [R2 credentials/endpoints](https://developers.cloudflare.com/r2/api/tokens/), [Queues pull consumers](https://developers.cloudflare.com/queues/configuration/pull-consumers/) and [Workers AI REST](https://developers.cloudflare.com/workers-ai/get-started/rest-api/) have distinct resource/permission/runtime responsibilities. KV/D1 discovery must compare remote HTTP APIs with Workers bindings and Laravel driver expectations rather than promise equivalence.

Entitlements, costs and limits can change. Record current official evidence during each selected feature's contract review; no unverified free tier, universal availability or plan-specific capability is guaranteed by this plan. The issue/Release-gates acceptance requires privacy, deployment prerequisites and unsupported-case documentation before a feature is ready.

## Evidence provenance and limits

The recovered snapshot was collected at `2026-11-21T03:22:27.409480+00:00`. Its HTML report, package metadata, classifications and README coverage were recovered locally, then distilled into this authoritative wiki. The inventory retains links instead of embedding other projects' source code. Source manifests/README declarations are not proof of successful installation on our support matrix.

The old report suggested ordinary facade mocking before the final-class failure was validated. That suggestion is superseded by [Blade and testing](Blade-and-testing) and the owner-reviewed work in [#9](https://github.com/moztopia/moztopia-cloudflare/issues/9). Do not copy that old workaround back into consumer documentation.

The named primary README rechecks and official documentation review were read-only. No source package code, Cloudflare product, live target, credential or release was changed to write this plan. Planning task [#13](https://github.com/moztopia/moztopia-cloudflare/issues/13) records current source/wiki revisions and publication evidence.

Maintained by-dolly.
