# Conventions
This repository follows the shared [conventions](https://github.com/TomMaple/.github/blob/main/conventions.md) of the `Maple.*`
repositories and the [contributing guide](https://github.com/TomMaple/.github/blob/main/CONTRIBUTING.md). This file has only what is specific to this repository,
and wins over both; a shared rule is changed there, not here.

## Git
1. Required checks: `newer-sdk` too. It builds and tests with the .NET SDK after the one of `build`, because consumers may
   compile against the package with a newer compiler than ours. On a pull request without code changes (e.g., only
   `docs/`) it is skipped, which counts as passed.
1. `build` also fails when the library references a package that is not in `ALLOWED_PACKAGES` (`ci.yml`), directly or
   transitively.
