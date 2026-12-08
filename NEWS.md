<!-- NEWS.md is maintained by https://fledge.cynkra.com, contributors should not edit this file -->

# duckplyr 1.2.2.9003 (2026-12-08)

## Chore

- Declare every vignette builder in DESCRIPTION.

  - chore: Tidy DESCRIPTION with usethis::use_tidy_description()

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - chore: Run use_tidy_description() until DESCRIPTION is stable

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - chore: Declare every vignette builder in DESCRIPTION

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

- Tidy DESCRIPTION with usethis::use_tidy_description().

  - chore: Tidy DESCRIPTION with usethis::use_tidy_description()

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - chore: Run use_tidy_description() until DESCRIPTION is stable

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

## Continuous integration

- Move the release workflows to the shared reusable workflows.

  - feat(ci): Render the README by default, with `false` to opt out (https://github.com/cynkra/cynkratemplate/issues/153)

  From https://github.com/cynkra/cynkratemplate/commit/c2f5a4897aefe3c549aa0339dd8f2e6eb264c164.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Check pull requests against release branches (https://github.com/cynkra/cynkratemplate/issues/163)

  From https://github.com/cynkra/cynkratemplate/commit/f158c527768fd1218518def0d550c926d924eff4.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Skip checks for documentation-only pull requests (https://github.com/cynkra/cynkratemplate/issues/101)

  From https://github.com/cynkra/cynkratemplate/commit/f9a6eea8eda08c44621cd2df1ebd90f5a69cd1c8.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - feat(ci): Build the source tarball once per check run, check that file, and upload it (https://github.com/cynkra/cynkratemplate/issues/162)

  From https://github.com/cynkra/cynkratemplate/commit/68604c08be50ce55d9323a04535c58e20ce48e2f.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Call the shared tarball actions at `@main` (https://github.com/cynkra/cynkratemplate/issues/167)

  From https://github.com/cynkra/cynkratemplate/commit/c476eb732f3b9d2dc386cacff76aecd055c6ecef.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - feat(ci): Delete a PR's head branch once the PR is closed (https://github.com/cynkra/cynkratemplate/issues/169)

  From https://github.com/cynkra/cynkratemplate/commit/70dc358d85e0353c36d4b9c1eb74d76a9bb1622f.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Move the common actions to their latest major versions (https://github.com/cynkra/cynkratemplate/issues/171)

  From https://github.com/cynkra/cynkratemplate/commit/57432b7ee34e2950bae656e165b26b96236a200d.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Remove reverse dependencies recursively before checking (https://github.com/cynkra/cynkratemplate/issues/173)

  From https://github.com/cynkra/cynkratemplate/commit/a97b3a52619ab1f64149ec33eb4b11ec282526e5.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Accept snapshots even when the package masks base functions (https://github.com/cynkra/cynkratemplate/issues/174)

  From https://github.com/cynkra/cynkratemplate/commit/20697980d741596fe7d02d1baf9563dc96f85130.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Call the reusable release workflows of r-release-actions

  The CRAN submission, release gate, builder checks and release status are now thin callers of
  krlmlr/r-release-actions at `@main`, and the local release actions they used are gone.
  The submission and the builders take the tarball that a green run of R-CMD-check.yaml on the same commit
  built, recompressed with pigz -11, checked and uploaded, dispatched with `cran-submission=true`, instead of building their own.
  `builders.yaml` replaces `winbuilder.yaml` and adds macbuilder, and `release-status.yaml` replaces `cran-release.yaml`.
  The release process in the header of `cran-submission.yaml` now uses `vX.Y-<name>` release branches,
  a checklist pull request instead of a checklist issue, and a tag written at acceptance.
  Each caller runs only on tidyverse/duckplyr.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  (cherry picked from commit 64f1bed55f6d036061fb5a1f273ff6cef976e63c)
  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Run the release workflows in the fork that releases duckplyr

  The callers of r-release-actions now run on krlmlr/duckplyr, where duckplyr's releases are submitted,
  and their dispatch commands name it.
  The header of `cran-submission.yaml` adds what the reusable workflow expects from a fork:
  the branch head, a check run and the checklist pull request in the fork,
  and the printed commands that bring tidyverse/duckplyr in line by hand.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  (cherry picked from commit 20806e6a6b1aa1c7d911894f87de88d6974176fd)
  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

- Sync workflows with cynkra/cynkratemplate.

  - feat(ci): Render the README by default, with `false` to opt out (https://github.com/cynkra/cynkratemplate/issues/153)

  From https://github.com/cynkra/cynkratemplate/commit/c2f5a4897aefe3c549aa0339dd8f2e6eb264c164.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Check pull requests against release branches (https://github.com/cynkra/cynkratemplate/issues/163)

  From https://github.com/cynkra/cynkratemplate/commit/f158c527768fd1218518def0d550c926d924eff4.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Skip checks for documentation-only pull requests (https://github.com/cynkra/cynkratemplate/issues/101)

  From https://github.com/cynkra/cynkratemplate/commit/f9a6eea8eda08c44621cd2df1ebd90f5a69cd1c8.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - feat(ci): Build the source tarball once per check run, check that file, and upload it (https://github.com/cynkra/cynkratemplate/issues/162)

  From https://github.com/cynkra/cynkratemplate/commit/68604c08be50ce55d9323a04535c58e20ce48e2f.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Call the shared tarball actions at `@main` (https://github.com/cynkra/cynkratemplate/issues/167)

  From https://github.com/cynkra/cynkratemplate/commit/c476eb732f3b9d2dc386cacff76aecd055c6ecef.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - feat(ci): Delete a PR's head branch once the PR is closed (https://github.com/cynkra/cynkratemplate/issues/169)

  From https://github.com/cynkra/cynkratemplate/commit/70dc358d85e0353c36d4b9c1eb74d76a9bb1622f.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Move the common actions to their latest major versions (https://github.com/cynkra/cynkratemplate/issues/171)

  From https://github.com/cynkra/cynkratemplate/commit/57432b7ee34e2950bae656e165b26b96236a200d.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Remove reverse dependencies recursively before checking (https://github.com/cynkra/cynkratemplate/issues/173)

  From https://github.com/cynkra/cynkratemplate/commit/a97b3a52619ab1f64149ec33eb4b11ec282526e5.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  - ci: Accept snapshots even when the package masks base functions (https://github.com/cynkra/cynkratemplate/issues/174)

  From https://github.com/cynkra/cynkratemplate/commit/20697980d741596fe7d02d1baf9563dc96f85130.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

## Testing

- Compare the fallback config snapshots as text.

  fallback_config() writes the config with write.dcf() in text mode,
  so Windows writes CRLF line endings,
  while the stored snapshots, as shipped in a source tarball built on Linux, have LF.
  Comparing them with compare_file_text() ignores the line endings.

  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  Staged-in: https://github.com/krlmlr/duckplyr/pull/60


# duckplyr 1.2.2.9002 (2026-12-03)

## Chore

- Auto-update from GitHub Actions (#974).


# duckplyr 1.2.2.9001 (2026-11-28)

## Bug fixes

- Correct wording in instructions for enabling fallback logging (#141).

- Improve and test fallback telemetry (#115).

### ci

- Backport kit fixes from `rigraph`, `duckdb-r` and `dm`.

- Forbid reuse of new columns created in `summarize()` (#72, #106).

### ci

- Emit empty package matrix when there are no (rev)deps.

## Features

- Prefer `cli::cli_abort()` over `stop()` or `rlang::abort()` (#114).

### ci

- Align the `revdep2`, `revdep4` and `revdepx` subsystems with `rigraph`.

- Enable `across()` translation for primitive functions such as `sum()` (#906, #907).

## Chore

- Remove `dplyr_reconstruct()` method (#48).

- Auto-update from GitHub Actions.

  Run: https://github.com/krlmlr/duckplyr/actions/runs/45921665875

- Auto-update from GitHub Actions.

  Run: https://github.com/krlmlr/duckplyr/actions/runs/39884708841

- Auto-update from GitHub Actions.

  Run: https://github.com/krlmlr/duckplyr/actions/runs/36367062553

- `pkg_review()` (#150).

- Remove Copilot setup steps.

- Implement almost all dplyr methods (#105).

- Auto-update from GitHub Actions (#943).

- New `ext_install()`, use rfuns extension to implement equality (#83, #93).

- Auto-update from GitHub Actions (#932).

- Add ccache to `.gitignore` and `.Rbuildignore`.

- Auto-update from GitHub Actions (#913).

- Auto-update from GitHub Actions (#902).

- Auto-update from GitHub Actions (#900).

## Continuous integration

- Run coverage checks after pkgdown push.

- Survive an archived CRAN package, cache revdep compiles (@krlmlr, #952).

- Fix Windows ARM build.

- Wrap the commit status update into an action.

- Route ccache through one-word compiler wrappers on Unix.

- Name every step and restore the log entry `setup-pandoc` swallows.

- Add sharded `revdep2` workflow.

- Remove unused pr-commands workflow.

- Fix continuous benchmark (touchstone) workflow (@krlmlr, #938).

- Lock down `format-suggest` egress (audit → block).

- Run on Ubuntu 26.04.

- Align workflows with template.

- Update ccache-action reference.

- Bump action version.

- Create snapshot update PR against correct branch.

- Clarify rationale for not deploying on schedule.

- Only run fledge on pushes to main.

- Tweak fledge workflow and ccache action.

- Cosmetics.

- Bump action versions.

- Install clang-format-21.

- Align fledge workflow.

- Harmonize.

- Ignore failing test with duckdb 1.5.0.

## Documentation

- Adopt the shared README rendering configuration (@krlmlr, #955).

- New `fallback_sitrep()` and related functionality for collecting telemetry data (#102, #111).

- Update Plausible analytics snippet (@jeroenjanssens, #910).

## Testing

- Test that `vec_ptype()` does not materialize (#149).

- Scrub volatile factor hashes from snapshots for dev rlang (@krlmlr, #929).

## fledge

- CRAN pre-release v1.2.1.9900 (#928).

- CRAN release v1.2.1 (#898).

## compat

- `as_tbl()` attach finalizer to `lazy_query`, not `tbl`, for compatibility with dbplyr 2.6.0 (#919).

## Uncategorized

- Merge pull request #41 from krlmlr/claude/release-1.2.2.

- Feat(ci): Run R-hub checks on every `cran-*` push, through `rhub-setup` and `rhub-check` actions (cynkra/cynkratemplate#145).

- Feat(ci): Report coverage on pull requests from this repository (cynkra/cynkratemplate#146).

- Ci: Bound every job with `timeout-minutes` (cynkra/cynkratemplate#144).

- Fix(ci): Collect the fleet's workflow fixes after the move to central actions (cynkra/cynkratemplate#139).

- Chore: Drop the last traces of `allow_materialization` from `prudence_parse()`.

- Ci: Pass workflow context through the environment, not into script text (#102).

- Ci: Run all smoke-test checks even when one fails (#97).

- Ci: Apply matrix `env` vars in the workflow, not in custom actions (#95).

- Ci: Link the responsible workflow run in snapshot update PRs (#96).

- Ci: Unify fledge.yaml across cynkratemplate and fledge (#86).


# duckplyr 1.2.2.9000 (2026-10-25)

## fledge

- CRAN pre-release v1.2.1.9900 (#928).

## Compatibility

- `as_tbl()` attaches finalizer to `lazy_query`, not `tbl`, for compatibility with dbplyr 2.6.0 (#919).

## Bug fixes

- Correct wording in instructions for enabling fallback logging (#141).

- Improve and test fallback telemetry (#115).

- Forbid reuse of new columns created in `summarize()` (#72, #106).

### ci

- Backport kit fixes from `rigraph`, `duckdb-r` and `dm`.

- Emit empty package matrix when there are no (rev)deps.

## Features

- Prefer `cli::cli_abort()` over `stop()` or `rlang::abort()` (#114).

- Enable `across()` translation for primitive functions such as `sum()` (#906, #907).

### ci

- Align the `revdep2`, `revdep4` and `revdepx` subsystems with `rigraph`.

## Chore

- Auto-update from GitHub Actions (#964).

- Auto-update from GitHub Actions.

  Run: https://github.com/krlmlr/duckplyr/actions/runs/36367062553

- `pkg_review()` (#150).

- Remove Copilot setup steps.

- Implement almost all dplyr methods (#105).

- Auto-update from GitHub Actions (#943).

- New `ext_install()`, use rfuns extension to implement equality (#83, #93).

- Auto-update from GitHub Actions (#932).

## Continuous integration

- Run coverage checks after pkgdown push.

- Survive an archived CRAN package, cache revdep compiles (@krlmlr, #952).

- Fix Windows ARM build.

- Wrap the commit status update into an action.

- Route ccache through one-word compiler wrappers on Unix.

- Name every step and restore the log entry `setup-pandoc` swallows.

- Add sharded `revdep2` workflow.

- Remove unused pr-commands workflow.

- Fix continuous benchmark (touchstone) workflow (@krlmlr, #938).

- Lock down `format-suggest` egress (audit → block).

- Run on Ubuntu 26.04.

- Align workflows with template.

## Documentation

- Adopt the shared README rendering configuration (@krlmlr, #955).

- New `fallback_sitrep()` and related functionality for collecting telemetry data (#102, #111).

- Update Plausible analytics snippet (@jeroenjanssens, #910).

## Testing

- Test that `vec_ptype()` does not materialize (#149).

## Uncategorized

- Feat(ci): Run R-hub checks on every `cran-*` push, through `rhub-setup` and `rhub-check` actions (cynkra/cynkratemplate#145).

- Feat(ci): Report coverage on pull requests from this repository (cynkra/cynkratemplate#146).

- Ci: Bound every job with `timeout-minutes` (cynkra/cynkratemplate#144).

- Fix(ci): Collect the fleet's workflow fixes after the move to central actions (cynkra/cynkratemplate#139).

- Chore: Drop the last traces of `allow_materialization` from `prudence_parse()`.

- Ci: Pass workflow context through the environment, not into script text (#102).

- Ci: Run all smoke-test checks even when one fails (#97).

- Ci: Apply matrix `env` vars in the workflow, not in custom actions (#95).

- Ci: Link the responsible workflow run in snapshot update PRs (#96).



# duckplyr 1.2.2 (2026-10-22)

## Features

- duckplyr now works with duckdb 2.0.0. It refuses to load with duckdb 3.0.0 or later and asks to upgrade duckplyr instead.


# duckplyr 1.2.1 (2026-03-09)

## Bug fixes

- Filter write-only options before passing to read functions in `compute_parquet()` and `compute_csv()` (#886, #887).

## Continuous integration

- Fix failing test on macos (@joakimlinde, #888).


# duckplyr 1.2.0 (2026-02-24)

## Features

- Establish compatibility with dplyr 1.2.0, this is now the minimum required version.

- New `read_tbl_duckdb()` reads a table from a DuckDB database file by attaching it to the default connection (#414, #828).

  ``` r
  db_path <- tempfile(fileext = ".duckdb")
  con <- DBI::dbConnect(duckdb::duckdb(), db_path)
  DBI::dbWriteTable(con, "my_table", data.frame(x = 1:5, y = letters[1:5]))
  DBI::dbDisconnect(con)

  read_tbl_duckdb(db_path, "my_table") |>
    filter(x > 2)

  unlink(db_path)
  ```

- `first()`, `last()`, `nth()`, `round()`, and `n()` inside `mutate(.by = ...)` are now translated directly to DuckDB (#626, #854).

  ``` r
  duckdb_tibble(g = c("a", "a", "b", "b", "b"), x = c(10, 20, 30, 40, 50), .prudence = "stingy") |>
    summarise(.by = g, first_x = first(x), last_x = last(x), second_x = nth(x, 2))

  duckdb_tibble(g = c("a", "a", "b", "b"), x = 1:4, .prudence = "stingy") |>
    mutate(count = n(), .by = g)
  ```

- `compute_parquet()` and `compute_csv()` now accept an `options` argument to pass format-specific settings to the underlying DuckDB operation and also applies them when reading back the data (#729, #821).

  ``` r
  df <- duckdb_tibble(x = 1:3, y = c("a", "b", "c"), .prudence = "stingy")
  path <- tempfile(fileext = ".parquet")
  compute_parquet(df, path, options = list(compression = "zstd"))
  ```

- `compute_parquet()` and `compute_csv()` are now generic S3 functions, making it easier to add methods for custom classes (#746, #818).

- Functions with named arguments are now translated to DuckDB (#822).

  ``` r
  duckdb_tibble(x = c(1.23, 4.56, 7.89), .prudence = "stingy") |>
    mutate(y = round(x, digits = 1L))
  ```

- `transmute()` can now reference new variables created within the same call (#796, #819).

  ``` r
  duckdb_tibble(x = 1:3, .prudence = "stingy") |>
    transmute(y = x * 2, z = y + 10)
  ```

- Add experimental translation for `filter_out()` (#869, #870).

  ``` r
  duckdb_tibble(x = 1:3, .prudence = "stingy") |>
    filter_out(x > 2)
  ```


## Documentation

- Document `row.names` incompatibility (#603, #825).

- Add examples for specifying CSV column types by name (#775, #820).

- Add superseded lifecycle badge to `transmute()` documentation (#364, #824).

- Add blog post to pkgdown config (#612, #827).

- Review contributing guide (#657).

## Chore

- Align internal tests with dplyr 1.2.0 (#863).

- Migrate from deprecated qs to qs2 (#846, #847).

- Format code with air.


# duckplyr 1.1.3 (2025-11-04)

## Features

- `read_file_duckdb()` only wraps `path` into a list if the length is not equal to one, to support `read_stat()`.

## Continuous integration

- Avoid example failing in R 4.2 and older.

## Documentation

- Add "Supported by Posit" badge.


# duckplyr 1.1.2 (2025-09-17)

## Features

- Fully support `dd::...()` syntax (#795).

- Threshold for `prudence = "thrifty"` is reduced to 1000 cells when the data comes from a remote data source.

- Support named arguments for `dd::...()` functions.

## Performance

- Generate a more balanced expresion when translating `%in%` to avoid performance problems in duckdb v1.4.0.


# duckplyr 1.1.1 (2025-07-29)

## Chore

- Fix CRAN failure with `_R_CHECK_THINGS_IN_OTHER_DIRS_=true`.


# duckplyr 1.1.0 (2025-05-08)

This release improves compatibility with dbplyr and DuckDB.
See `vignette("duckdb")` for details.

## Features

- Pass functions prefixed with `dd$` directly to DuckDB, e.g., `dd$ROW()` will be translated as DuckDB's `ROW()` function (#658).

- New `as_tbl()` to convert to a dbplyr tbl object (#634, #685).

- Register Ark methods for Positron's "Variables" pane (@DavisVaughan, #661, #678). DuckDB tibbles are no longer displayed as data frames in the "Variables" pane due to a limitation in Positron. Use `collect()` to convert them to data frames if you rely on the viewer functionality.

- Translate `n_distinct()` as macro with support for `na.rm = TRUE` (@joakimlinde, #572, #655).

- Translate `coalesce()`.

- `compute()` does not have a fallback, failures are reported to the client (#637).

- Implement `slice_head()` (#640).

## Bug fixes

- Set functions like `union()` no longer trigger materialization (#654, #692).

- Joins no longer materialize the input data when the package is used with `methods_overwrite()` or `library(duckplyr)` (#641).

- Correct formatting for controlled fallbacks with `Sys.setenv(DUCKPLYR_FALLBACK_INFO = TRUE)`.

## Chore

- Bump duckdb and pillar dependencies.

- Use roxyglobals from CRAN rather than GitHub (@andreranza, #659).

- Bring tools and patch up to date (@joakimlinde, #647).

- Internal `rel_to_df()` needs `prudence` argument (#644).

- Fix sync scripts and add reproducible code (#639).

- Check loadability of extensions in test (#636).

## Documentation

- Document `slice_head()` as supported.

- Add Posit's ROR ID (#592).

- Add `vignette("duckdb")` (#690).

- Add experimental badge.

- Verbose `conflict_prefer()` (#667, #684).

- Typos + clarification edits to "large" vignette (@mine-cetinkaya-rundel, #665).

## Testing

- Skip tests using `grep()` or `sub()` on CRAN.


# duckplyr 1.0.1 (2025-02-21)

## Bug fixes

- Check if extensions can be loaded before running examples and vignettes (#620).

- Show source of error if data frame cannot be converted to duck frame (#614).

- Correct formatting for controlled fallbacks with `Sys.setenv(DUCKPLYR_FALLBACK_INFO = TRUE)`

## Chore

- Require duckdb \>= 1.2.0 (#619).

- Break this version with duckdb 2.0.0 (#623).

## Documentation

- Separate `?compute_parquet` and `?compute_csv` (#610, #622).

- Italicize book title in README (@wibeasley, #607).

- Fix typo in `filter(.by = ...)` error message (@maelle, #611).

- Fix link in documentation (#600, #601).


# duckplyr 1.0.0 (2025-02-02)

## Features

### Large data

- Improved support for handling large data from files and S3: ingestion with `read_parquet_duckdb()` and others, and materialization with `as_duckdb_tibble()`, `compute.duckplyr_df()` and `compute_file()`. See `vignette("large")` for details.

- Control automatic materialization of duckplyr frames with the new `prudence` argument to `as_duckdb_tibble()`, `duckdb_tibble()`, `compute.duckplyr_df()` and `compute_file()`. See `vignette("prudence")` for details.

### New functions

- `read_csv_duckdb()` and others, deprecating `duckplyr_df_from_csv()` and `df_from_csv()` (#210, #396, #459).

- `read_sql_duckdb()` (experimental) to run SQL queries against the default DuckDB connection and return the result as a duckplyr frame (duckdb/duckdb-r#32, #397).

- `db_exec()` to execute configuration queries against the default duckdb connection (#39, #165, #227, #404, #459).

- `duckdb_tibble()` (#382, #457).

- `as_duckdb_tibble()`, replaces `as_duckplyr_tibble()` and `as_duckplyr_df()` (#383, #457) and supports dbplyr connections to a duckdb database (#86, #211, #226).

- `compute_parquet()` and `compute_csv()`, implement `compute.duckplyr_df()` (#409, #430).

- `fallback_config()` to create a configuration file for the settings that do not affect behavior (#216, #426).

- `is_duckdb_tibble()`, deprecates `is_duckplyr_df()` (#391, #392).

- `last_rel()` to retrieve the last relation object used in materialization (#209, #375).

- Add `"prudent_duckplyr_df"` class that stops automatic materialization and requires `collect()` (#381, #390).

### Translations

- , @lionel-,, Partial support for `across()` in `mutate()` and `summarise()` (#296, #306, #3 @DavisVaughan).

- Implement `na.rm` handling for `sum()`, `min()`, `max()`, `any()` and `all()`, with fallback for window functions (#205, #566).

- Add support for `sub()` and `gsub()` (@toppyy, #420).

- Handle `dplyr::desc()` (#550).

- Avoid forwarding `is.na()` to `is.nan()` to support non-numeric data, avoid checking roundtrip for timestamp data (#482).

- Correctly handle missing values in `if_else()`.

- Limit number of items that can be handled with `%in%` (#319).

- `duckdb_tibble()` checks if columns can be represented in DuckDB (#537).

- Fall back to dplyr when passing `multiple` with joins (#323).

### Error messages

- Improve fallback error message by explicitly materializing (#432, #456).

- Point to the native CSV reader if encountering data frames read with readr (#127, #469).

- Improve `as_duckdb_tibble()` error message for invalid `x` (@maelle, #339).

### Behavior

- Depend on dplyr instead of reexporting all generics (#405). Nothing changes for users in scripts. When using duckplyr in a package, you now also need to import dplyr.

- Fallback logging is now on by default, can be disabled with configuration (#422).

- The default DuckDB connection is now based on a file, the location defaults to a subdirectory of `tempdir()` and can be controlled with the `DUCKPLYR_TEMP_DIR` environment variable (#439, #448, #561).

- `collect()` returns a tibble (#438, #447).

- `explain()` returns the input, invisibly (#331).

## Bug fixes

- Compute ptype only for join columns in a safe way without materialization, not for the entire data frame (#289).

- Internal `expr_scrub()` (used for telemetry) can handle function-definitions (@toppyy, #268, #271).

- Harden telemetry code against invalid arguments (#321).

## Documentation

- New articles: `vignette("large")`, `vignette("prudence")`, `vignette("fallback")`, `vignette("limits")`, `vignette("developers")`, `vignette("telemetry")` (#207, #504).

- New `flights_df()` used instead of `palmerpenguins::penguins` (#408).

- Move to the tidyverse GitHub organization, new repository URL <https://github.com/tidyverse/duckplyr/> (#225).

- Avoid base pipe in examples for compatibility with R 4.0.0 (#463, #466).

## Performance

- Comparison expressions are translated in a way that allows them to be pushed down to Parquet (@toppyy, #270).

- Printing a duckplyr frame no longer materializes (#255, #378).

- Prefer `vctrs::new_data_frame()` over `tibble()` (#500).


# duckplyr 0.4.1 (2024-07-11)

## Features

- `df_from_file()` and related functions support multiple files (#194, #195), show a clear error message for non-string `path` arguments (#182), and create a tibble by default (#177).
- New `as_duckplyr_tibble()` to convert a data frame to a duckplyr tibble (#177).
- Support descending sort for character and other non-numeric data (@toppyy, #92, #175).
- Avoid setting memory limit (#193).
- Check compatibility of join columns (#168, #185).
- Explicitly list supported functions, add contributing guide, add analysis scripts for GitHub activity data (#179).

## Documentation

- Add contributing guide (#179).
- Show a startup message at package load if telemetry is not configured (#188, #198).
- `?df_from_file` shows how to read multiple files (#181, #186) and how to specify CSV column types (#140, #189), and is shown correctly in reference index (#173, #190).
- Discuss dbplyr in README (#145, #191).
- Add analysis scripts for GitHub activity data (#179).


# duckplyr 0.4.0 (2024-05-21)

## Features

- Use built-in rfuns extension to implement equality and inequality operators, improve translation for `as.integer()`, `NA` and `%in%` (#83, #154, #148, #155, #159, #160).
- Reexport non-deprecated dplyr functions (#144, #163).
- `library(duckplyr)` calls `methods_overwrite()` (#164).
- Only allow constant patterns in `grepl()`.
- Explicitly reject calls with named arguments for now.
- Reduce default memory limit to 1 GB.

## Bug fixes

- Stricter type checks in the set operations `intersect()`, `setdiff()`, `symdiff()`, `union()`, and `union_all()` (#169).
- Distinguish between constant `NA` and those used in an expression (#157).
- `head(-1)` forwards to the default implementation (#131, #156).
- Fix cli syntax for internal error message (#151).
- More careful detection of row names in data frame.
- Always check roundtrip for timestamp columns.
- `left_join()` and other join functions call `auto_copy()`.
- Only reset expression depth if it has been set before.
- Require fallback if the result contains duplicate column names when ignoring case.
- `row_number()` returns integer.
- `is.na(NaN)` is `TRUE`.
- `named `count`, summarise(count = n(), count = n())` creates only one colum.
- Correct wording in instructions for enabling fallback logging (@TimTaylor, #141).

## Chore

- Remove styler dependency (#137, #138).
- Avoid error from stats collection.

## Documentation

- Mention wildcards to read multiple files in `?df_from_file` (@andreranza, #133, #134).

## Testing

- Reenable tests that now run successfully (#166).
- Synchronize tests (#153).
- Test that `vec_ptype()` does not materialize (#149).
- Improve telemetry tests.
- Promote equality checks to `expect_identical()` to capture differences between doubles and integers.


# duckplyr 0.3.2 (2024-03-17)

## Bug fixes

- Run autoupload in function so that it will be checked by static analysis (#122).

## Features

- New `df_to_parquet()` to write to Parquet, new convenience functions `df_from_csv()`, `duckdb_df_from_csv()`, `df_from_parquet()` and `duckdb_df_from_parquet()` (#87, #89, #96, #128).


# duckplyr 0.3.1 (2024-03-08)

## Bug fixes

- , #106), Forbid reuse of new columns created in `summarise()` (#.
- `no longer restores subclass, summarise().
- Disambiguate computation of `log10()` and `log()`.
- Fix division by zero for positive and negative numbers.

## Features

- New `fallback_sitrep()` and related functionality for collecting telemetry data (#102, #107, #110, #111, #115). No data is collected by default, only a message is displayed once per session and then every eight hours. Opt in or opt out by setting environment variables.
- Implement `group_by()` and other methods to collect fallback information (#94, #104, #105).
- Set memory limit and temporary directory for duckdb.
- Implement `suppressWarnings()` as the identity function.
- Prefer `cli::cli_abort()` over `stop()` or `rlang::abort()` (#114).
- Translate `.data$a` and `.env$a`.
- Strict checks for column class, only supporting `integer`, `numeric`, `logical`, `Date`, `POSIXct`, and `difftime` for now.
- If the environment variable `DUCKPLYR_METHODS_OVERWRITE` is set to `TRUE`, loading duckplyr automatically calls `methods_overwrite()`.

## Internal

- Better duckdb tests.
- Use standalone purrr for dplyr compatibility.

## Testing

- Add tests for correct base of `log()` and `log10()`.

## Documentation

- `methods_overwrite()` and `methods_restore()` show a message.


# duckplyr 0.3.0 (2023-12-10)

## Bug fixes

- `grepl(x = NA)` gives correct results.
- Fix `auto_copy()` for non-data-frame input.
- Add output order preservation for filters.
- `distinct()` now preserves order in corner cases (#77, #78).
- Consistent computation of `log(0)` and `log(-1)` (#75, #76).

## Features

- Only allow constants in `mutate()` that are actually representable in duckdb (#73).
- Avoid translating `ifelse()`, support `if_else()` (#79).

## Documentation

- Separate and explain the new relational examples (@wibeasley, #84).

## Testing

- Add test that TPC-H queries can be processed.

## Chore

- Sync with dplyr 1.1.4 (#82).
- Remove `dplyr_reconstruct()` method (#48).
- Render README.
- Fix code generated by `meta_replay()`.
- Bump constructive dependency.
- Fix output order for `arrange()` in case of ties.
- Update duckdb tests.
- Only implement newer `slice_sample()`, not `sample_n()` or `sample_frac()` (#74).
- Sync generated files (#71).


# duckplyr 0.2.3 (2023-11-08)

## Performance

- Join using `IS NOT DISTINCT FROM` for faster execution (duckdb/duckdb-r#41, #68).

## Documentation

- Add stability to README output (@maelle, #62, #65).


# duckplyr 0.2.2 (2023-10-16)

## Bug fixes

- `, #64), summarise()` keeps `"duckplyr_df"` class (#.

- Fix compatibility with duckdb \>= 0.9.1.

## Chore

- Skip tests that give different output on dev tidyselect.

- Import `utils::globalVariables()`.

## Documentation

- Small README improvements (@maelle, #34, #57).

- Fix 301 in README.


# duckplyr 0.2.1 (2023-09-16)

- Improve documentation.

- Work around problem with `dplyr_reconstruct()` in R 4.3.

- Rename `duckdb_from_file()` to `df_from_file()`.

- Unexport private `duckdb_rel_from_df()`, `rel_from_df()`, `wrap_df()` and `wrap_integer()`.

- Reexport `%>%` and `tibble()`.


# duckplyr 0.2.0 (2023-09-10)

- Implement relational API for DuckDB.


# duckplyr 0.1.0 (2023-07-03)

## Bug fixes

- Fix examples.

## Chore

- Add CRAN install instructions.
- Satisfy `R CMD check`.
- Document argument.
- Error on NOTE.
- Remove `relexpr_window()` for now.

## Documentation

- Clean up reference.

## Uncategorized

Initial version, exporting:
- `new_relational()` to construct objects of class `"relational"`
- Generics `rel_aggregate()`, `rel_distinct()`, `rel_filter()`, `rel_join()`, `rel_limit()`, `rel_names()`, `rel_order()`, `rel_project()`, `rel_set_diff()`, `rel_set_intersect()`, `rel_set_symdiff()`, `rel_to_df()`, `rel_union_all()`
- `new_relexpr()` to construct objects of class `"relational_relexpr"`
- Expression builders `relexpr_constant()`, `relexpr_function()`, `relexpr_reference()`, `relexpr_set_alias()`, `relexpr_window()`
