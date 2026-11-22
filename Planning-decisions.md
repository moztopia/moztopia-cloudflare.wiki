# Planning decisions

Planning baseline: 0.9.1 Cirrus at `51efce6322f857b02f950036391ce9418df8112a`, 2026-11-21. The owner approved filling the plan and publishing wiki documentation, not package implementation, release merges or release publication. Planning task: [#13](https://github.com/moztopia/moztopia-cloudflare/issues/13).

## Settled by the owner

- One Laravel package, `moztopia/cloudflare`, owned by Moztopia Cloudflare in Project #67.
- Required 1.0 functionality is credential-free. Visitor/request-context reads stay network-free. V2 may add optional authenticated capability while retaining that core.
- Three committed phase targets: 0.10.0, 0.11.0 and 1.0.0. **Cirrus stays through and including 1.0.0**; no later codename has been chosen.
- The wiki is the human-facing source of truth; root README is a brief introduction. Maintain the wiki in the ignored local Git checkout, never through the website/browser.
- Keep the example self-contained and mobile-first, using PHP 8.5.13 and simple Docker startup on localhost:8080. Runnable examples may publish loopback ports.
- Keep the SDK coherent, typed, structured and usable from DI, facades, Blade and tests. Unknown values and effects must be explicit.
- Owner scope update on 2026-11-21: remove postal codes and postal-code enrichment from initial 1.x requirements, including [#21](https://github.com/moztopia/moztopia-cloudflare/issues/21). Coordinates and metro code remain planned. This supersedes the earlier postal-code requirement; no later release or GeoLookup dependency is selected.

## Implementation decisions approved on 2026-11-22

The owner approved Laravel-native facade mocking plus explicit immutable request fixtures for [#9](https://github.com/moztopia/moztopia-cloudflare/issues/9). Keep `Visitor` and `RequestContext` final/readonly; make only the context service mockable. Fixtures supply headers/server variables/trusted-proxy data without changing live request/configuration. This supersedes the historical contract-review hold. Implementation and executable examples are tracked on issue #9 and [Unreleased core](Unreleased-core); tagged source remains unchanged until the complete core integration.

The owner also approved dependent issue PRs into a temporary WIP branch for each release, followed by one validated `develop` integration per complete release. The core collects in `wip/0/14-core-phase`; the planned versions remain 0.10.0, 0.11.0 and 1.0.0 Cirrus. Child merges do not cut numeric versions/tags. Delete each completed issue branch after verifying its exact tip is preserved; delete the temporary release branch after its own `develop` merge. The owner subsequently instructed us to complete the work and open/merge the PR to `main` after the release checks pass. No live Cloudflare hostname or external configuration change is selected by those approvals.

## Outstanding decisions

### Approved live target and allowed changes — [#24](https://github.com/moztopia/moztopia-cloudflare/issues/24)

The owner must select an appropriate controlled hostname/ingress and confirm which product/configuration changes are authorized before external validation setup. No hostname, zone, credential, plan entitlement or infrastructure permission is invented by this plan. This is a real release gate once implementation is ready, not a reason to provision now.

### Authentication scope for Access — [#34](https://github.com/moztopia/moztopia-cloudflare/issues/34)

Decide whether cryptographic identity verification belongs in this package or should remain in a dedicated integration. Public-key verification needs no API secret, but that alone does not approve authentication responsibilities. This optional decision does not block 1.0.

### Optional v2 scope, maintenance and name — [#38](https://github.com/moztopia/moztopia-cloudflare/issues/38), [#50](https://github.com/moztopia/moztopia-cloudflare/issues/50)

Review the proposed transport and selected modules before implementation. Decide the initial v2 subset, maintenance/security commitments for 1.x alongside 2.x, integration-line/migration policy and any later release name. Foundation, initial purge and DNS discovery feed the selection task. Credentials and Cloudflare account/product setup remain explicit per-module prerequisites, not permission to acquire secrets now.

## Feature-design questions still to resolve in their own issues

Compatible identifiers/precedence belong to [#19](https://github.com/moztopia/moztopia-cloudflare/issues/19); geography numeric/string representation to [#21](https://github.com/moztopia/moztopia-cloudflare/issues/21); image origin/option/preset APIs to [#25](https://github.com/moztopia/moztopia-cloudflare/issues/25); response-policy precedence to [#26](https://github.com/moztopia/moztopia-cloudflare/issues/26). These are design work within those bounded outcomes, not approved API spellings or a new request for blanket owner approval on routine implementation choices. Present concrete consumer usage before finalizing contracts.

## Selection and scheduling

The coexistence work [#19](https://github.com/moztopia/moztopia-cloudflare/issues/19) and supported CI [#23](https://github.com/moztopia/moztopia-cloudflare/issues/23) are accepted into the temporary core WIP branch through PRs #51 and #52. Their merged issue branches are deleted locally and remotely. Continue with the approved testing contract #9 and geography #21, then diagnostics, isolation and controlled live validation. The live-target hold remains in place.

The implementation goal is active in the week of 2026-11-16. Selected core work is tracked in Project #67; unselected delivery/candidate/discovery issues retain their actual Backlog placement without an inferred release date. Milestone names express release scope or candidate buckets; they do not promise calendar dates. Do not mark an issue Ready merely because its title has a version or its priority is High.

## How holds and attribution are represented

The persisted `needs-owner-review` label is a **manual** review hold, with the concrete decision in each issue body. There is no claimed automatic enforcement; a future issue-selection workflow must inspect the body/hold and record the actual approval before Ready or implementation. Backlog alone is not proof of a review hold.

`by-mozrin` is the existing reporter label for work requested by Mozrin; it does not mean Mozrin typed the issue. Dolly created these planning records and signs authored text `by-dolly`. Issue #9 retains its original `by-dolly` reporter attribution because that testability gap was discovered during validation. These meanings follow the current Project convention; no global attribution rule has been changed by this plan.

## Research limitations

The ecosystem screen is not a runtime/security/maintenance certification of other packages. Four inventory entries have registry-only coverage. Missing upstream details remain discovery work, not a claim that a proposed integration is available on every plan. See [Ecosystem review](Ecosystem-review) for evidence and [Release gates](Release-gates) for future verification requirements.

Maintained by-dolly.
