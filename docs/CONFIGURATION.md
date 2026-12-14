# Configuration

Root key: `nowo_word_to_pdf`.

## Table of contents

- [Profiles (REQ-CFG)](#profiles-req-cfg)
- [Boot check](#boot-check)
- [Flysystem export](#flysystem-export)
- [Deprecated keys](#deprecated-keys)
- [Sample file](#sample-file)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)

## Profiles (REQ-CFG)

```yaml
nowo_word_to_pdf:
    engine: libreoffice
    default_profile: default
    profiles:
        default:
            binary_path: null          # null = auto-detect soffice/libreoffice
            temp_dir: null             # null = sys_get_temp_dir()
            timeout: 180               # seconds (bundle default; prefer %env(int:PROCESS_TIMEOUT)% — shared Nowo default 180)
            max_source_bytes: 52428800 # 50 MiB
            check_on_boot: false
            boot_failure: exception    # exception|warning
            min_version: null          # e.g. "24.2"
            filter: pdf:writer_pdf_Export
            export:
                filename: document.pdf
                flysystem_adapter: null   # service id of a League\Flysystem\FilesystemOperator (see below)
        batch:
            timeout: 300
            export:
                filename: batch.pdf
```

- `default_profile` **must** exist as a key under `profiles`.
- Merge order for `convertWithOptions()`: default profile → named profile → ad-hoc options (deepest wins).
- `convertWithInlineProfile()` uses only the provided array (no YAML merge).
- **`timeout`** (seconds) is applied as Symfony Process **timeout** and **idle timeout**. Bundle default is **180**. Prefer wiring it from the shared env **`PROCESS_TIMEOUT`** (`timeout: '%env(int:PROCESS_TIMEOUT)%'`) so every Nowo bundle that runs external processes uses the same limit — see [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md#shared-process_timeout-all-nowo-process-based-bundles). On expiry the runner force-stops the process and attempts to kill LibreOffice children bound to that conversion’s `UserInstallation` profile (important under **FrankenPHP** so workers do not keep orphaned `soffice` processes). Keep PHP `max_execution_time` and the HTTP server write timeout **above** this value.

## Boot check

When `check_on_boot: true` on the default profile, a kernel request listener asserts LibreOffice is available:

- `boot_failure: exception` — throws `MissingDependencyException`
- `boot_failure: warning` — logs a warning and continues

## Flysystem export

`PdfExporter::toFlysystem()` writes to:

1. the service named by the profile's `export.flysystem_adapter` (every id used in `profiles` is exposed to the exporter through a service locator; a missing service fails at container compile, ids not declared in YAML are never reachable; profiles merge over `default`, so setting it there applies to all), or
2. when the profile sets none, the exporter's `$flysystem` argument:

```yaml
services:
    Nowo\WordToPdfBundle\Export\PdfExporter:
        arguments:
            $flysystem: '@your.filesystem.operator.service.id'
```

`ExportException` is thrown when neither is available or the service is not a `League\Flysystem\FilesystemOperator`.

## Deprecated keys

Deprecated since **1.4** (they never had any effect; setting them now triggers a Symfony deprecation, removal planned for the next major):

| Key | Replacement |
|-----|-------------|
| `export.storage` | Pick the target by calling the exporter: `toStreamResponse()` / `toBinaryResponse()` / `toFile()` / `toFlysystem()`. |
| `export.local_path` | Pass the path to `PdfExporter::toFile()`. |

## Sample file

See `src/Resources/config/nowo_word_to_pdf.yaml`.

## Runtime settings (REQ-RUNTIME-004)

**None DB-capable; every setting is env-only, so the bundle has no settings port, no Instance Settings section and no
`runtime_settings` option.** This is the documentation-only path of REQ-RUNTIME-004 (rule 6).

The bundle hands documents it does not trust to a LibreOffice subprocess. Its limits (`max_batch_size`,
`max_source_bytes`, `timeout`) are the **security controls** that bound that work (DoS guards, fail-closed: a larger
batch or file is refused, a slower conversion is killed); a value from the database could raise them, so they never
come from it. The binary, the temp directory, the filter and the boot check decide which program runs, where it writes
and whether the kernel boots (compile-time wiring and paths on disk). The bundle has no database and must work without
one.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `max_batch_size` | int (≥ 1) | `10` | no | yes | **security control**: most sources accepted by `convertMany()` (DoS guard, fail-closed) |
| `profiles.<name>.max_source_bytes` | int (≥ 1) | `52428800` | no | yes | **security control**: largest source file handed to LibreOffice (fail-closed) |
| `profiles.<name>.timeout` | int (≥ 1, s) | `180` (`PROCESS_TIMEOUT`) | no | yes | **security control**: wall-clock and idle limit of the LibreOffice process (DoS guard) |
| `engine`, `default_profile` | string | `libreoffice` / `default` | no | yes | wiring: the backend and the profile used without a name (validated at build time) |
| `profiles.<name>.binary_path`, `profiles.<name>.temp_dir` | string\|null | `null` (auto-detect / system temp) | no | yes | **security control**: which program is executed and where it writes (paths on disk) |
| `profiles.<name>.filter`, `profiles.<name>.min_version` | string / string\|null | `pdf:writer_pdf_Export` / `null` | no | yes | arguments and version floor of the converter process |
| `profiles.<name>.check_on_boot`, `profiles.<name>.boot_failure` | bool / enum | `false` / `exception` | no | yes | bootstrap: whether the boot listener exists and what it does when the binary is missing (before any database) |
| `profiles.<name>.export.filename`, `profiles.<name>.export.flysystem_adapter` | string / string\|null | `document.pdf` / `null` | no | yes | presentation default of the download name and compile-time wiring of the Flysystem service |
| `profiles.<name>.export.storage`, `profiles.<name>.export.local_path` | — | — | no | yes | deprecated since 1.4, no effect |

The bundle owns no secret, stores nothing and makes no outbound request.
