# Repository CI/CD Introduction

This repository uses several tools to scan code, commits and dependencies. These are primarily driven through the use of PR checks and deployment runs using GitHub actions.

The aim is to use free and open source tools wherever possible to detect bugs, vulnerabilities and codesmells as early as possible before any changes are merged to main. [Dependabot](https://github.com/dependabot) is used to automatically manage dependencies via Pull Requests, so version bumps are not necessary unless you have an opinion on the matter of course.

If you wish to contribute, please read the `contributing.md` file in the repository for details on what tooling you will need to make sure your Pull Request will merge successfully.

# Checking Pull Requests

Pull Requests are checked automatically when they are raised, the comment action must show 0 vulnerabilities to be acceptable for merge.

>[!TIP]
> Run the tooling locally on your changes first, for a faster feedback loop than Pull Requests give you.

> [!CAUTION]
> A Pull Request with an unfixed vulnerability of medium severity or higher will be blocked from merging, unless fixed or justified to a `CODEOWNER`.

# Tooling

This is a list of tooling used by this repository:

| Capability                      | Tools                                                                                                                                             |
| ----------                      | -------                                                                                                                                           |
| File linting                    | [Super Linter](https://github.com/super-linter/super-linter)                                                                                                         |
| Commit Standardisation          | [Conventional Commits](https://github.com/webiny/action-conventional-commits) |
| Code Bugs                       | [CodeQL](https://codeql.github.com/) [semgrep](https://semgrep.dev/)                                                                              |                                                                             |
| Container Vulnerabilities       | [Grype](https://github.com/anchore/grype/) [Scout](https://docs.docker.com/scout/) [Trivy](https://trivy.dev/latest/docs/target/container_image/) |
| Static Asset Deployment         | [Custom S3/CLI R2 Action](https://github.com/jackseceng/LinkShort/blob/main/.github/workflows/r2-upload.yml) |
| Versioning                      | [Semver](https://semver.org/) via [Tag action by anothrNick](https://github.com/anothrNick/github-tag-action) |

# Deployment

As part of the security checks run on PRs and merges to the main branch, this repository is configured to build and push a docker image to a repository on Dockerhub (set with the environment variables in the GitHub Action runners). From there, it is recommended that you use webhooks on Dockerhub to trigger builds on your runtime environment.

## Demonstration app

>[!TIP]
> This is just an example of how to host the container image built by this repository, other runtime environments are available.

[cubel.ink](https://cubel.ink) is a demonstration app deployed from this repository. The GitHub Actions in repository that build and push images to Dockerhub, uses webhooks to trigger a build with [Google Cloud Build](https://cloud.google.com/build) and deploy to [Google Cloud Run](https://cloud.run) 

```mermaid
sequenceDiagram
    participant Main branch
    participant GitHub Action
    participant Dockerhub
    participant Cloud Build
    participant Cloud Run
    Main branch->>GitHub Action: Runs build as part of pipeline
    GitHub Action->>Dockerhub: Pushes built image
    Dockerhub->>Dockerhub: Update latest image
    Dockerhub->>Cloud Build: Send webhook request
    Cloud Build->>Cloud Run: Deploy image to runtime
```