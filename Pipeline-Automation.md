## Repository CI/CD Introduction

This repository uses several tools to scan code, commits and dependencies. These are primarily driven through the use of PR checks and deployment runs using GitHub actions.

The aim is to use free and open source tools wherever possible to detect bugs, vulnerabilities and codesmells as early as possible before any changes are merged to main.

If you wish to contribute, please read the `contributing.md` file in the repository for details on what tooling you will need to make sure your PRs will merge successfully.

## Tooling

This is a list of tooling used by this repository to find vulnerabilities & bugs.
- PR checks are not currently set to fail if a vulnerability is found, please review your PR scans before requesting a review.
- Unfixed vulnerabilities of medium severity or higher must be justified to a PR reviewer before merging


| Capability                      | Tool                                                                                                                                              |
| ----------                      | -------                                                                                                                                           |
| Automated dependency updates    | [Renovate](https://www.mend.io/renovate/)                                                                                                         |
| Code Bugs                       | [CodeQL](https://codeql.github.com/) [semgrep](https://semgrep.dev/)                                                                              |
| Dependency Vulnerabilities      | [Snyk](https://snyk.io/product/open-source-security-management/)                                                                                  |
| Container Vulnerabiltiies       | [Grype](https://github.com/anchore/grype/) [Scout](https://docs.docker.com/scout/) [Trivy](https://trivy.dev/latest/docs/target/container_image/) |
