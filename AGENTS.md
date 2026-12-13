# Instructions for AI agents

This repository holds the parent POM of the B3DGS Java projects, published to Maven Central. Read
[`README.md`](README.md) first: it describes what the parent gives and how a project inherits it.

## 0. Language

All repository content is English: code, comments, Javadoc, documentation, commit messages, pull requests, issues,
test data and messages. A request in another language is translated before anything is written.

## 1. Layout

| Path | What it is |
|---|---|
| `pom.xml` | the parent: versions as properties, dependency and plugin management, the profiles `sonar` and `sign` |
| `README.md` | what the parent gives, kept in step with `pom.xml` |
| `.github/workflows/ci-cd.yml` | build and Sonar analysis on a pull request and on `main`; deployment on `main` |

## 2. Prohibitions

- Nothing a single project needs alone: the parent holds what every project shares.
- Do not rename or remove a property, a profile or a plugin configuration without updating `README.md` and checking
  the projects that inherit it (LionEngine and its codecs): they resolve the snapshot, so a merge reaches them at once.
- Every plugin and dependency version is a fixed release in a property: no range, no snapshot, but the B3DGS projects
  under development together (`b3dgs-buildtools`, `radial-encapsulation-maven-plugin`), whose snapshot is resolved from
  the Sonatype Central snapshot repository until their release.
- Never commit secrets or signing keys, and never skip a check to make a build pass.

## 3. Versions

- Every push to `main` deploys the version of `pom.xml`: a `-SNAPSHOT` version goes to the Sonatype Central snapshot
  repository. Removing `-SNAPSHOT` publishes a release to Maven Central: only when the owner asks for it.
- Before updating a version, check that the release exists on Maven Central.

## 4. Checks before a commit

Run, and report each command with its result:

| Goal | Command |
|---|---|
| The parent builds and is installed locally | `mvn -B -q install` |
| A project still builds with it (after a version or configuration change) | in a checkout of `b3dgs/lionengine`: `mvn -B -pl lionengine-core -am verify` |

## 5. Commits and pull requests

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`, English,
  imperative. Types: `feat`, `fix`, `build`, `ci`, `docs`, `test`, `refactor`, `chore`. An incompatible change adds
  `!` and a `BREAKING CHANGE:` footer.
- One reviewable change per pull request. Pull requests target `main`.
- Merge: once every check of the pull request is green on its head commit, with no conflict and no review comment
  left open, squash-merge it without asking (owner decision of 2026-12-13), then check the run of `main` for the
  merge commit, which deploys the snapshot. Never merge with a red check, and never a pull request you did not open unless asked.

## 6. End of task

Report: the changes, the files added or changed, the commands run and their results, the known limitations, and
the questions left open. Never claim a check was run if it was not.
