# Workflow: flutter build & test

## Description

This workflow will format, build, analyze & test a Flutter application. The app can live in the repository root or in a folder of a monorepo, e.g. `apps/mobile`.

### Generate-matrix

This requires a `package-filters.yaml` file in the `.github` folder of the repository (or the file given in `filter-file`). Generates a matrix for the listed options so the test jobs can run in parallel. Its globs are relative to the repository root.

The root app has to be defined as `.`, the other entries are folders in `<working-directory>/packages`.

### Generate-code

Generates all code once and shares it with the test jobs:

1. Runs `flutter pub get --enforce-lockfile` and verifies the formatting (rules from `analysis_options.yaml`) unless `skip-formatting` is set.
2. Generates the translations with `intl_utils`.
3. Generates the OpenAPI schema of the monorepo API with `pnpm -w turbo run api#generate:open-api` if `generate-api` is set, after setting up pnpm (`packageManager` in `package.json`) and Node (`.nvmrc`) and running `pnpm install --frozen-lockfile`.
4. Generates the network package in `packages/generated_network` with `swagger_parser` if it exists and `generate-network` is set.
5. Runs build_runner with `melos run build`.
6. Uploads the `lib` and `packages` folders of `working-directory` as an artifact.

### Test

For every entry of the matrix in parallel: downloads the generated code, analyzes the package and runs its tests with coverage. This job requires at least one test to be able to report coverage.

The coverage is measured and its HTML report uploaded for every package. Only when it is below `test-coverage` does the job fail and comment the coverage report on the pull request (one comment per package, updated on later runs).

## Inputs

| Input | Description |
| ----- | ----------- |
| `working-directory` | Directory containing the Flutter app, e.g. `apps/mobile` (defaults to `.`) |
| `filter-file` | Package filter file, its globs are relative to the repository root (defaults to `.github/package-filters.yaml`) |
| `flutter-version` | Flutter version, e.g. `3.35.4` or `3.35.x` (defaults to the latest stable version) |
| `generate-network` | Generate the network package in `packages/generated_network` with `swagger_parser` (defaults to `true`) |
| `generate-api` | Generate the OpenAPI schema of the monorepo API with `pnpm -w turbo run api#generate:open-api` before the network package is generated (defaults to `false`) |
| `build-timeout` | Time in minutes after which the generate-code job will timeout (defaults to `5`) |
| `test-timeout` | Time in minutes after which the test job will timeout (defaults to `5`) |
| `test-coverage` | Minimum required code coverage for the test job to pass, a pull request comment is only placed when the coverage is lower (defaults to `0`) |
| `skip-formatting` | Skip the formatting check (defaults to `false`) |
| `skip-reporting` | Skip measuring and reporting the code coverage (defaults to `false`) |

| Secret | Description |
| ------ | ----------- |
| `SSH_PRIVATE_KEY` | Private SSH key(s) used to fetch git dependencies from private repositories (optional) |

## Outputs

The generate-code job uploads the generated code as the `generated-code` artifact (suffixed with the last folder of `working-directory`, e.g. `generated-code-mobile`). Every test job uploads its coverage report.

## Example

```yaml
jobs:
  mobile:
    uses: wisemen-digital/devops-github-actions/.github/workflows/flutter-build-and-test.yml@v1
    with:
      working-directory: apps/mobile
      generate-api: true
      build-timeout: 10
    secrets:
      SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
```
