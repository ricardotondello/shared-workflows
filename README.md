# shared-workflows

Reusable GitHub Actions workflows for my .NET repositories.

## Workflows

| Workflow | What it does | Inputs | Secrets |
|---|---|---|---|
| [`dotnet.yml`](.github/workflows/dotnet.yml) | Restores, builds and tests the solution on Ubuntu with the .NET 10 SDK | | |
| [`nuget.yml`](.github/workflows/nuget.yml) | Packs the projects and pushes them to NuGet, only for tags that start with `v` | | `NUGET_AUTH_TOKEN` |
| [`sonarcloud.yml`](.github/workflows/sonarcloud.yml) | Runs the SonarCloud analysis with code coverage | `test_file_path` (required): folder with the built test assemblies | `SONAR_TOKEN`, `SONAR_PROJECTKEY`, `SONAR_ORGNAME` |
| [`aikido.yml`](.github/workflows/aikido.yml) | Scans for new vulnerabilities, and fails on critical ones in dependencies | | `AIKIDO_SECRET_KEY` |
| [`gitleaks.yml`](.github/workflows/gitleaks.yml) | Scans the git history for secrets | | |

## Usage

Call a workflow from a job in your repository:

```yaml
name: .NET

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  build-and-tests:
    uses: ricardotondello/shared-workflows/.github/workflows/dotnet.yml@main
```

Workflows that need secrets can inherit them from the calling repository:

```yaml
jobs:
  sonar-cloud:
    uses: ricardotondello/shared-workflows/.github/workflows/sonarcloud.yml@main
    with:
      test_file_path: tests/MyProject.Tests/bin/Debug/net10.0
    secrets: inherit
```

`aikido.yml` and `gitleaks.yml` need the `pull-requests: write` permission. If the default permissions of your repository are read-only, grant it in the calling job.

## Publishing a package

The package version comes from the tag, without the `v`. This publishes version 1.2.3 from a repository that calls `nuget.yml` on `v*` tags:

```shell
git tag v1.2.3
git push origin v1.2.3
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for more information.
