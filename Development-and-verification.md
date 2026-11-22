# Development and verification

Clone the complete repository to work on the package or run its example. The numeric source version is in `VERSION`; `RELEASE_NAME` stays **Cirrus** through and including 1.0.0. Integration and publication are tracked in the owning [GitHub Project](https://github.com/orgs/moztopia/projects/67).

## Package checks

Use a supported PHP/Composer environment. On this project's development workstation, run PHP and Composer in Docker rather than installing host toolchains.

From the repository root:

```sh
composer install
composer validate --strict
composer test
composer lint
```

Pest runs with Orchestra Testbench and synthetic requests. The tests need no Cloudflare account, live domain or Cloudflare network access; dependency installation may require network access. Pint checks formatting without changing files.

The library does not track its dependencies or `composer.lock`. Resolve and test each supported Laravel/Testbench line deliberately. The runnable example is a consuming application and tracks its own Composer/npm lockfiles. Its local Composer path version follows root `VERSION`; a metadata-only source version update must keep those records aligned without upgrading unrelated dependencies.

## Verification recorded for 0.9.0 Cirrus

Package verification exercised Laravel 12.73.0 / Testbench 10.12.0 and Laravel 13.43.0 / Testbench 11.3.0 on PHP 8.4.27, 8.5.12 and 8.5.13. Each package run passed 39 tests with 89 assertions, including the active-container regression. Composer validation and Pint also passed.

The example passed 29 tests with 634 assertions. Its browser verification covered the three pages in English, Thai and Arabic at phone, tablet and desktop widths, plus mobile controls and themes. These are historical checks of the 0.9.0 implementation, not claims that every later documentation edit reruns the runtime matrix.

These synthetic checks do not establish a working live Cloudflare ingress. Live routing remains unverified. No CI or publication workflow is configured in the current repository. Planned automation and real-ingress validation are listed on the [Roadmap](Roadmap).

An [unreleased CI workflow](Unreleased-core#collected-ci-work) has passed actual GitHub checks and is collected with the coexistence changes in the temporary core WIP branch under issue #23. The statement above describes tagged/integrated source 0.9.1; a work-in-progress branch or local workflow linter does not establish passing GitHub automation.

For application-owned view and request tests, including the current final-service facade-mocking limitation, read [Blade and testing](Blade-and-testing).

## Unreleased core trust and worker checks

Source `13a6099c7352189b24808ab7b78a78c78f212daf` adds [#22](https://github.com/moztopia/moztopia-cloudflare/issues/22) verification in [PR #56](https://github.com/moztopia/moztopia-cloudflare/pull/56). After installing root development dependencies, run the focused checks with:

```sh
vendor/bin/pest tests/Cloudflare/TrustTest.php tests/Cloudflare/IsolationTest.php
```

The standard `composer test` runs them as part of the complete suite without a server or Cloudflare account. Root `require-dev` includes Octane; its actual Worker and native listeners run against Testbench's application while the bootstrap factory and transport client are adapted. There is no skip when Octane is absent: install the declared development dependencies. A consumer receives no Octane runtime requirement, and the example lockfile's metadata refresh installs no Octane package.

All six combinations of PHP 8.4.27/8.5.12/8.5.13 with Laravel 12.73.0/Testbench 10.12.0 or Laravel 13.43.0/Testbench 11.3.0 pass **195 tests / 2,939 assertions**, running in official PHP containers with networking disabled. The resolved Octane version is 2.25.0. Root Pint checks 56 repository PHP files, including 26 example files. The PHP 8.5.13 example separately passes **41 tests / 720 assertions** and Pint for 26 files; strict package/example Composer validation passes. Dependency installation uses network access separately from those tests.

See [Trusted ingress](Trusted-ingress#unreleased-expanded-trust-and-isolation-verification) for the tested behavior and topology/lifecycle limits, and [Unreleased core](Unreleased-core) for actual PR CI evidence. This does not replace the real consumer or live-ingress release gates and is absent from tagged 0.9.1.

## Example and distribution boundary

Follow [Example website](Example-website) for Docker startup, scenarios, live ingress and application checks. Examples are excluded from package source archives through `.gitattributes` and Composer archive configuration; a Git clone retains them. The example's runtime dependencies are separate from the library's autoloading and dependency requirements.

## Documentation changes

Keep the root README brief. Maintain the detailed guide in this wiki and update navigation when adding pages. Folder READMEs should describe their local responsibility and point to the relevant wiki reference. Preserve source version/changelog/license artifacts and agent instructions in the parent repository.

Work on the separate ignored local `wiki/` Git checkout and publish with Git. Validate Markdown, links, images and examples locally without a browser. GitHub wikis have no pull requests; parent source changes continue through the repository's issue-branch and PR workflow.

Maintained by-dolly.
