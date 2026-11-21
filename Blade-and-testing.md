# Blade and testing

Application rules belong to the consuming application. Use context to make an explicit decision and provide a useful fallback when it is unavailable.

## Blade

The discovered facade alias works in Blade when it is not claimed by another package:

```blade
@php($visitor = Cloudflare::visitor())

@if ($visitor->countryCode === 'TH')
    <p>Delivery options for Thailand</p>
@else
    <p>Explore our delivery destinations</p>
@endif

@if ($visitor->region)
    <p>Estimated region: {{ $visitor->region }}</p>
@endif
```

Use Blade's escaped output for free-form values. Do not render a city or region using unescaped output.

Passing a snapshot from a controller avoids reliance on a global alias in the view:

```php
use Moztopia\Cloudflare\Facades\Cloudflare;

return view('delivery', [
    'visitor' => Cloudflare::visitor(),
]);
```

The view can then use the supplied `$visitor` without resolving a facade itself. See [Getting started](Getting-started) for dependency injection.

## Application UI tests

When your controller passes a visitor snapshot to the view, test the view's application decision with a known snapshot:

```php
use Moztopia\Cloudflare\Visitor\Visitor;

$this->view('delivery', [
    'visitor' => new Visitor(countryCode: 'TH', region: 'Bangkok'),
])->assertSee('Delivery options for Thailand');
```

This assumes your application has a `delivery` view that uses the passed `$visitor`, without resolving the facade again inside the view. Use it inside your application's Laravel test lifecycle. A new `Visitor()` represents unknown location for a fallback test.

This verifies application behavior for the supplied snapshot. It does not establish that a header was trustworthy or that parsing was correct.

## Trust and parsing tests

For ingress behavior, make real synthetic requests through the application with an explicit `REMOTE_ADDR`, controlled trusted-proxy configuration and chosen headers. Cover trusted and untrusted peers, missing/invalid fields, IPv4/IPv6, country markers and consecutive requests.

For example, when your application owns a `/delivery` route that reads context:

```php
config(['cloudflare.trusted_proxies' => ['192.0.2.10']]);

$this->withServerVariables(['REMOTE_ADDR' => '192.0.2.10'])
    ->withHeaders(['CF-IPCountry' => 'TH'])
    ->get('/delivery')
    ->assertSee('Delivery options for Thailand');
```

Change `REMOTE_ADDR` to an untrusted documentation address in another test and assert the normal fallback. The documentation address above is a synthetic test fixture, not an ingress address to deploy.

The [package tests](https://github.com/moztopia/moztopia-cloudflare/tree/0.9.0/tests/Cloudflare) show these patterns, including active-container isolation. The [example tests](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/examples/website/tests/Feature/ExampleTest.php) exercise real application routes, private caching, escaping, language support and scenario isolation.

No dedicated `Cloudflare::fake()` or package fixture API is shipped in 0.9.0. Direct Laravel facade mocking with `Cloudflare::shouldReceive()` also fails because the resolved service class is final. Use the snapshot/request paths above; do not assume a mock can replace the typed service. A supported testability contract is planned and tracked in [issue #9](https://github.com/moztopia/moztopia-cloudflare/issues/9). The current example harness is application-owned example code, not a public SDK method.

## Cache and application settings

Test the unknown-value path as carefully as the known-location path. Do not infer the user's desired language or currency from their country. The package leaves application locale and timezone settings unchanged.

If output varies by visitor, review its full-page and CDN caching policy as part of the application feature. Read [Trusted ingress](Trusted-ingress) for the cache boundary.

Maintained by-dolly.
