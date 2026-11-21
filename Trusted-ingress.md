# Trusted ingress

Cloudflare headers are useful only when the application can establish where they came from. A visitor can submit a header named `CF-IPCountry` to an exposed origin; the name alone establishes no trust.

## Current trust contract

The 0.9.0 package compares the connection's `REMOTE_ADDR` against `cloudflare.trusted_proxies`. Each entry must be an IPv4/IPv6 address or CIDR. The default list is empty. Wildcards are unsupported and invalid entries are ignored.

When no configured entry matches, visitor metadata remains null and request context reports `trusted = false`. An accepted immediate peer produces `trusted = true`, even when Cloudflare metadata is absent. This flag describes accepted ingress; it does not authenticate a visitor or establish that every Cloudflare product is available.

## Direct Cloudflare-to-origin connections

For a direct connection, the immediate peer is normally a Cloudflare edge address. Configure the applicable [official Cloudflare ranges](https://www.cloudflare.com/ips/) and apply the appropriate origin restrictions for your deployment.

Public Cloudflare ranges are shared infrastructure; accepting them alone is not proof of your specific zone's identity. Establish the required provenance at ingress and prevent arbitrary direct-origin traffic or untrusted intermediate proxies from supplying accepted headers.

The current package does not automatically download, refresh or activate public IP lists.

## Cloudflare Tunnel and additional proxy hops

With Tunnel, a local `cloudflared` connector or another internal proxy may be the immediate peer reaching Laravel. Public Cloudflare edge ranges do not identify that local connection.

Configure the actual controlled peer and make sure its reachable ingress paths cannot introduce unverified Cloudflare metadata. Do not broadly trust all private networks merely to populate the visitor panel. A peer address identifies a hop; your topology must establish the headers' provenance.

Moztopia Cloudflare consumes requests delivered by an existing Tunnel. It does not need Tunnel account credentials and does not create, run or delete tunnels.

## Keep Laravel proxy configuration separate

The package does not modify Laravel's `TrustProxies` middleware or automatically reuse its trusted-proxy list. Laravel may trust a load balancer for URL generation without that balancer establishing Cloudflare-specific header provenance.

Configure Laravel's forwarded URL/IP handling separately when required. The package's parsed `scheme` property does not itself make Laravel generate HTTPS URLs or change `request()->ip()`.

If a web server rewrites `REMOTE_ADDR` to the visitor's IP, the original peer is no longer available to the current package check. Preserve an independently verifiable ingress peer in your deployment design; do not compensate by trusting visitor addresses or arbitrary request headers.

## Location settings

Cloudflare IP Geolocation supplies `CF-IPCountry`. The Add visitor location headers Managed Transform supplies the additional location headers. Missing data can result from settings, unavailable geolocation or intermediary behavior. The package cannot infer a disabled Cloudflare product from a missing header.

## Personalization and caches

If Laravel renders a country-dependent page, ensure full-page/CDN caches bypass that personalized response or use a deliberately configured cache key that matches the decision. A Blade conditional does not create a separate Cloudflare cache entry.

A response served entirely from the edge does not execute Laravel. The package cannot observe every cached visitor or report the final edge-cache result from an incoming origin request.

References: [package trust implementation](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/src/Cloudflare/Cloudflare.php), [Cloudflare request headers](https://developers.cloudflare.com/fundamentals/reference/http-headers/), [managed location headers](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/#add-visitor-location-headers).

Maintained by-dolly.
