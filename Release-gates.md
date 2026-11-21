# Release gates

These are future acceptance gates for the [Roadmap](Roadmap), not passing results. Current source is 0.9.1 Cirrus; runtime evidence remains the historical 0.9.0 checks in [Development and verification](Development-and-verification). No CI or controlled live-ingress result is claimed by publishing this plan.

## Gates shared by all three phases

- Installation, discovery, configuration resolution and ordinary visitor/request reads require no API token, service secret, signing secret, database or scheduler.
- Reads are network-free, snapshots remain immutable, unknown values are predictable, and trusted ingress is explicit and empty by default.
- No automatic locale/currency/timezone selection, visitor authentication, broad proxy trust, remote mutation or product provisioning.
- Review intended controller, service, DI/facade, Blade and test usage before accepting public names/results/configuration. Preserve supported old usage or record a compatible deprecation/migration decision.
- Identify the exact Cloudflare product, enabled setting, plan/limit, deployment topology and unsupported cases. Recheck current official sources at implementation; a header's absence or a configured URL does not prove product availability.
- Review privacy, escaping/redaction, response caching and any browser/public-data I/O. Evidence must exclude credentials and unnecessary personal metadata.
- Wiki usage and examples describe actual shipped methods; proposals are clearly marked. Root README stays brief. Record exact source versions, check/run IDs, limitations and unresolved blockers.

## 0.10.0 Cirrus evidence

Accept [#14](https://github.com/moztopia/moztopia-cloudflare/issues/14) only when its seven child outcomes are complete:

1. Coexistence tests pass in both provider orders, discovery modes, publishing and config-cached consumers; legacy configuration continues to work ([#19](https://github.com/moztopia/moztopia-cloudflare/issues/19)).
2. The chosen consumer-testing contract has recorded owner review and executable known/unknown/malformed/untrusted fixtures that reset across tests and requests ([#9](https://github.com/moztopia/moztopia-cloudflare/issues/9)). `shouldReceive()` is not assumed to work with the current final service.
3. Geography parsing validates the planned latitude, longitude and metro code fields, finite coordinate bounds and missing/malformed input; the example shows useful fallbacks ([#21](https://github.com/moztopia/moztopia-cloudflare/issues/21)). Postal codes do not gate initial 1.x.
4. Diagnostics correctly distinguish trust/missing/rejected/parsed states, redact by default, and do not invent live-browser observations in CLI ([#20](https://github.com/moztopia/moztopia-cloudflare/issues/20)).
5. Trust and active-container regressions pass across consecutive requests and supported worker/test scenarios ([#22](https://github.com/moztopia/moztopia-cloudflare/issues/22)).
6. Actual automated runs cover the effective supported PHP/Laravel/Testbench constraints, formatting/Composer checks and example asset/application checks ([#23](https://github.com/moztopia/moztopia-cloudflare/issues/23)). No Cloudflare secrets are needed for ordinary tests.
7. The owner-approved live hostname/topology/settings are recorded, genuine metadata is checked against diagnostics, spoof/bypass behavior is rejected and evidence is redacted ([#24](https://github.com/moztopia/moztopia-cloudflare/issues/24)). A successful simulation cannot substitute for this gate.

The selected live target and allowed external changes are still an owner decision. Until that decision and real execution, the live gate remains open; never invent evidence to close it.

## 0.11.0 Cirrus evidence

Accept [#15](https://github.com/moztopia/moztopia-cloudflare/issues/15) after the core gate and these children:

- Local image/preset/srcset construction and Blade output are deterministic, validated and escaped; no server-side HTTP is issued. Locally disabled/original-image behavior works, and zone enablement/usage limits are explicit ([#25](https://github.com/moztopia/moztopia-cloudflare/issues/25)).
- Response directives preserve restrictive policies, deliberate public/edge lifetimes are tested and personalized content is not shared by default. Zone overrides and geographic cache-key requirements are explained; no authenticated purge is smuggled into a local helper ([#26](https://github.com/moztopia/moztopia-cloudflare/issues/26)).
- The actual package is exercised by isolated success/unknown/invalid/unsupported harnesses; mobile layouts, English/Thai/Arabic/RTL and themes remain usable; `docker compose up` from the example still serves localhost:8080 on PHP 8.5.13 ([#27](https://github.com/moztopia/moztopia-cloudflare/issues/27)).

## 1.0.0 Cirrus evidence

Accept [#16](https://github.com/moztopia/moztopia-cloudflare/issues/16) after the helper gate and these children:

- Clean real Laravel consumers use DI, facade, Blade and the chosen test seam, including another wrapper and claimed long-lived behavior. Distribution/archive boundaries and install instructions work ([#28](https://github.com/moztopia/moztopia-cloudflare/issues/28)).
- The complete public API/configuration, effects, support matrix, compatibility/deprecation policy and explicit unknowns are reviewed against that consumer evidence ([#29](https://github.com/moztopia/moztopia-cloudflare/issues/29)).
- Wiki, example, changelog, version metadata and actual CI/live/consumer evidence agree. Verify release/tag/Packagist behavior and permissions without claiming that a tag proves registry publication. Resolve blockers before an authorized release proposal ([#30](https://github.com/moztopia/moztopia-cloudflare/issues/30)).
- Every required 1.0 capability remains credential-free. The optional candidate milestone and v2 discovery milestone are excluded from this gate. Cirrus remains the name through 1.0.0.

## Release authority and current planning scope

This plan does not merge release PRs, create release tags, publish artifacts, change branch protection, acquire credentials or provision services. Future integration and promotion follow the repository workflow and explicit owner authority. Optional v2 credentials do not imply credential requirements for the core. Outstanding decisions are tracked on [Planning decisions](Planning-decisions).

Maintained by-dolly.
