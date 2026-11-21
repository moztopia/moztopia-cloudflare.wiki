# Visitor and request context

The released facade exposes two reads. Both use the active request and return immutable snapshots without making network requests.

```php
use Moztopia\Cloudflare\Facades\Cloudflare;

$visitor = Cloudflare::visitor();
$context = Cloudflare::requestContext();
```

## Visitor properties

All properties below are nullable strings:

- `countryCode`: a country code validated against the Symfony country-code dataset, from `CF-IPCountry`.
- `continentCode`: one of AF, AN, AS, EU, NA, OC or SA from `CF-IPContinent`.
- `region`: estimated region/state name from `CF-Region`.
- `regionCode`: region code from `CF-Region-Code`.
- `city`: estimated city from `CF-IPCity`.
- `timezone`: a validated PHP timezone identifier from `CF-Timezone`.
- `countryMarker`: Cloudflare's `XX` unknown marker or `T1` Tor marker.

When a country marker is present, `countryCode` remains null. A marker is not an ordinary country.

Location describes Cloudflare's estimate for the visitor IP. It is not precise physical location, verified residence, language preference, delivery eligibility or authorization.

Latitude, longitude and metro code are planned additions; they are not properties in 0.9.0. Postal-code support is excluded from the initial 1.x requirements and has no promised release target.

## Request context properties

- `trusted`: a boolean indicating whether the configured immediate peer was accepted; false by default.
- `clientIp`: a nullable valid IPv4/IPv6 string from `CF-Connecting-IP`.
- `rayId`: a nullable Ray identifier from `CF-Ray`: 16–32 hexadecimal characters followed by a hyphen and a three-letter data-centre suffix.
- `scheme`: nullable `http` or `https` from `CF-Visitor` JSON.

The Ray suffix identifies Cloudflare infrastructure involved in the request; it is not the visitor's region. Worker subrequests and Pseudo IPv4 can affect client-IP semantics, so consult Cloudflare's documentation for your deployment.

## Invalid or missing values

Absent, untrusted or malformed values return null. Parsing rejects multiple values where one is expected, invalid UTF-8, control characters and malformed structured fields. Location header values are limited to 256 bytes and must still be escaped when rendered.

An accepted peer may supply only some fields. Always check the particular field needed by the application instead of treating `trusted` as a complete-data flag.

## Snapshots and long-lived workers

The service resolves the current request on every call. A previously returned object remains a snapshot of the request that produced it; it is not updated in place. Resolving the service in a warmed worker does not intentionally retain a previous visitor.

Use the returned snapshot within the current application operation. Do not store a visitor snapshot in a global singleton for reuse across visitors.

## Source definitions

- [Visitor](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/src/Visitor/Visitor.php)
- [RequestContext](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/src/RequestContext/RequestContext.php)
- [Header parsing](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/src/Cloudflare/parts/CloudflareHeaders.php)
- [Cloudflare request headers](https://developers.cloudflare.com/fundamentals/reference/http-headers/)

Maintained by-dolly.
