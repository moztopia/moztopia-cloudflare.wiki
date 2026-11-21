# Unreleased core work

This page describes work in progress for the credential-free core phase. **It is not available in tagged source 0.9.1.** Source branch: [wip/0/19-package-coexistence](https://github.com/moztopia/moztopia-cloudflare/tree/wip/0/19-package-coexistence), tracked by [issue #19](https://github.com/moztopia/moztopia-cloudflare/issues/19). Final integration/version selection is pending; the released references remain valid for 0.9.1.

## Canonical identifiers for coexistence

The proposed canonical configuration file/namespace is `moztopia-cloudflare`, the publishing tag is `moztopia-cloudflare-config`, and the discovered Blade alias is `MoztopiaCloudflare`:

```sh
php artisan vendor:publish --tag=moztopia-cloudflare-config
```

In `config/moztopia-cloudflare.php`, configure the actual controlled ingress addresses:

```php
return [
    'trusted_proxies' => ['192.0.2.10'],
];
```

Replace the documentation address with your verified peer; the [Trusted ingress](Trusted-ingress) provenance rules still apply. This tag publishes only the namespaced file, leaving another package's `config/cloudflare.php` untouched. Do not force-publish common legacy resources in a coinstalled application.

```blade
@php($visitor = MoztopiaCloudflare::visitor())

@if ($visitor->region)
    <p>Estimated region: {{ $visitor->region }}</p>
@endif
```

The existing fully qualified `Moztopia\Cloudflare\Facades\Cloudflare` facade and injectable `Moztopia\Cloudflare\Cloudflare\Cloudflare` service remain unchanged. When discovery is disabled, register the provider and use/import the fully qualified facade or explicitly register the chosen alias.

## Configuration precedence and compatibility

An explicit array in `moztopia-cloudflare.trusted_proxies` takes precedence over the legacy `cloudflare.trusted_proxies` setting. An explicit empty array disables trust even when legacy configuration contains accepted peers. An invalid explicit value fails closed rather than falling back. `null`, or an absent canonical setting, retains the legacy setting; this is the transitional default. With no configured accepted peers, values remain unknown.

Existing standalone consumers can retain `Cloudflare`, `config/cloudflare.php` and the `cloudflare-config` tag. These common names cannot unambiguously identify two packages at once. In coinstalled applications, use the canonical alias/configuration/tag and configure its trust list deliberately; do not assume a shared legacy namespace belongs to this package. A fully qualified facade import resolves class identity but does not resolve configuration-file ownership.

Changing configuration should follow the host's normal cache rebuild procedure. Reads continue to resolve the active request/configuration; existing snapshots remain immutable, and no HTTP request, account credential or proxy mutation is introduced.

## Verification scope

Synthetic package tests cover legacy and canonical usage, explicit empty/invalid precedence, warm-container changes, Blade alias usage, discovery manifests in both package orders, manual provider registration in both provider orders, configuration caching and canonical publishing without overwriting a companion file. The companion providers model overlapping API-wrapper responsibilities; they are not claims of installed Hampel/GhostCompiler compatibility. Real consuming-application verification remains required by the [Release gates](Release-gates).

Maintained by-dolly.
