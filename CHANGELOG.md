# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For more details, please refer to `PackageReleaseNotes.txt` on a per assembly basis in the `.nuget` folder.

> [!NOTE]
> Changelog entries prior to version 9.0.1 was migrated from previous versions of Cuemon.Extensions.Globalization.

## [11.0.1] - 2026-12-19

This is a patch release that upgrades package dependencies, builds the documentation with the shared framework-view builder, and splits CI into verification, release and deployment workflows. The public API is unchanged.

### Added

- Runnable `csrun` run actions for both DocFX examples through `.docfx/BuildRunActions.ps1`, `.docfx/run-actions.manifest.json`, `.docfx/run-actions.settings.json` and the `.docfx/templates/modern/public` template layer, with tests in `.docfx/TestRunActions.ps1`,
- DocFX framework-view image checks in `.docfx/TestDocfxImage.ps1` and `.docfx/TestFrameworkSearch.ps1`,
- GitHub Actions workflows for shared verification (`verify.yml`), pull requests (`pr.yml`), prereleases (`prerelease.yml`), releases (`release.yml`), deployment (`deploy.yml`) and release assurance (`assurance.yml`), with NuGet publication through Trusted Publishing, plus DocFX completion scripts in `.github/scripts`.

### Changed

- Updated `Codebelt.Extensions.YamlDotNet` from 11.0.0 to 11.0.1,
- Updated test and analyzer dependencies: `Codebelt.Extensions.Xunit` from 13.0.0 to 13.0.1, `Codebelt.Coverlet.MTP` from 11.0.0 to 11.1.0, `Microsoft.NET.Test.Sdk` from 18.12.0 to 18.13.0, `xunit.v3` and `xunit.v3.runner.console` from 4.0.3 to 4.0.4, `xunit.runner.visualstudio` from 4.0.1 to 4.0.2, and `SonarAnalyzer.CSharp` from 10.36.0.15337 to 10.38.0.16364,
- Migrated `.docfx/BuildDocfxImage.ps1` and `.docfx/docfx.json` to the shared `codebeltnet/docfx:2` builder, which renders net11.0, net10.0 and netstandard2.0 views,
- Gave both DocFX examples an entry point so they run as shown,
- Updated `service-update.yml` and `trigger-downstream.yml` to `kebab-case` inputs with legacy payload fallback, and downstream dispatch now requires release assurance,
- Service updates must name a stable MAJOR.MINOR.PATCH version,
- Updated `scorecard.yml` to least-privilege permissions and scorecard action v2.6.0,
- Updated `.github/CONTRIBUTING.md`, `AGENTS.md` and `README.md` for the new workflows and DocFX build.

### Removed

- `.github/workflows/ci-pipeline.yml`, replaced by the split verification and release workflows,
- `.docfx/Dockerfile.docfx` and `.docfx/nginx.conf`, replaced by the shared builder.

### Fixed

- The OpenSSF Scorecard badge in `README.md` showed the score of another repository,
- Service updates no longer fail when a package's pending release notes block lacks an `# ALM` heading; the note is added under a new `# ALM` heading instead.

## [11.0.0] - 2026-11-12

This is a major release that replaces the dedicated .NET 9 target with .NET 11 while retaining .NET 10 and .NET Standard 2.0. It also updates dependencies, test environments, release automation, and documentation hosting.

### Added

- A dedicated .NET 11 library target and test target,
- `SonarAnalyzer.CSharp` 10.36.0.15337 as a private analyzer dependency for source projects.

### Changed

- Updated `Codebelt.Extensions.YamlDotNet` from 10.1.9 to 11.0.0,
- Updated test dependencies `Codebelt.Extensions.Xunit` from 12.0.2 to 13.0.0, `Codebelt.Coverlet.MTP` from 10.1.0 to 11.0.0, `Microsoft.NET.Test.Sdk` from 18.11.0 to 18.12.0, `Microsoft.Testing.Extensions.HangDump` from 2.5.1 to 2.5.3, and `xunit.v3` and `xunit.v3.runner.console` from 4.0.2 to 4.0.3,
- Moved Linux CI and downstream triggers to Ubuntu 26.04, updated and pinned Scorecard workflow actions, and split Docker test runners by .NET 10 and .NET 11,
- Service automation retains pending release versions and existing package notes and validates release dates,
- Updated contributor guidance and package availability for the supported frameworks and test environments,
- Required file-scoped namespaces in C# code and disabled NuGet audit for test projects.

### Removed

- The dedicated .NET 9 library and test targets; the library retains a .NET Standard 2.0 asset,
- The repository's benchmark prompt.

### Fixed

- Fingerprinted documentation assets use immutable caching for successful and 304 responses, no-store for errors, and full responses instead of ranges.

## [10.0.13] - 2026-10-17

This is a patch release updating dependencies, documentation hosting, and repository agent guidance.

### Added

- Added "Codebelt.Coverlet.MTP" 10.1.0 for MTP coverage and "Microsoft.Testing.Extensions.HangDump" 2.5.1 for hang diagnostics,
- Added an nginx configuration serving documentation on port 8080, caching fingerprinted assets, and disabling caching for stable URLs.

### Changed

- Updated "Codebelt.Extensions.Xunit" from 12.0.1 to 12.0.2,
- Updated "Codebelt.Extensions.YamlDotNet" from 10.1.8 to 10.1.9,
- Updated "Microsoft.NET.Test.Sdk" from 18.10.0 to 18.11.0,
- Updated "xunit.v3" from 4.0.1 to 4.0.2,
- Updated "xunit.v3.runner.console" from 4.0.1 to 4.0.2,
- Updated "xunit.runner.visualstudio" from 4.0.0 to 4.0.1,
- Updated the DocFX container to use dhi.io/nginx and codebeltnet/docfx:2, with separate API member pages, the ms-style template, and a repository-specific sitemap,
- Consolidated the full test, benchmark, and XML documentation guidance from .github/copilot-instructions.md into AGENTS.md with explicit path scopes, and updated guidance references.

### Removed

- Removed the direct "Microsoft.Testing.Extensions.CodeCoverage" test dependency in favor of "Codebelt.Coverlet.MTP".

## [10.0.12] - 2026-09-13

This is a patch release focused on test infrastructure modernization and dependency upgrades. The primary changes modernize the xunit test framework and code coverage tooling while updating all supporting dependencies to their latest stable versions.

### Added

- Global configuration for Microsoft.Testing.Platform as the default test runner via new `global.json` file.

### Changed

- Upgraded xunit framework from v3.2.2 to v4.0.0 (xunit.v3, xunit.v3.runner.console, and xunit.runner.visualstudio),
- Replaced coverlet code coverage (v10) with Microsoft.Testing.Extensions.CodeCoverage (18.11.2),
- Upgraded Codebelt.Extensions.Xunit from 11.2.1 to 12.0.1,
- Upgraded Codebelt.Extensions.YamlDotNet from 10.1.6 to 10.1.8,
- Upgraded Microsoft.NET.Test.Sdk from 18.9.0 to 18.10.0,
- Upgraded MinVer from 7.0.0 to 8.0.0,
- Updated contributing guidelines with repository-specific Codebelt standards and current development workflows.

### Removed

- Removed `coverlet.collector` and `coverlet.msbuild` from test project dependencies.

## [10.0.11] - 2026-08-16

This is a patch release that focuses on dependency upgrades, test environment consolidation, and repository configuration standardization.

### Added

- Repository-wide code formatting and encoding standardization via `.editorconfig`,
- Git line-ending handling and binary file behavior configuration via `.gitattributes`.

### Changed

- Consolidated Docker test runner environments from separate `net9` and `net10` images into unified `codebeltnet/ubuntu-testrunner:8-9-10-11` image for multi-version .NET support,
- Upgraded Codebelt.Extensions.Xunit from 11.1.2 to 11.2.1,
- Upgraded Microsoft.NET.Test.Sdk from 18.8.1 to 18.9.0.

## [10.0.10] - 2026-07-24

This is a patch release that focuses on dependency upgrades and build tooling improvements to strengthen code quality enforcement.

### Changed

- Upgraded Microsoft.NET.Test.Sdk from 18.7.0 to 18.8.1 to pick up latest test framework improvements and tooling enhancements,
- Upgraded Codebelt.Extensions.Xunit from 11.1.1 to 11.1.2,
- Upgraded Codebelt.Extensions.YamlDotNet from 10.1.5 to 10.1.6,
- Enabled .NET code analyzers with latest analysis level, configured recommended analysis mode, and enforced code style in the build process,
- Updated DocFX nginx base image from 1.31.2 to 1.31 for more efficient image layering while maintaining Alpine Linux base.

## [10.0.9] - 2026-07-01

This is a patch release focused on API documentation improvements, CI/tooling enhancements, and maintenance updates to build and test dependencies.

### Added

- Comprehensive type documentation for `CultureInfoExtensions` with realistic, copy-paste-ready examples showing how to adapt a culture for NLS-style formatting,
- DocFX documentation maintenance guidelines in `AGENTS.md` establishing standards for API documentation, namespace pages, type examples, availability notes, and verification procedures.

### Changed

- Enhanced namespace overview with clearer purpose statement and use-case guidance for when to use culture NLS adaptation,
- Updated nginx Docker image from 1.31.0 to 1.31.2,
- Upgraded Microsoft.NET.Test.SDK from 18.6.0 to 18.7.0,
- Configured DocFX to properly exclude namespace and type overwrite files from conceptual content to prevent duplication and incorrect rendering.

### Fixed

- CI deployment job condition now explicitly validates all required jobs succeeded before proceeding, preventing skipped optional jobs from allowing deployment to proceed.

## [10.0.8] - 2026-06-06

This is a service update that focuses on package dependencies.

## [10.0.7] - 2026-05-23

This is a service update that focuses on package dependencies.

## [10.0.6] - 2026-04-18

This is a service update that focuses on package dependencies.

## [10.0.5] - 2026-03-28

This is a patch release that focuses on dependency upgrades across all supported target frameworks, tooling maintenance, and minor workflow refinements.

### Changed

- Upgraded `Codebelt.Extensions.Xunit` from 11.0.7 to 11.0.8,
- Upgraded `Codebelt.Extensions.YamlDotNet` from 10.1.0 to 10.1.1,
- Upgraded `coverlet.collector` and `coverlet.msbuild` to 8.0.1,
- Upgraded `xunit.v3` and `xunit.v3.runner.console` to 3.2.2,
- Upgraded `xunit.runner.visualstudio` to 3.1.5,
- Upgraded docfx Docker image from 2.78.4 to 2.78.5,
- Added `carter` repository mapping in the NuGet bump script,
- Fixed trailing-whitespace in service-update workflow entry template.

## [10.0.4] - 2026-02-28

This is a service update that focuses on package dependencies.

## [10.0.3] - 2026-02-20

This is a service update that focuses on package dependencies.

### Fixed

- Added embedded resources for these missed cultures: `bgc-deva-in`, `bho-deva-in`, `cv-cyrl-ru`, `en-mv`, `hi-latn-in`, `kgp-latn-br`, `oc-es`, `raj-deva-in`, `sc-latn-it`, `yrl-latn-br`, `yrl-latn-co` and `yrl-latn-ve`

## [10.0.2] - 2026-02-15

This is a service update that focuses on package dependencies.

## [10.0.1] - 2026-01-22

This is a service update that focuses on package dependencies.

## [10.0.0] - 2025-11-13

This is a major release that focuses on adapting the latest `.NET 10` release (LTS) in exchange for current `.NET 8` (LTS).

> To ensure access to current features, improvements, and security updates, and to keep the codebase clean and easy to maintain, we target only the latest long-term (LTS), short-term (STS) and (where applicable) cross-platform .NET versions.

## [9.0.8] - 2025-10-20

This is a service update that focuses on package dependencies.

## [9.0.7] - 2025-09-15

This is a service update that focuses on package dependencies.

## [9.0.6] - 2025-08-19

This is a service update that focuses on package dependencies.

## [9.0.5] - 2025-07-11

This is a service update that focuses on package dependencies.

## [9.0.4] - 2025-06-15

This is a service update that focuses on package dependencies.

## [9.0.3] - 2025-05-25

This is a service update that focuses on package dependencies.

## [9.0.2] - 2025-04-16

This is a service update that focuses on package dependencies.

## [9.0.1] - 2025-01-29

This is a service update that primarily focuses on package dependencies and minor improvements.

## [8.4.0] - 2024-09-28

### Changed

- CultureInfoExtensions class in the Codebelt.Extensions.Globalization namespace to use Codebelt.Extensions.YamlDotNet assembly instead of YAML support from Cuemon.Extensions.YamlDotNet assembly

## [8.3.0] - 2024-04-09

### Changed

- CultureInfoExtensions class in the Codebelt.Extensions.Globalization namespace to use Cuemon.Extensions.YamlDotNet assembly instead of legacy YAML support in Cuemon.Core assembly
- CultureInfoSurrogate class in the Codebelt.Extensions.Globalization namespace to use Cuemon.Extensions.YamlDotNet assembly instead of legacy YAML support in Cuemon.Core assembly
- tooling/gse to use Cuemon.Extensions.YamlDotNet assembly instead of legacy YAML support in Cuemon.Core assembly 

## [8.0.0] - 2023-11-14

### Added

- Tool for extracting NLS surrogates `tooling/gse` (Globalization Surrogates Extractor); this was done to mitigate the original design decision that was most [unfortunate](https://github.com/gimlichael/Cuemon/commit/71ff4f9ecb95897170aab1e6ba894c320ae095bd)

### Fixed

- National Language Support (NLS) surrogates was updated in the Codebelt.Extensions.Globalization assembly

## [7.0.0] 2022-11-09

### Added

- CultureInfoExtensions class in the Codebelt.Extensions.Globalization namespace that consist of extension methods for the CultureInfo class: UseNationalLanguageSupport

[11.0.1]: https://github.com/codebeltnet/globalization/compare/v11.0.0...v11.0.1
[11.0.0]: https://github.com/codebeltnet/globalization/compare/v10.0.13...v11.0.0
[10.0.13]: https://github.com/codebeltnet/globalization/compare/v10.0.12...v10.0.13
[10.0.12]: https://github.com/codebeltnet/globalization/compare/v10.0.11...v10.0.12
[10.0.11]: https://github.com/codebeltnet/globalization/compare/v10.0.10...v10.0.11
[10.0.10]: https://github.com/codebeltnet/globalization/compare/v10.0.9...v10.0.10
[10.0.9]: https://github.com/codebeltnet/globalization/compare/v10.0.8...v10.0.9
[10.0.8]: https://github.com/codebeltnet/globalization/compare/v10.0.7...v10.0.8
[10.0.7]: https://github.com/codebeltnet/globalization/compare/v10.0.6...v10.0.7
[10.0.6]: https://github.com/codebeltnet/globalization/compare/v10.0.5...v10.0.6
[10.0.5]: https://github.com/codebeltnet/globalization/compare/v10.0.4...v10.0.5
[10.0.4]: https://github.com/codebeltnet/globalization/compare/v10.0.3...v10.0.4
[10.0.3]: https://github.com/codebeltnet/globalization/compare/v10.0.2...v10.0.3
[10.0.2]: https://github.com/codebeltnet/globalization/compare/v10.0.1...v10.0.2
[10.0.1]: https://github.com/codebeltnet/globalization/compare/v10.0.0...v10.0.1
[10.0.0]: https://github.com/codebeltnet/globalization/compare/v9.0.8...v10.0.0
[9.0.8]: https://github.com/codebeltnet/globalization/compare/v9.0.7...v9.0.8
[9.0.7]: https://github.com/codebeltnet/globalization/compare/v9.0.6...v9.0.7
[9.0.6]: https://github.com/codebeltnet/globalization/compare/v9.0.5...v9.0.6
[9.0.5]: https://github.com/codebeltnet/globalization/compare/v9.0.4...v9.0.5
[9.0.4]: https://github.com/codebeltnet/globalization/compare/v9.0.3...v9.0.4
[9.0.3]: https://github.com/codebeltnet/globalization/compare/v9.0.2...v9.0.3
[9.0.2]: https://github.com/codebeltnet/globalization/compare/v9.0.1...v9.0.2
[9.0.1]: https://github.com/codebeltnet/globalization/compare/v8.4.0...v9.0.1
[8.4.0]: https://github.com/codebeltnet/globalization/compare/v8.3.0...v8.4.0
[8.3.0]: https://github.com/codebeltnet/globalization/compare/v8.0.0...v8.3.0
[8.0.0]: https://github.com/codebeltnet/globalization/compare/v7.0.0...v8.0.0
[7.0.0]: https://github.com/codebeltnet/globalization/releases/tag/v7.0.0
