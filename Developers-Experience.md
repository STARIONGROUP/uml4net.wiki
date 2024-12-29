We welcome contributions to the uml4net Codebase, Please read the [Contribution](https://github.com/STARIONGROUP/uml4net/blob/development/.github/CONTRIBUTING.md) Guidelines. These explain how to make a Pull Request and the style Guidelines.

## Tickets, Documentation and Code Review

GitHub is used as source repository, for ticketing to report [issues](https://github.com/STARIONGROUP/uml4net/issues), to plan work in sprints and to perform Code Reviews using GitHub PR's.

## IDE

The core development team of the ECoreNetto makes use of **Visual Studio 2022**, the community edition can be downloaded [here](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=17). We make use of [Jetbrains Resharper Ultimate](https://www.jetbrains.com/dotnet/) to make our developer lives easier.
The solution contains a .DotSettings file that contains the core developer team's preferred Resharper code styles and formats.

In order to get started with uml4net development, [download VS2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=17) and open the .sln file to load all the projects.

## Continuous Integration

[GitHub actions](https://github.com/STARIONGROUP/uml4net/actions) are used to perform Continuous Integration:
  - CodeQL: semantic code analysis to find security vulnerabilities.
  - Build & Test & SonarQube: build, unit test/coverage, [SonarQube Quality analysis](https://sonarcloud.io/project/overview?id=STARIONGROUP_uml4net)
  - nuget package references check: checks for vulnerabilities in dependencies

## SonarQube Status:

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=coverage)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_EcoreNetto)