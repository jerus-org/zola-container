# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**zola-container** builds the container image that `zola-orb` runs its jobs in:
the `zola` static-site generator, built from source, on a Rust slim base image.
It is published to Docker Hub as `jerusdp/ci-zola`, tagged with the zola
version. It has no Rust crate of its own.

## Architecture

- `Dockerfile`: three stages. `binaries` builds `zola` from the tag named by
  `ZOLA_VERSION`; `final` is the runtime image with the tools jobs need and a
  non-root `circleci` user; `test` runs `test.sh` against `final`. The base
  image is pinned by digest and `ZOLA_VERSION` carries a Renovate comment, so
  Renovate bumps both.
- `Makefile`: `build`, `build-binaries`, `build-test`, `test`, `debug` and
  `publish` targets; `ZOLA_VERSION`, `REPO` and `TAG` can be overridden.
- `test.sh`: prints the zola version and the installed binaries; `set -e` makes
  a failing command fail the test.
- `.hadolint.yaml`: lint configuration for the Dockerfile.
- `.circleci/`: `config.yml` (pull-request validation), `release.yml`
  (manually triggered release and image publishing) and `update_prlog.yml`.
- `sonar-project.properties`, `renovate.json`: analysis and dependency updates.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- Generated, never edit by hand: `PRLOG.md` (pcu).

## Development commands

```bash
make test        # build the test stage and run test.sh against it
make build       # build the final image, tagged with ZOLA_VERSION
```

CI runs the same build and test through the `test` job, and `docker/hadolint`
lints the Dockerfile with rule DL3066 ignored. A container engine is needed for
both.

## Repository-specific rules

- No Rust code: the Rust red/green and MSRV rules do not apply, but a change to
  the Dockerfile still needs `make test` to pass.
- The image is the executor `zola-orb` runs in, so a change here reaches every
  site pipeline that uses it. Test it before merging and never weaken `test.sh`
  to get a build through.
- `ZOLA_VERSION` appears in the `Dockerfile` and as the `Makefile` default. The
  Dockerfile sets it with `ENV`, not `ARG`, so its line decides which zola is
  built and the Makefile's `--build-arg` has no effect; the Makefile default
  only names the tag. Keep them equal; Renovate updates the Dockerfile line.
- Docker Hub credentials come from the `docker` CircleCI context. Never print or
  log them.
- Releases are workspace tags `v<VERSION>`, derived by nextsv from the
  Conventional Commits; never hand-edit versions. The image tag is the zola
  version, not the workspace version.
- Run `/code-review` once per PR, on the final diff, before the commit. Report
  the findings and stop. Docs-only PRs skip it.
- File a follow-up as an issue as soon as it is found, labelled `investigate`,
  with the evidence, why it was deferred, the options and a recommendation.
- Conventional Commits, subject under 50 characters, `git commit -s`, GPG-signed.
  Commits made with Claude Code carry the `Generated-by` and `Claude-Session`
  trailers described in the shared rules. Never write the literal CI-skip token
  in a commit or PR message.

## CI/CD

CircleCI on `jerus-org/circleci-toolkit` (pinned in the `orbs:` block of each
file, bumped by Renovate).

- Pull requests (`config.yml`): commit-signature verification (reads
  `pcu.toml` from `main`), the toolkit
  `security` job, hadolint, and the `test` job that builds and runs the test
  stage; hadolint and `test` are skipped on `main`.
- Release (`release.yml`, triggered manually): `calculate-versions` works out
  the workspace version and whether `jerusdp/ci-zola:<ZOLA_VERSION>` already
  exists, an approval gate follows, then `toolkit/release_prlog` (the workspace
  tag and `PRLOG.md`) and `docker/publish`, which is skipped when the image
  exists.
- `update_prlog.yml` refreshes `PRLOG.md` after a merge to `main`.
