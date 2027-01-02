# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Keep the `duckdb` and `sqlite` extras for compatibility without repeating
  driver requirements already included in the base package.
- Raise the minimum versions of RapidFuzz to `4.0.1` and Typer to `0.35.0`.
- Exclude local credentials and Kubernetes configuration from the Docker build
  context.
- Configure Dependabot cooldowns, grouped minor and patch updates, scoped commit
  messages, and keep test database major upgrades in individual pull requests.
- Fail release publication when `CHANGELOG.md` has no section for the release
  tag.

## [1.4.1] - 2026-12-22

### Added

- Add a GitHub Pages site with a guide to choosing database drivers and examples
  of query output.

### Changed

- Deploy the GitHub Pages site from `site/` with GitHub Actions.
- Rename the Docker Compose file to `docker/compose.yaml` and update the
  integration test script and documentation to use it.

### Security

- Require `POSTGRES_PASSWORD`, `MYSQL_ROOT_PASSWORD`, and `MYSQL_PASSWORD`
  in Docker Compose. Remove embedded passwords from local connection presets.

## [1.4.0] - 2026-12-18

### Changed

- Raise the cryptography extra cap to `<52`, update Ruff to `0.17.7`, and refresh the Python lockfile, including cryptography `51.0.1`, idna `3.22`, platformdirs `4.15.1`, and RapidFuzz `3.14.7`.
- Require successful CI for the tagged commit before building release artifacts, skip test jobs during release builds, and add weekly Dependabot checks for Docker Compose files.
- Add a `.dockerignore` that excludes secrets, local state, tests, development
  files, caches, and agent tooling from Docker build contexts, and expand
  `.gitignore` for local runtime and deployment state and agent tooling
  directories.

## [1.3.2] - 2026-12-01

### Changed

- Raise the Pydantic minimum to `2.14.4`. Pin DuckDB to `2.0.1` for the core install and raise its minimum to `2.0.1` in the DuckDB and all extras.
- Refresh the Python lockfile, including Typer `0.29.3` and Ruff `0.17.6`.

## [1.3.1] - 2026-11-20


### Changed

- Raise the Typer minimum to `0.29.2`, update the optional MySQL cryptography dependency to `>=50.0.2,<51`, and refresh the Python lockfile.
- Add weekly Dependabot checks for GitHub Actions and uv dependencies; refresh CI actions.
- Preserve tag-triggered CI runs, serialize publication workflows per ref, and set explicit release validation and publication timeouts.

### Fixed

- Run required CI checks for Markdown-only pull requests.
- Correct the conflicting cryptography version bounds so the MySQL and all extras can be resolved.

## [1.3.0] - 2026-11-17

### Changed

- Upgrade DuckDB to `2.0.0` and align the DuckDB and all-driver extras with that minimum version.
- Raise minimum Pydantic and Typer versions to `2.14.3` and `0.29.1`; refresh the Python lockfile.
- Update development tooling to pytest `9.2.0`, pytest-asyncio `1.5.0`, Ruff `0.17.5`, and mypy `2.4.1`.
- Streamline the README and contribution guide.

## [1.2.0] - 2026-10-28

### Added

- Add compatible stable-release checks, background TUI notifications, and confirmed uv/pipx tool upgrades with a dry-run option.

### Changed

- Update the pinned Ruff development dependency to 0.17.1.
- Update the locked `certifi` development dependency to 2026.10.23, which drops the emSign ECC Root CA - G3 root after eMudhra revoked intermediates with compromised keys.
- Cancel in-progress CI runs when a newer run starts for the same workflow and ref, and run CI for changes under `docs/` unless all changed files are Markdown.
- Remove the pull-request dependency review job.
- Require an existing `v`-prefixed tag and the reusable CI checks before publishing a release.


### Fixed

- Avoid exponential regular-expression backtracking when detecting explicit transactions in SQL with repeated leading comment delimiters, using a linear-time comment scan.

## [1.1.0] - 2026-10-15

### Added

- Execute selected SQL text in the TUI editor, with guidance when a database rejects multiple statements.
- Add `Ctrl+L` to change the row display limit, with a warning when unlimited results are enabled.
- Show affected-row counts for statements without result sets in the CLI and TUI, and show query errors in history.
- Warn when explicit transactions are opened in the TUI, where each run uses a pooled connection and transactions do not persist between runs.

### Changed

- Rename the Python distribution to `registro-db` and update installation documentation.
- Include DuckDB as a core dependency, relax selected dependency pins, and move `cryptography` to the MySQL and `all` extras.
- Pin the Docker build's `uv` version and omit the application source tree from the runtime image.
- Use Ubuntu 24.04 for GitHub Actions runners.
- Expose the TUI's schema adapter as `AppState.introspection_adapter`, retaining `adapter` as a deprecated read-only alias for plugins.

### Fixed

- Treat CLI and TUI row limits as successful, truncated queries rather than cancellations.
- Preserve PostgreSQL writes with `RETURNING` when results are truncated, and report commit failures before marking fully consumed queries successful.
- Clean up PostgreSQL transactions through the driver's public API and replace pooled connections that fail reset, preserving connected preloaded adapters such as in-memory databases.
- Publish query failure and cancellation events when stream setup fails, and distinguish failed, cancelled, and successful results in the TUI.
- Keep schema introspection errors from closing the TUI and preserve their status messages after connecting.
- Apply MySQL DSN TLS settings through an SSL context, including CA verification and client certificates.
- Preserve IPv6 brackets when rendering DSNs and masking passwords.
- Skip plugins disabled by entry-point name before importing them, and match plugin filters against both entry-point names and manifest IDs.
- Resolve the installed version using the `registro-db` distribution name.
- Honor the configured row batch size in CLI queries and accept lowercase logging levels.
- Avoid changing permissions on existing custom history directories.
- Give CSV exports unique filenames and refuse to overwrite existing files.
- Require both keys for Vim's `gg` sequence, give query editors unique widget IDs, and retain and cancel all command-palette tasks during shutdown.

## [1.0.0] - 2026-09-23

### Added

- First implementation of Registro.
