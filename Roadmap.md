# Roadmap

The current tagged source is **0.9.1 — Cirrus**, commit `51efce6322f857b02f950036391ce9418df8112a`. It retains the 0.9.0 runtime API; 0.9.1 adds documentation and branding. Nothing planned below is implemented merely because it has an issue or milestone.

**Every capability required for 1.0 remains credential-free. Cirrus stays the release name through and including 1.0.0.** This remains one Laravel package, `moztopia/cloudflare`. Optional authenticated modules are a separate v2.x discovery direction, and must preserve credential-free installation and context reads.

## Three committed release phases

### 0.10.0 Cirrus — strengthen the core

Delivery feature [#14](https://github.com/moztopia/moztopia-cloudflare/issues/14) · [milestone](https://github.com/moztopia/moztopia-cloudflare/milestone/1).

- [#19](https://github.com/moztopia/moztopia-cloudflare/issues/19): compatible alias, configuration, container and publishing coexistence.
- [#9](https://github.com/moztopia/moztopia-cloudflare/issues/9): supported consumer testing and fixtures; existing owner contract-review hold remains.
- [#21](https://github.com/moztopia/moztopia-cloudflare/issues/21): nullable supplied coordinates and metro code.
- [#20](https://github.com/moztopia/moztopia-cloudflare/issues/20): redacted local diagnostics and console configuration checks.
- [#22](https://github.com/moztopia/moztopia-cloudflare/issues/22): trust-boundary and consecutive-request/worker/test isolation.
- [#23](https://github.com/moztopia/moztopia-cloudflare/issues/23): automate supported PHP/Laravel checks and the PHP 8.5.13 example.
- [#24](https://github.com/moztopia/moztopia-cloudflare/issues/24): approved controlled live-ingress validation and redacted evidence.

Start with **[#19](https://github.com/moztopia/moztopia-cloudflare/issues/19)**: package identifiers and configuration precedence affect every later extension. It can begin with a concrete compatibility design without needing secrets or a live hostname. CI work can proceed independently when selected. The testing contract needs the owner's explicit review; do not interpret the planning goal as approval of a particular fake/interface.

The outcome is a consumer that can configure actual ingress, use richer context, test its regional UI and understand missing data. A console doctor cannot observe an active browser request and installs no default public debug route.

### 0.11.0 Cirrus — application helpers

Delivery feature [#15](https://github.com/moztopia/moztopia-cloudflare/issues/15) · [milestone](https://github.com/moztopia/moztopia-cloudflare/milestone/2). Depends on the core phase gate.

- [#25](https://github.com/moztopia/moztopia-cloudflare/issues/25): local public image-transformation URLs, presets, responsive sources and Blade integration.
- [#26](https://github.com/moztopia/moztopia-cloudflare/issues/26): explicit response-cache policies and deliberate browser/edge lifetimes.
- [#27](https://github.com/moztopia/moztopia-cloudflare/issues/27): example harnesses demonstrating success, fallback, invalid input and unsupported configuration.

Image URL construction does not verify a remote product is enabled; the browser performs image requests. Response policies do not override every zone rule or automatically create geographic cache variation. Local reads/builders remain credential-free and network-free.

### 1.0.0 Cirrus — stabilize the contract

Delivery feature [#16](https://github.com/moztopia/moztopia-cloudflare/issues/16) · [milestone](https://github.com/moztopia/moztopia-cloudflare/milestone/3). Depends on the application-helper phase gate.

- [#28](https://github.com/moztopia/moztopia-cloudflare/issues/28): real supported consuming applications, including coexistence and worker behavior.
- [#29](https://github.com/moztopia/moztopia-cloudflare/issues/29): final public SDK/configuration compatibility and deprecation commitment.
- [#30](https://github.com/moztopia/moztopia-cloudflare/issues/30): complete wiki/examples/support matrix and verifiable release-readiness evidence.

The gate is confidence in the SDK developers use. It is not parity with every Cloudflare product. The [Release gates](Release-gates) page defines the evidence required; pre-1.0 status does not justify silent breaks.

Postal codes and postal-code enrichment are excluded from the **initial 1.x requirements** by owner decision. They have no promised release target. A possible optional GeoLookup integration remains an unselected idea and is not a dependency of this roadmap.

## Separate optional and discovery work

- [Optional credential-free additions](Optional-credential-free), parent [#17](https://github.com/moztopia/moztopia-cloudflare/issues/17), use an explicitly unscheduled candidate milestone. All seven are separately prioritized and **none gates 1.0**.
- [V2 discovery](V2-discovery), parent [#18](https://github.com/moztopia/moztopia-cloudflare/issues/18), contains individually evaluated authenticated capabilities and a separate owner selection/policy decision. Its milestone is a research bucket, not a promised 2.0 release.
- [Planning decisions](Planning-decisions) distinguishes settled requirements from unresolved owner decisions.
- [Ecosystem review](Ecosystem-review) records sources and why each proposed capability belongs; the [inventory](Ecosystem-inventory) preserves all 75 screened package names and coverage limits.

## Delivery, estimates and scheduling

The [owning GitHub Project](https://github.com/orgs/moztopia/projects/67) records actual delivery status and native parent/blocking relationships. Issues contain bounded acceptance, priority, size and active human engineering estimates. Milestones express scope, not calendar promises. Future work remains **Backlog / Backlog**, with no selected Planned week or due date; planning completion does not mean feature implementation has started.

The committed phases currently total approximately **140 active human engineering hours**, with a broad planning range of **101–202h**: core 66h, application helpers 40h, stabilization 34h. These totals include 4h of coordination/review per phase plus each child once. They include #9's explicitly recorded 8h re-estimate and preserve its original historical 3h record. They are estimates for an experienced developer, not AI runtime, elapsed delivery time or a release date; review after contract decisions and actual implementation evidence. Optional/discovery estimates are not folded into that total.

Intermediate integration versions follow the existing repository impact/cadence policy. The three named phase targets do not authorize reusing tags, forcing incompatible changes into minor releases or publishing releases during planning.

## Current baseline and boundaries

The shipped package still exposes only visitor and request-context reads. Live-ingress validation and CI remain future work. No API client, image builder, cache helper, fake API or tunnel command is claimed as shipped here. Do not acquire credentials, enable products, provision infrastructure or change application routes to complete this planning goal.

The root README remains a brief entry point; this wiki is the authoritative human-facing guide. Source version, license and implementation/tests remain canonical source artifacts. Follow the [SDK contract](SDK-contract) before implementing each feature.

Maintained by-dolly.
