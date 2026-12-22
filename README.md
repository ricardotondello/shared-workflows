# shared-workflows

Shared GitHub Actions for my .NET repositories. Each one is a [composite action](https://docs.github.com/en/actions/sharing-automations/creating-actions/creating-a-composite-action), used as a step of a job.

## Actions

| Action | What it does | Required inputs | Permissions |
|---|---|---|---|
| [`dotnet`](.github/actions/dotnet/action.yml) | Restores, builds and tests the solution | | `contents: read` |
| [`nuget-publish`](.github/actions/nuget-publish/action.yml) | Publishes the packages to NuGet, only for tags that start with `v` | `nuget-user` | `contents: read`, `id-token: write` |
| [`sonarcloud`](.github/actions/sonarcloud/action.yml) | Runs the SonarCloud analysis with code coverage | `test-file-path`: folder with the built test assemblies<br>`sonar-token`<br>`sonar-project-key`<br>`sonar-organization` | `contents: read`, `pull-requests: read` |
| [`aikido`](.github/actions/aikido/action.yml) | Scans for new vulnerabilities, and fails on critical ones in dependencies | `secret-key` | `contents: read`, `pull-requests: write` |
| [`gitleaks`](.github/actions/gitleaks/action.yml) | Scans the git history for secrets | | `contents: read`, `pull-requests: write` |

`dotnet` and `nuget-publish` use the .NET 10 SDK by default. Set `dotnet-version` to use another one.

## Usage

Add the action as a step. It checks out the repository itself, so no other steps are needed:

```yaml
name: SonarCloud

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  sonar-cloud:
    name: sonar-cloud / Sonarcloud
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
    steps:
      - uses: ricardotondello/shared-workflows/.github/actions/sonarcloud@main
        with:
          test-file-path: tests/MyProject.Tests/bin/Debug/net10.0
          sonar-token: ${{ secrets.SONAR_TOKEN }}
          sonar-project-key: ${{ secrets.SONAR_PROJECTKEY }}
          sonar-organization: ${{ secrets.SONAR_ORGNAME }}
```

Actions cannot read secrets, so pass them as inputs. The permissions come from the job that uses the action.

> The job name is also the name of the status check. When the branch rules of a repository require a check, such as `sonar-cloud / Sonarcloud`, the `name` of the job must be exactly the same.

## Publishing a package

The [`nuget-publish`](.github/actions/nuget-publish/action.yml) action builds, packs and pushes the packages with [Trusted Publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing), so no API key is stored in GitHub.

1. On NuGet.org, open **Trusted Publishing** in your account menu and add a policy for the repository of the package:

   | Field | Value |
   |---|---|
   | Repository Owner | `ricardotondello` |
   | Repository | The repository of the package, not `shared-workflows` |
   | Workflow File | `nuget.yml` |
   | Environment | Leave empty |

2. Add `.github/workflows/nuget.yml` to that repository:

   ```yaml
   name: Deploy to NuGet

   on:
     push:
       tags:
       - 'v*'

   jobs:
     nuget:
       runs-on: ubuntu-latest
       permissions:
         contents: read
         id-token: write # Trusted Publishing: lets NuGet.org verify this repository and workflow
       steps:
         - uses: ricardotondello/shared-workflows/.github/actions/nuget-publish@main
           with:
             nuget-user: ricardo.tondello
   ```

3. Push a tag. The package version is the tag without the `v`:

   ```shell
   git tag v1.2.3
   git push origin v1.2.3
   ```

This is an action and not a reusable workflow because NuGet.org [does not accept](https://github.com/NuGet/NuGetGallery/issues/11000) tokens from a reusable workflow in another repository.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for more information.
