# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.6.8 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (14 errors), `config.platform.php` pinned to `Requires PHP` 8.1, a prod-only `vendor/composer/installed.json`, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-table-of-contents` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-table-of-contents check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- `.distignore` and `.gitattributes` are copies of the fleet source in mai-accordion. Keep them byte-identical.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- No test suite and no npm build.
