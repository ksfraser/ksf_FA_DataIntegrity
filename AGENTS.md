# AGENTS.md — KSF FrontAccounting Architecture Notes

Operational memory for the KSF FA infrastructure codebase.

Files live under `/home/kevin/Documents/`.

Git repositories (dev trees) live under `/home/kevin/Documents/<modulename>`.

Files deployed for Integration Testing live under `ksf_Infrastructure/fa_modules/`.
This doc captures cross-module architecture **decisions** and findings. 
Read this before designing or refactoring anything that spans modules.

> **Companion doc:** `AGENTS_ARCH.md` (co-located, hardlinked into each repo)
> holds the shared module **conventions** and cross-repo engineering standards
> (module layout, coding/testing standards, dev/deploy workflow, inter-module
> hook protocols, security-area registry, FA DB gotchas). This file holds only
> decisions.

## Module Development

- **Dev tree**: `~/Documents/<module>/` — the canonical git repo
- **Deployed tree**: `ksf_Infrastructure/fa_modules/<module>/` — bind-mounted into FA containers
- **Container mounts**: `fa/ksf_fa/` and `fa/ksfii_app/` are the two runtime instances; module source is bind-mounted from `fa_modules/` into the container at `/var/www/html/modules/<module>/`
- Module code in `fa_modules/` is deployed source; keep dev repo and deployed tree in sync

## Module Naming Conventions

- Module directory: `ksf_FA_<Module>` (e.g., `ksf_FA_Notes`, `ksf_FA_CRM`)
- Git repo: `~/Documents/ksf_FA_<Module>/`
- Namespace: `ksfraser\FrontAccounting\<Module>\` (PSR-4 autoload)
- Table names: `0_ksf_<module>_<table>` (hardcoded `0_` prefix in SQL files — FA's `db_import()` resolves `0_` → `TB_PREF` at runtime; do NOT use `@TB_PREF@` or `{TB_PREF}` in module SQL)

## Security Areas

Defined in `hooks.php` `install_access()`:
- `define('SA_<MODULE>_VIEW', SS_ksf_FA_<Module> | 1);`
- `define('SA_<MODULE>_MANAGE', SS_ksf_FA_<Module> | 2);`
- `define('SA_<MODULE>_ADMIN', SS_ksf_FA_<Module> | 3);` (if applicable)

The `SS_ksf_FA_<Module>` base constant is defined per-module (typically a distinct value `<< 8`). Different modules use different base values.

## Key Conventions

- **Table naming**: `0_ksf_<module>_<noun>`, **never** `0_fa_*` — `0_` is the company prefix; `fa` as the second segment collides with FA core's own `0_fa_*` tables (see Calendar's `0_fa_preference_values` counterexample in AGENTS_ARCH.md).
- **Preference storage**: one or two values → FA system preferences via `get_pref()`/`set_pref()`; a whole bunch → a stand-alone `0_ksf_<module>_prefs` table created/pre-seeded/dropped with install/activate/uninstall; one shared key/value store → `0_ksf_module_prefs` keyed by `module_name`.
- **Table naming: `0_ksf_<module>_<noun>`, never `0_fa_*`** — `0_` is the company prefix, `fa` as second segment collides with FA core's `0_fa_*` tables (see Calendar's `0_fa_preference_values` counterexample in AGENTS_ARCH.md).

## TODO — General module development checklist

- Review `AGENTS.local.md` for module-specific notes
- Check `AGENTS_ARCH.md` for cross-module conventions and rules
- Verify `install.sql` uses hardcoded `0_` prefix (not `{TB_PREF}`)
- Verify `activate_extension()` calls `db_import()` with filename, not string
- Verify `uninstall.sql` exists for deactivation cleanup
- Verify security areas declared in `install_access()` match what pages expect
- Verify `page_security` set on all page files
- Verify PHP 7.4 compatibility (no union types, no `match()`, no `readonly`)
- Verify `fn()` arrow functions OK (PHP 7.4+)
- Check `db.inc` files (not just `*.php`) for PHP version compatibility
- Add PHPUnit suite if module lacks one
- Deploy updated `AGENTS_ARCH.md` to all holders (hardlinked file)
