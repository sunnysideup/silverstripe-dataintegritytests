# Breaking changes: 5 -> main

Compared: `5` (725588c) -> `main` (be0d0ef), generated 2026-12-07.

## Summary

The module now requires Silverstripe 6. All build tasks were rewritten as the new Symfony-console based `BuildTask`s, so their options, URLs and output changed. The UTF-8 YAML config was removed.

## Breaking changes

### PHP

- All tasks (`DataIntegrityTest`, `DataIntegrityTestInnoDB`, `DataIntegrityTestUTF8`, `DataIntegrityTestRecentlyChanged`, `DataIntegrityMoveFieldUpOrDownClassHierarchy`, `CheckForMysqlPaginationIssuesBuildTask`, `CleanOldChangeSetsTask`): `run($request)` is replaced by `execute(InputInterface, PolyOutput): int`, and a `getOptions()` method is added. Subclasses or callers of `run()` will break. Move the logic to `execute()`.
- The `private static $segment` config is replaced by `protected static string $commandName`. Any config or subclass using `segment` (including `DataIntegrityTest::Link()`) must use `commandName`. `$title` is now typed `protected string`. `$description` is now `protected static string`. Subclasses must match.
- Parameters moved from GET variables to CLI options, and tasks now run via `sake tasks:<name>`:
  - `DataIntegrityTest`: `?do=...` becomes `--do=...`. Flags `deletesafeones`, `deleteall`, `makeobsolete`, `fixbrokendataobjects`, `deletetablealltogether` become `--` flags. `tablefield` becomes `--tablefield=Table/Field`.
  - `CheckForMysqlPaginationIssuesBuildTask`: `l`, `s`, `d`, `q`, `t` become `--limit`, `--step`, `--debug`, `--quick`, `--table`. The browser settings form was removed.
  - `CleanOldChangeSetsTask`: `days` and `forreal` become `--days` and `--forreal`.
  - `DataIntegrityMoveFieldUpOrDownClassHierarchy`: `oldtable`, `newtable`, `field` and `forreal` become `--oldtable`, `--newtable`, `--field` and `--forreal`. The "move now" links are removed.
  - `DataIntegrityTestRecentlyChanged`: `m` becomes `--minutes`. The browser form was removed.
  - `DataIntegrityTestUTF8`: `dry-run`, `force` and `table` become `--dry-run`, `--force`, `--table`.
- Command names changed: the `DataIntegrityMoveFieldUpOrDownClassHierarchy` and `DataIntegrityTestRecentlyChanged` command names keep their mixed-case spelling. The old `/dev/tasks/<segment>` URLs and `vendor/bin/sake dev/tasks/...` calls no longer apply. Update scripts and cron jobs.
- Behaviour changes:
  - Destructive actions and real runs are CLI-only. `deleteonefield` is now always treated as destructive.
  - `DataIntegrityTest::deleteonefield()` (public) no longer reads `$_GET`. It now always reports "no table has been specified" when called directly.
  - Failure paths now return `Command::FAILURE` instead of `user_error`.
  - Output is now plain text on the CLI.
  - `DataIntegrityTestUTF8` returns a failure when no tables match.
- Removed helper methods: `CheckForMysqlPaginationIssuesBuildTask::flushNowQuick()` and `flushToBrowser()`, and `DataIntegrityTestInnoDB::flushNow()` (private). `DataIntegrityTestUTF8::flushNow()` is replaced by a private `say()`. `printHelper()` is removed from `CleanOldChangeSetsTask`.
- `DataIntegrityTest::mayRunDestructive()` signature changed to `(PolyOutput $output)`. `isDestructiveAction()` now takes `(string, InputInterface)`.
- `DataIntegrityTestDefaultEntries::update()` now calls `$baseTable::get()` on the class name. `$baseTable` must be a valid DataObject class name. It was previously passed to `DataObject::get_one()`.
- `DataIntegrityTest::cleanupdb()` still uses `DatabaseAdmin::create()->cleanup()`, with the import changed to `SilverStripe\Dev\DatabaseAdmin`. It may not work on Silverstripe 6 (unconfirmed).

### Configuration

- `_config/utf8.yml` was removed. The `MySQLDatabase` charset/collation settings (`utf8mb4`, `utf8mb4_unicode_ci`) are no longer set by this module. Set them in your project config if needed. `DataIntegrityTestUTF8` aborts without `--force` if the settings are not at the defaults.
- `_config/database.legacy.yml`: the `DatabaseAdmin.classname_value_remapping` entries are commented out. Old unnamespaced class names stored in the database will no longer be remapped.

### Composer

- `silverstripe/recipe-cms` constraint changed from `^4.0 || ^5.0` to `^6.0`. This means Silverstripe 4 and 5 are no longer supported.
- Added the requirement `silverstripe/framework: ^6.3.10`.
