# Design: sync all images with upstream Bitnami (December 2026)

## Intent

Routine catch-up, same as November: bring every image to the newest release
upstream has published. Upstream `main` has had no release for these images
since 2026-12-02, so the source is the newest `automated/*` release branch
per image (each one commit on top of `main` at `045ca5c5e1`).

## Target versions

| Image | Upstream branch (commit) | Directory | Now | After |
|---|---|---|---|---|
| redis | `automated/redis-8.10.5-debian-12-r2` (`66f93a4c7625`) | `bitnami/redis/8.10/debian-12` | 8.10.3-r1 | 8.10.5-r2 |
| redis-cluster | `automated/redis-cluster-8.10.5-debian-12-r2` (`7b4b0235973f`) | `bitnami/redis-cluster/8.10/debian-12` | 8.10.3-r1 | 8.10.5-r2 |
| redis-sentinel | `automated/redis-sentinel-8.10.5-debian-12-r2` (`02eb33fce3a0`) | `bitnami/redis-sentinel/8.10/debian-12` | 8.10.3-r1 | 8.10.5-r2 |
| rabbitmq | `automated/rabbitmq-4.3.9-debian-12-r1` (`d75865c97230`) | `bitnami/rabbitmq/4.3/debian-12` | 4.3.7-r4 | 4.3.9-r1 |
| os-shell | `automated/os-shell-12-debian-12-r88` (`35347c912767`) | `bitnami/os-shell/12/debian-12` | 12-r84 | 12-r88 |

Bundled components: `wait-for-port` → 1.0.11-8, `yq` → 4.55.1-0,
`scuttle` → 1.1.19-0, `render-template` → 1.0.10-8, `ini-file` → 1.4.10-9.
All 16 new tarballs returned HTTP 200 from
`downloads.bitnami.com/files/stacksmith` on 2026-12-17.

## Goals / non-goals / anti-goals

- Goal: each `current/debian-12/Dockerfile` and checksum directory matches
  its upstream branch exactly; all five workflows green on the PR.
- Non-goals: no workflow, tag scheme, `version.sh`, compose, README or
  script changes (upstream READMEs, compose files and rabbitmq config are
  unchanged since the November pin; all scripts already match byte for byte).
- Anti-goals: RabbitMQ leaving 4.3; hand-typed versions or checksums;
  pushing images by hand.

## Approaches

- **A. Copy from upstream branches, one PR (chosen).** Mechanical, nothing
  typed by hand, matches November.
- B. One PR per image: more review overhead for no gain.
- C. Reusable sync script: still deferred.

Risk noted: the branches are unmerged upstream release PRs; if upstream
re-cuts one, a follow-up sync catches it.

## The change

On branch `sync-upstream-2026-12`, per image: replace the Dockerfile with
upstream's and replace the contents of `prebuildfs/opt/bitnami/checksums/`
with upstream's.

## Verification

- `diff -rq` vs the upstream tree shows only local-only differences
  (`version.sh`; `docker-compose.yml` for redis/redis-cluster/rabbitmq).
- `version.sh` yields the "After" versions.
- Local amd64 build + each workflow's smoke-test commands.
- PR workflow runs green. Merging is the owner's call.
