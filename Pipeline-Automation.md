## Repository CI/CD Introduction

This repository uses several tools to scan code, commits and dependencies. These are primarily driven through the use of PR checks and deployment runs using GitHub actions.

The aim is to use free and open source tools wherever possible to detect bugs, vulnerabilities and codesmells as early as possible before any changes are merged to main. [Dependabot](https://github.com/dependabot) is used to automatically manage dependencies via Pull Requests, so version bumps are not necessary unless you have an opinion on the matter of course.

If you wish to contribute, please read the `contributing.md` file in the repository for details on what tooling you will need to make sure your Pull Request will merge successfully.

## Checking Pull Requests

Pull Requests are checked automatically when they are raised, the comment action must show 0 vulnerabilities to be acceptable for merge.

>[!TIP]
> Run the tooling locally on your changes first, for a faster feedback loop than Pull Requests give you.

> [!CAUTION]
> A Pull Request with an unfixed vulnerability of medium severity or higher will be blocked from merging, unless fixed or justified to a `CODEOWNER`.

## Tooling

This is a list of tooling used by this repository:

| Capability                      | Tools                                                                                                                                             |
| ----------                      | -------                                                                                                                                           |
| File linting                    | [Super Linter](https://github.com/super-linter/super-linter)                                                                                                         |
| Commit Standardisation          | [Conventional Commits](https://github.com/webiny/action-conventional-commits) |
| Code Bugs                       | [CodeQL](https://codeql.github.com/) [semgrep](https://semgrep.dev/)                                                                              |                                                                             |
| Container Vulnerabilities       | [Grype](https://github.com/anchore/grype/) [Scout](https://docs.docker.com/scout/) [Trivy](https://trivy.dev/latest/docs/target/container_image/) |
| Static Asset Deployment         | [Custom S3/CLI R2 Action](https://github.com/jackseceng/LinkShort/blob/main/.github/workflows/r2-upload.yml) |
| Container Deployment            | [Google Cloud Build](https://cloud.google.com/build) |
| Versioning                      | [Semver](https://semver.org/) via [Tag action by anothrNick](https://github.com/anothrNick/github-tag-action) |
