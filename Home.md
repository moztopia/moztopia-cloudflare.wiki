# Moztopia Cloudflare

Welcome to the moztopia-cloudflare wiki!

`moztopia/cloudflare` gives Laravel applications credential-free access to trusted Cloudflare visitor information and request metadata. Use it from controllers, services and Blade without making network requests.

The wiki is the **source of truth for human-facing project documentation**. The root README is a brief introduction and entry point; detailed installation, configuration, API, application examples, development guidance and planning belong here. Source files, tests, version records and the license remain the implementation and legal evidence linked by this guide.

This guide describes the **0.9.0 — Cirrus runtime contract**. The 0.9.1 documentation and branding update preserves that contract. The [released source](https://github.com/moztopia/moztopia-cloudflare/tree/0.9.0) is the implementation authority. Future work is identified explicitly on the [Roadmap](Roadmap).

## Start here

- [Getting started](Getting-started): requirements, installation and first use.
- [Trusted ingress](Trusted-ingress): configure the actual proxy that connects to Laravel.
- [Visitor and request context](Visitor-and-request-context): the released API and field meanings.
- [Blade and testing](Blade-and-testing): application examples, escaping, fallbacks and tests.
- [Example website](Example-website): run the mobile-first demonstration with Docker.
- [Development and verification](Development-and-verification): contributor setup, package checks and validation limits.
- [Branding](Branding): logo, family references and generation prompt.
- [SDK contract](SDK-contract): current guarantees and the principles governing extensions.
- [Roadmap](Roadmap): the three planned releases toward 1.0.

## What is available now

The package exposes two methods:

```php
use Moztopia\Cloudflare\Facades\Cloudflare;

$visitor = Cloudflare::visitor();
$context = Cloudflare::requestContext();
```

The visitor snapshot includes country, continent, region, region code, city, timezone and Cloudflare's special country markers. Request context includes accepted-ingress status, client IP, Ray ID and visitor scheme. Missing, invalid or untrusted metadata remains unknown.

The package has an auto-discovered service provider, a facade, dependency injection, publishable configuration and immutable snapshots. It resolves the active request on each read, including under long-lived Laravel workers.

## Scope

The core needs no Cloudflare API token, database, scheduler or `cloudflared` process. Installing or reading it does not enable Cloudflare settings, alter Laravel's trusted proxies, select an application locale or create a tunnel.

Image builders, cache-policy helpers, a doctor command, expanded location fields and dedicated test fixtures are future work. The current package does not discover every enabled Cloudflare product or probe `/cdn-cgi/trace`. A future trace client would be a separate diagnostic API: a request sent by Laravel describes the server’s connection, rather than the incoming visitor.

## Project links

- [Repository and README](https://github.com/moztopia/moztopia-cloudflare)
- [0.9.0 Cirrus release](https://github.com/moztopia/moztopia-cloudflare/releases/tag/0.9.0)
- [Project website](http://moztopia.com/packages/cloudflared)
- [Owning GitHub Project](https://github.com/orgs/moztopia/projects/67)
- [Apache-2.0 license](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/LICENSE)

Guide established for source `db0245fa49fb08a2351a453e671f73aeb286c3ab` on 2026-11-21. Maintained by-dolly.
