# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.7.2] - 2026-12-13](#172---2026-12-13)
- [[1.7.1] - 2026-11-12](#171---2026-11-12)
- [[1.7.0] - 2026-11-12](#170---2026-11-12)
- [[1.6.0] - 2026-10-30](#160---2026-10-30)
- [[1.5.1] - 2026-10-28](#151---2026-10-28)
- [[1.5.0] - 2026-10-13](#150---2026-10-13)
- [[1.4.0] - 2026-10-13](#140---2026-10-13)
- [[1.3.4] - 2026-10-13](#134---2026-10-13)
- [[1.3.3] - 2026-10-09](#133---2026-10-09)
- [[1.3.2] - 2026-10-01](#132---2026-10-01)
- [[1.3.1] - 2026-09-28](#131---2026-09-28)
- [[1.3.0] - 2026-09-28](#130---2026-09-28)
- [[1.2.10] - 2026-09-27](#1210---2026-09-27)
- [[1.2.9] - 2026-09-25](#129---2026-09-25)
- [[1.2.8] - 2026-08-24](#128---2026-08-24)
- [[1.2.7] - 2026-08-20](#127---2026-08-20)
- [[1.2.6] - 2026-08-19](#126---2026-08-19)
- [[1.2.5] - 2026-08-18](#125---2026-08-18)
- [[1.2.4] - 2026-08-07](#124---2026-08-07)
- [[1.2.3] - 2026-08-04](#123---2026-08-04)
- [[1.2.2] - 2026-07-29](#122---2026-07-29)
- [[1.2.1] - 2026-07-22](#121---2026-07-22)
- [[1.2.0] - 2026-07-22](#120---2026-07-22)
- [[1.1.1] - 2026-07-22](#111---2026-07-22)
- [[1.1.0] - 2026-07-22](#110---2026-07-22)
- [[1.0.0] - 2026-07-22](#100---2026-07-22)

## [Unreleased]

### Documentation

- REQ-RUNTIME-004: new "Runtime settings" section in docs/CONFIGURATION.md. None of the settings is DB-capable: the
  limits `max_batch_size`, `max_source_bytes` and `timeout` bound the LibreOffice subprocess that converts untrusted
  documents (security controls), and the rest is binary, path, filter and boot wiring, so the bundle has no settings
  port and no `runtime_settings` option. No code change.

## [1.7.2] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and `.github/workflows/forward-compat.yml` runs PHP 8.6 / Symfony 8.1 and PHP 8.5 / Symfony 8.2 cells.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone, the page uses the shell page header and section cards, and conversion errors are shell flashes. The demo gains a minimal Playwright e2e (`make test-e2e`). Demo only, no bundle change.
- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015).

### Documentation

- REQ compliance sweep 2026-11-16: Spec Kit baseline maps the 1.7.0 output port and HTTP edge (`PdfWriterInterface`, `PdfResponseFactory`, `PdfDownloadHeaders`; FR-EXPORT-002/003), inventory 27/27 (REQ-SPECKIT-001/003); USAGE table of contents lists "Known limitations" (REQ-DOCS-005); Dependabot tracks the `tests_python` pip requirements (REQ-GH-002).
- Demo: Symfony 8.2.

## [1.7.1] - 2026-11-12

Target: **1.7.1** (patch). REQ-RUNTIME-002: worker test with kernel reset false; no behaviour change. See
[UPGRADING](UPGRADING.md#to-171).

### Tests

- `WorkerKeptAliveKernelTest`: one kernel, the services resetter never runs, 300 conversions through the fake `soffice`
  as two tenant profiles in alternation. Each conversion gets its own tenant's download name and temp dir, no result
  PDF, conversion workspace or version-probe profile is left behind, memory grows less than 2 MiB after a 30-conversion
  warm-up, and the binary-version memo holds one entry per binary path.

### Changed

- Docs: `docs/FRANKENPHP-WORKER-AUDIT.md` re-audited for 1.7.1: the `RuntimeRequirementsChecker` row documents the
  per-process binary-version memo (cleared only by `kernel.reset`, accepted: not request data), the new worker test is
  named and kernel reset false is stated as supported. The `RuntimeRequirementsChecker` docblock no longer says the memo
  lives "once per request" in worker mode.

## [1.7.0] - 2026-11-12

Target: **1.7.0** (minor). REQ-ARCH-001 rule 3: HTTP split out of the export port. See [UPGRADING](UPGRADING.md#to-170).

### Added

- `Export\PdfWriterInterface`: framework-free output port with `toBytes()`, `toStream($stream)`, `toFile()` and
  `toFlysystem()` (no Symfony or HTTP type in its signatures; each call disposes the converted PDF). `PdfExporter`
  implements it; public alias.
- `Http\PdfResponseFactory` (HTTP edge, public service): `streamed()` and `binaryFile()` build the download
  responses through `PdfWriterInterface`, with the same `Content-Type` and RFC 6266 `Content-Disposition` headers as
  before. When the host aliases or decorates `PdfWriterInterface`, the factory uses the host service.

### Deprecated

- `Export\ExporterInterface` (and its public service alias) and `PdfExporter::toStreamResponse()` /
  `PdfExporter::toBinaryResponse()`: use `PdfWriterInterface` and `PdfResponseFactory`. Removed in 2.0. The
  deprecated methods behave as before and now trigger a deprecation.

### Documentation

- USAGE: "Standard Symfony host" and "DDD / hexagonal host" sections (own port on `WordToPdfConverterInterface` +
  `PdfWriterInterface`, `PdfResponseFactory` only in controllers, replace/decorate through the aliases), linked from
  the README.

### Tests

- `PdfWriterEquivalenceTest`: old vs new: same bytes, status and headers (6 filename cases incl. header injection
  and UTF-8), same disposal of temporary and kept PDFs; error paths (non-stream, read-only stream, missing PDF).
- `Kernel\PortAliasValidityKernelTest`: `lint:container` passes for a host on the new port only, the deprecated port
  only, both, and a decorator of the new port; `PdfResponseFactory` gets the host service of the new port.
- `Kernel\DddHostKernelTest`: a DDD host adapter converts (fake `soffice`) and returns PDF bytes through the
  framework-free ports.

### Changed

- `toFlysystem()` now disposes a temporary PDF also when the Flysystem adapter is missing, unknown or of the wrong
  type (audit MW-W-L1). Before, the adapter was resolved before the `try`/`finally`, so the temporary PDF stayed on
  disk after the `ExportException`. Same rule as every other export method.
- Demo controller uses `PdfResponseFactory`. `symfony/deprecation-contracts` is now a direct requirement (it was
  already installed through `symfony/dependency-injection`).

## [1.6.0] - 2026-10-30

WordToPdf: PSR-3 conversion logging (no paths or contents), coverage report volume, Python fixture tests See [UPGRADING](UPGRADING.md#to-160).

### Added

- **PSR-3 logging in `LibreOfficeProcessRunner`** (REQ-OBS-001): conversion start/success (`info`), timeout (`warning`),
  LibreOffice failure / missing PDF / workspace errors (`error`, with exit code and a `reason`), and orphan `soffice`
  reaping (`info`). The context holds only sizes, durations, exit codes, the filter and the timeout — never document
  contents, file names, paths or LibreOffice output. The runner takes an optional `?LoggerInterface $logger`
  (wired to `@?logger`). See [SECURITY.md](SECURITY.md#logging-and-secrets).
- `psr/log` is now an explicit requirement (it was already installed through `symfony/http-kernel`).
- Python tests for the demo fixture generator `demo/symfony8/bin/generate-stress-docx.py` (`tests_python/`, pytest +
  pytest-cov, gate 90% lines): `make test-python`, CI job `python-tests`, part of `make release-check` (REQ-TEST-004).
- [docs/COVERAGE.md](COVERAGE.md) lists every remaining `@codeCoverageIgnore` branch with its reason (REQ-TEST-003).

### Changed

- `RuntimeBootCheckListener` (`check_on_boot` + `boot_failure: warning`) logs a fixed message with structured context
  instead of the exception message, which could echo the configured binary path (REQ-OBS-001).
- Coverage: five `@codeCoverageIgnore` blocks replaced by tests (`safeBasename()` fallback, `cleanupDir()` file branch,
  unsafe-path skip of the orphan reaper, both `null` returns of the LibreOffice version probe); 15 justified blocks
  remain, documented in COVERAGE.md. PHP line coverage stays 100%.
- Root `docker-compose.yml` mounts the `coverage-data` volume at `/app/coverage`, where `composer test-coverage` /
  `coverage-check` now write the HTML report (`--coverage-html=coverage`); it was mounted at an unused
  `/app/var/coverage` (REQ-DOC-001).
- Class-level PHPDoc on `CheckRuntimeCommand` and every exception type (REQ-CS-001).

## [1.5.1] - 2026-10-28

WordToPdf: the converted PDF gets a random name and mode 0600 in the shared temp dir. See [UPGRADING](UPGRADING.md#to-151).

### Security

- **Converted PDF is owner-only.** The result PDF was moved to the shared temp dir under a time-based name with
  LibreOffice's default permissions (usually world-readable): other local users could read converted documents until
  `dispose()`. It gets a random name and mode `0600` now.

### Changed

- Docs: USAGE states that host and demo forms are Symfony Form Types rendered with `form_start` / the `not child.rendered` child loop / `form_end`, and that raw `<form>` / `<input>` must not be reintroduced; `check-no-raw-html-form` enforces it in `release-check` (REQ-TWIG-005 rule 9).
- Developer tooling: `make release-check` runs the full REQ-MAKE-002 chain in order (`ensure-up` first, then `check-no-cursor-coauthor`, `check-open-prs`, new `check-no-raw-html-form` (REQ-TWIG-005), `composer-sync`, `cs-fix`, `cs-check`, `rector-dry`, `phpstan`, `igor` (now part of the chain), `test-coverage`, demo release-check).
- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Demo: `demo/index.html.twig` renders the upload form through the child loop (`{% for child in form %}` +
  `not child.rendered` + `form_row(child)`) instead of `form_row(form.documents)` / `form_row(form.convert)`, per
  REQ-TWIG-003.
- Documentation: wave-1 REQ compliance — README preamble order and documentation list order, CONTRIBUTING Cursor Agent settings and post-release-commit trailer check, canonical issue templates, demo `.env.example` comments, SPEC-DRIVEN-DEVELOPMENT contributor workflow and relationship to Engram, doc TOCs.
- Internal: applied the pending Rector suggestions (private static helper in `PdfExporter` made non-static, redundant `@return` docblock dropped in `ConvertedPdf`); no behaviour change. `make rector-dry` is clean again.

## [1.5.0] - 2026-10-13

### Changed

- `league/flysystem` moved from `require` to `suggest` (+ `require-dev`): it is only used by `PdfExporter::toFlysystem()`, which already guards every Flysystem type; without it, `toFlysystem()` throws an `ExportException` asking to install it. A subprocess test loads the bundle and exports with Flysystem made unloadable.

## [1.4.0] - 2026-10-13

### Fixed

- `export.flysystem_adapter` is now wired: every service id set in `profiles` is exposed to `PdfExporter` through a service locator and `toFlysystem()` uses the converting profile's adapter (`ConvertedPdf::flysystemAdapter()`); the injected `$flysystem` stays the fallback.
- `Content-Disposition` of `toStreamResponse()` / `toBinaryResponse()` is built with `HeaderUtils::makeDisposition()` (ASCII fallback + `filename*`); quotes, CR/LF, path separators or non-ASCII characters in `export.filename` can no longer break or inject headers.
- `min_version` check: `soffice --version` now runs with an isolated throw-away `-env:UserInstallation` profile, a version timeout is reported as an unreadable version (`MissingDependencyException`) instead of leaking `ProcessTimedOutException`, and the version is memoized per binary (cleared on `kernel.reset`; `RuntimeRequirementsChecker` now implements `ResetInterface`) instead of being spawned for every conversion of a batch/request.

### Changed

- Minimum Symfony version raised from 7.0 to **7.4** (the lowest version tested in CI).
- `symfony/yaml` moved from `require-dev` to `require` (the extension loads `services.yaml` with `YamlFileLoader`).

### Deprecated

- `export.storage` and `export.local_path`: they never had any effect; setting them now triggers a deprecation (see docs/CONFIGURATION.md#deprecated-keys).

## [1.3.4] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.

## [1.3.3] - 2026-10-09

### Dependencies

- Dev: `igor-php/igor-php` `^0.10.1`.
- Demo (`demo/symfony8`): Symfony 8.1.8, `twig/twig` 3.30.0, `twig/extra-bundle` 3.29.0; regenerated `config/reference.php`.

## [1.3.2] - 2026-10-01

### Fixed

- **Igor IncompleteReset:** `RuntimeBootCheckListener::$checked` is marked `#[WorkerSafe]` (once-per-worker LibreOffice probe, **REQ-RUNTIME-002**) so `make igor` reports 0 WARN without changing the intentional no-op `reset()`.

[1.7.2]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.7.2
[1.7.1]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.7.1
[1.7.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.7.0
[1.6.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.6.0
[1.5.1]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.5.1
[1.5.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.5.0
[1.4.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.4.0
[1.3.4]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.3.4
[1.3.3]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.3.3
[1.3.2]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.3.2
[1.3.1]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.3.1

## [1.3.1] - 2026-09-28

### Fixed

- Style: PHP CS Fixer for `max_batch_size` validation message formatting (CI code style).

## [1.3.0] - 2026-09-28

### Security

- `convertMany` respects `max_batch_size` (default **10**).

## [1.2.10] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

[1.3.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.3.0
[1.2.10]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.10

## [1.2.9] - 2026-09-25

### Fixed

- **FrankenPHP worker / `FRANKENPHP_RESET_KERNEL` unset/false:** `WordToPdfBundle::getContainerExtension()` is stateless; `RuntimeBootCheckListener` implements `ResetInterface` with a no-op `reset()` so the LibreOffice boot probe stays once-per-worker when `services_resetter` runs (**REQ-RUNTIME-002**).

### Changed

- PHPStan includes `ruleset-worker-no-kernel-reset.neon` (replacing plain `ruleset-worker.neon`).
- Docs: [`FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md), worker-without-kernel-reset section in `DEMO-FRANKENPHP.md`, INSTALLATION / SECURITY notes; specs US-05 / FR-RUNTIME-003 / SC-04.

### Compatibility

- Unchanged from 1.2.8. Safe drop-in for PHP-FPM and FrankenPHP worker.

[1.2.9]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.9

## [1.2.8] - 2026-08-24

### Changed

- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.2.8]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.8

## [1.2.7] - 2026-08-20

### Security

- **Flex recipe `when@prod`:** default profile `timeout: 120`, `max_source_bytes: 20MiB`, `check_on_boot: true` / `boot_failure: exception`. Prefer **`^1.2.7`**.

[1.2.7]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.7

## [1.2.6] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [1.2.5] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

[1.2.5]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.5

## [1.2.4] - 2026-08-07

### Fixed
- **CI:** restore **100%** line coverage for `LibreOfficeBinaryLocator` (empty candidate skip + empty-path guard).

[1.2.4]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.4

## [1.2.3] - 2026-08-04

### Fixed
- **CI:** php-cs-fixer alignment in `LibreOfficeBinaryLocator::findOnPath`.

[1.2.3]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.3

## [1.2.2] - 2026-07-29

### Added

- FrankenPHP Friendly Worker Mode banner (REQ-DOCS-017); `make check-open-prs` / `demo-smoke`.
- `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` in PHPUnit and CI (REQ-SF-005).
- Packagist keywords `php` / `frankenphp` and `support` links (REQ-PKG-004).

### Changed

- PHPStan: empty `ignoreErrors` + frankenphp rulesets (REQ-CS-005/006); LibreOffice locator hardened for `non-empty-string` returns.
- Issue templates reference `word-to-pdf-bundle` (REQ-DOCS-014).

## [1.2.1] - 2026-07-22

### Fixed

- Avoid PHP 8.5 deprecation on `finfo_close()` by using the object-oriented `\finfo` API in source mime checks (`WordToPdfConverter`).

### Changed

- PHP-CS-Fixer `fully_qualified_strict_types.import_symbols` enabled (import FQCN in `use` statements).

### Compatibility

- Unchanged from 1.2.0.

## [1.2.0] - 2026-07-22

### Added

- **`convertMany()`** on `WordToPdfConverterInterface` for batch Word → PDF conversion (fail-fast; disposes prior PDFs on error).
- **`PdfNaming`** strategies: `keep()`, `prefix()`, `suffix()`, `surround()`, `fixed()`, `callback()`, plus path ⇒ filename maps that override naming.
- Demo: multipart multi-upload (max 10), flash on invalid extension, download names `{word} [converted].pdf`, ZIP when N&gt;1; uses `convertMany` + `PdfNaming::suffix(' [converted]')`.
- Demo requires `symfony/mime`; form CSRF uses classic session tokens (no Stimulus cookie CSRF).
- Shared env **`PROCESS_TIMEOUT=180`** documented for Nowo process-based bundles (`DEMO-FRANKENPHP.md`).

### Changed

- Profile **`timeout`** default raised from **120** to **180** seconds (**REQ-RUNTIME-001**). Demo wires `timeout: '%env(int:PROCESS_TIMEOUT)%'`.

### Compatibility

- Unchanged: PHP `>= 8.2`, `< 8.6`; Symfony `^7.0 || ^8.0`. Additive API only (no BC break).

## [1.1.1] - 2026-07-22

### Fixed

- Demo `composer.lock` / `composer.json` synced for FrankenPHP **PHP 8.5** (`platform` `>=8.5`, path package ref, `symfony/mime`). Rebuild the demo image if a local container still reports PHP 8.4.
- Rector skip for `RemoveUselessReturnTagRector` / `RemoveDuplicatedReturnSelfDocblockRector` so **REQ-CS-001** `@return` PHPDoc is preserved and `make release-check` stays green.

### Compatibility

- Unchanged from 1.1.0.

## [1.1.0] - 2026-07-22

### Added

- **REQ-RUNTIME-001** — LibreOffice Process **idle timeout**, `stop(0)` on failure/timeout, and orphan `pkill` by `UserInstallation` profile (FrankenPHP-safe).
- Demo stress sample (`public/demo/stress-styles.docx` + generator) and UI inventory of conversion stress features.
- Demo font packages (DejaVu, Liberation, Noto) to avoid tofu boxes (□□□) in PDFs.
- **REQ-DEMO-010** — `FRANKENPHP_MODE` default **`worker`**, `docker/entrypoint.sh`, FrankenPHP **PHP 8.5** (mode only via `.env` / Compose, not Dockerfile `ENV`).
- **REQ-SPECKIT** — Cursor Spec Kit skills, `.specify/` init artifacts, constitution, deep baseline `specs/001-baseline/` (23/23 inventory).
- **REQ-GH** — `copilot-instructions.md`, `pr-lint.yml`, `stale.yml`, weekly CI cron, Codecov upload (skips Dependabot).
- Unit test covering the Process timeout path (`tests/Fixtures/slow-soffice.sh`).

### Changed

- Demo timeout hierarchy documented and wired: Process **180s** &lt; PHP **240s** &lt; Caddy write **250s** (`max_wait_time` **30s**).
- **REQ-DEMO-009** — Packagist DNS comment above `dns:` in demo compose.
- **REQ-DOCS-005 / 012** — TOC on `DEMO-FRANKENPHP.md`; fuller PR template.
- **REQ-CS-001** — English PHPDoc on public APIs (`@param` / `@return`); `no_superfluous_phpdoc_tags` disabled so tags are kept.
- Docs: `CONFIGURATION.md`, `SECURITY.md`, `DEMO-FRANKENPHP.md`, `SPEC-KIT.md`, `SPEC-DRIVEN-DEVELOPMENT.md`, `GITHUB_CI.md`.

### Compatibility

- Unchanged: PHP `>= 8.2`, `< 8.6`; Symfony `^7.0 || ^8.0` (CI: 7.4, 8.0, 8.1).
- Demo image: FrankenPHP **PHP 8.5** Alpine + LibreOffice + fonts + `procps`.

## [1.0.0] - 2026-07-22

First stable release.

### Added

- Symfony bundle for **Microsoft Word (`.docx` / `.doc`) → PDF** conversion via **LibreOffice Writer** (`soffice` headless).
- Named YAML profiles (`default_profile` + `profiles`) with deep merge for `convertWithOptions()`, plus `convertWithInlineProfile()` (no YAML merge).
- Runtime dependency checks: `WordToPdfConverterInterface::assertRuntimeReady()` and CLI `nowo:word-to-pdf:check` (install hints when Writer is missing).
- Optional boot-time check (`check_on_boot` / `boot_failure`) via kernel request listener.
- `PdfExporter` / `ExporterInterface`: stream response, binary response, local file, optional Flysystem.
- Symfony Flex recipe (`nowo_word_to_pdf` under `.symfony/recipe`).
- FrankenPHP demo with LibreOffice (`demo/symfony8`, port 8022) and Twig Inspector.
- Unit and integration tests with **100%** line coverage gate; QA toolchain (CS Fixer, PHPStan, Rector); Scrutinizer + GitHub Actions (PHP 8.2–8.5 × Symfony 7.4 / 8.0 / 8.1).
- REQ-GIT-001 hygiene: commit-msg hook and `check-no-cursor-coauthor` / strip scripts.

### Compatibility

- PHP `>= 8.2`, `< 8.6`
- Symfony `^7.0 || ^8.0` (CI matrix: 7.4, 8.0, 8.1)
- System: **LibreOffice Writer** (`libreoffice-writer` / `soffice`) on the host or container
- Demo image: FrankenPHP **PHP 8.4** (Symfony 8.1)

[Unreleased]: https://github.com/nowo-tech/WordToPdfBundle/compare/v1.7.2...HEAD
[1.2.4]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.4
[1.2.3]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.3
[1.2.2]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.2
[1.2.1]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.1
[1.2.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.2.0
[1.1.1]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.1.1
[1.1.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.1.0
[1.0.0]: https://github.com/nowo-tech/WordToPdfBundle/releases/tag/v1.0.0
