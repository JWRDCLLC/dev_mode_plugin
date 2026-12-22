# Dev Mode

A WordPress plugin that adds a dashboard widget with debug toggles, dev plugin controls, a site snapshot, and environment detection.

| Field  | Value |
|--------|-------|
| Type   | plugin |
| Client | internal |
| Status | active |
| Stack  | WordPress plugin, PHP 8.2+, Plugin Update Checker, PHPUnit 11 |

## Setup

`vendor/` is committed, because the plugin ships with its dependencies. To work on the code, run `composer install`.

## Test

```bash
composer test     # PHPUnit
composer lint     # PHP_CodeSniffer
composer check    # full quality checks (bin/check.php)
```

## Deploy / release

Publish a GitHub release with a tag `vX.Y.Z`. The release workflow (`.github/workflows/release.yml`) checks that the tag matches the `Version:` header in `dev-mode.php`, builds `dev-mode-plugin.zip` with `src`, `assets`, and `vendor`, writes `details.json`, and uploads both to the release.

## Updates

The plugin updates itself through Plugin Update Checker. It reads `https://github.com/JWRDCLLC/dev_mode_plugin/releases/latest/download/details.json`, which the release workflow generates. There are no separate update scripts.

## Configuration

none

## Links

- Repository: git@github.com:JWRDCLLC/dev_mode_plugin.git
- Live / staging site: none
- Tickets or docs: none
