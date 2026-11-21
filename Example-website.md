# Example website

The example is a self-contained Laravel application inside `examples/website/`. It consumes the actual root package through a Composer path repository and keeps its own dependency lockfiles.

## Run it

Clone the source repository, then run:

```sh
cd examples/website
docker compose up
```

Open **http://localhost:8080**. The default port is bound to loopback. Change the `EXAMPLE_PORT` environment variable if that local port is occupied.

The example pins **PHP 8.5.13**. Its image builds the locked Composer dependencies and browser assets; no host PHP/Node toolchain, external database or Cloudflare API credentials are required.

Examples are excluded from package source archives. Use a Git clone to get the runnable application.

## Pages

- **Visitor context** shows location fields and their unknown states.
- **UI examples** demonstrates regional delivery copy and formatting a fixed event in the supplied timezone.
- **Request inspector** displays selected metadata and ingress trust without dumping unrelated authorization or environment data.

The interface supports mobile layouts, light/dark themes and English, Thai and Arabic, including RTL. Geographic information does not automatically choose the UI language.

## Scenarios

Choose Bangkok, London, Dubai, missing location, Tor, untrusted ingress, malformed headers or a live request. Simulations use synthetic requests and isolated configuration with the real parser. They do not replace the live application's request or trust policy.

The mode badge distinguishes simulation from a live request. A simulated location does not identify the person viewing the example.

Localhost normally has no Cloudflare metadata. Unknown live values are expected until the example receives traffic through a correctly configured controlled ingress.

## Use an existing Cloudflare ingress

Supply the actual immediate ingress addresses with `CLOUDFLARE_TRUSTED_PROXIES` as a comma-separated IP/CIDR list. Enable the applicable Cloudflare location settings. Preserve restricted origin access and use the topology guidance in [Trusted ingress](Trusted-ingress).

The example does not provision tunnels, DNS records or API credentials. Its Compose configuration intentionally remains usable locally without those services.

An optional accountless Quick Tunnel recipe is a future documentation possibility, not a current package command or a guarantee that every managed location header will be present.

## Checks

From `examples/website/`:

```sh
docker compose run --rm website composer test
docker compose run --rm website composer lint
```

The image build also checks TypeScript and compiles assets. Synthetic tests cover application pages and harness behavior. A successful simulated scenario is not proof that a live Cloudflare deployment has been configured.

Source: [example guide](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/examples/website/README.md), [Compose configuration](https://github.com/moztopia/moztopia-cloudflare/blob/0.9.0/examples/website/docker-compose.yaml).

Maintained by-dolly.
