# Bitnami Upstream Sync (December 2026) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring all five images to the newest upstream Bitnami release (taken from upstream's `automated/*` release branches) by copying upstream's Dockerfiles and checksum files, ending with one open PR whose five workflow runs are green.

**Architecture:** No code is written. Each image's `Dockerfile` and `prebuildfs/opt/bitnami/checksums/` are replaced with the files from a pinned upstream commit (one per image); a `diff -rq` against the same trees proves the result. Local amd64 builds run each workflow's own smoke-test script; CI covers arm64 on the PR.

**Tech Stack:** git (`git archive` from the local `../bitnami-containers` clone), `diff`, Docker, `yq`, `gh`, GitHub Actions (existing workflows, unchanged).

**Spec:** `docs/superpowers/specs/2026-12-17-bitnami-upstream-sync-design.md`

## Global Constraints

- **Upstream pins** (in `/home/mindw/work/bitnami-containers`, remote `upstream`):
  - `os-shell` → `bitnami/os-shell/12/debian-12` @ `35347c9127670d9244c2c3520219f8d54cb9c6e7`
  - `rabbitmq` → `bitnami/rabbitmq/4.3/debian-12` @ `d75865c9723064a392b8c0235820d4c76cb16417`
  - `redis` → `bitnami/redis/8.10/debian-12` @ `66f93a4c762541829aecc94a082c9c2739f7474a`
  - `redis-cluster` → `bitnami/redis-cluster/8.10/debian-12` @ `7b4b0235973f36d6a2b3687d1e03fbd54136c02e`
  - `redis-sentinel` → `bitnami/redis-sentinel/8.10/debian-12` @ `02eb33fce3a0901d06a44566c20868df054e2038`
- **Target versions:** redis, redis-cluster, redis-sentinel `8.10.5-r2`; rabbitmq `4.3.9-r1`; os-shell `12-r88`.
- **RabbitMQ stays on the 4.3 line.**
- **No hand-typed version string or checksum.** Dockerfiles and checksum files are copied whole, never edited.
- **Files that may change:** the five `images/<image>/current/debian-12/Dockerfile`, the files under the five `.../prebuildfs/opt/bitnami/checksums/` directories, and this plan plus the spec under `docs/superpowers/`. Nothing else.
- **`version.sh` must be `source`d, never executed.**
- **Branch:** `sync-upstream-2026-12` (already created off `main`; spec committed). Never commit to `main`.
- **Staging:** never repo-wide `git add -A` / `git add .`; stage the paths each task names.
- **No images are pushed by hand. Merging is the owner's call, never the agent's.**
- **`$U`** = `/tmp/claude-1000/s/880301968247/scratchpad/sync-2026-12` (outside the repo). Set it at the top of each command block.

## Review Focus

1. **arm64 is never built locally.** Expect the PR's build step (amd64 + arm64, no push) to succeed in all five workflows. Pinned in Task 3, Step 3.
2. **Wrong upstream commit copied.** Expect each extracted tree to come from its pinned commit exactly. Pinned in Task 1, Step 1.
3. **An old checksum file left behind.** The build still passes but the directory no longer matches upstream. Pinned by `diff -rq` in Task 1, Step 4.
4. **A file outside the allowed list changed.** Pinned in Task 1, Step 5 and Task 3, Step 1.
5. **Moving tags resolve wrongly.** Expect lines `8.10` and `4.3` from `version.sh`. Pinned in Task 1, Step 4.

---

### Task 1: Sync Dockerfiles and checksums from pinned upstream

**Files:**
- Modify: `images/{os-shell,rabbitmq,redis,redis-cluster,redis-sentinel}/current/debian-12/Dockerfile`
- Replace contents: `images/{os-shell,rabbitmq,redis,redis-cluster,redis-sentinel}/current/debian-12/prebuildfs/opt/bitnami/checksums/`
- Add: `docs/superpowers/plans/2026-12-17-bitnami-upstream-sync.md`

**Interfaces:**
- Produces: `$U/<image>/bitnami/<image>/<line>/debian-12` upstream trees, reused in Task 2 only as reference.

- [ ] **Step 1: Extract the pinned upstream trees**

```bash
U=/tmp/claude-1000/s/880301968247/scratchpad/sync-2026-12; rm -rf "$U"; mkdir -p "$U"
for t in os-shell:12:35347c9127670d9244c2c3520219f8d54cb9c6e7 rabbitmq:4.3:d75865c9723064a392b8c0235820d4c76cb16417 redis:8.10:66f93a4c762541829aecc94a082c9c2739f7474a redis-cluster:8.10:7b4b0235973f36d6a2b3687d1e03fbd54136c02e redis-sentinel:8.10:02eb33fce3a0901d06a44566c20868df054e2038; do
  IFS=: read n l c <<<"$t"; mkdir -p "$U/$n"
  git -C /home/mindw/work/bitnami-containers archive "$c" "bitnami/$n/$l/debian-12" | tar -x -C "$U/$n"
  git -C /home/mindw/work/bitnami-containers log -1 --format="$n %H %s" "$c"
done
```

Expected: five lines, each commit hash matching Global Constraints and its subject naming the target release (e.g. `[bitnami/redis] Release 8.10.5-debian-12-r2`).

- [ ] **Step 2: Run the check and watch it fail**

The check (reused in Step 4):

```bash
U=/tmp/claude-1000/s/880301968247/scratchpad/sync-2026-12
for pair in os-shell:12 rabbitmq:4.3 redis:8.10 redis-cluster:8.10 redis-sentinel:8.10; do
  n=${pair%%:*}; l=${pair##*:}
  echo "== $n"
  diff -rq "images/$n/current/debian-12" "$U/$n/bitnami/$n/$l/debian-12" | sed "s#$U/##"
  ( source "images/$n/current/debian-12/version.sh"; env | grep -E '_VERSION=v' )
done
( source images/redis/current/debian-12/version.sh;    echo "redis line: ${REDIS_APP_VERSION%.*}" )
( source images/rabbitmq/current/debian-12/version.sh; echo "rabbitmq line: ${RABBITMQ_APP_VERSION%.*}" )
ls images/*/current/debian-12/prebuildfs/opt/bitnami/checksums | grep -c 'sha256$'
```

Expected now: every image reports `Dockerfile ... differ` and `Only in ... checksums` lines; versions are the old ones (`v8.10.3-debian-12-r1`, `v4.3.7-debian-12-r4`, `v12-debian-12-r84`).

- [ ] **Step 3: Copy the Dockerfile and checksums for each image**

For each image `$n` with line `$l`: copy `$U/$n/bitnami/$n/$l/debian-12/Dockerfile` over `images/$n/current/debian-12/Dockerfile`; delete every file in `images/$n/current/debian-12/prebuildfs/opt/bitnami/checksums/`; copy every file from the upstream `checksums/` into it. Copy nothing else (not upstream's `docker-compose.yml`).

- [ ] **Step 4: Run the check and watch it pass**

Run the Step 2 block again. Expected, and nothing more:

```
== os-shell
Only in images/os-shell/current/debian-12: version.sh
OS_SHELL_VERSION=v12-debian-12-r88
== rabbitmq
Only in rabbitmq/bitnami/rabbitmq/4.3/debian-12: docker-compose.yml
Only in images/rabbitmq/current/debian-12: version.sh
RABBITMQ_VERSION=v4.3.9-debian-12-r1
== redis
Files images/redis/current/debian-12/docker-compose.yml and redis/bitnami/redis/8.10/debian-12/docker-compose.yml differ
Only in images/redis/current/debian-12: version.sh
REDIS_VERSION=v8.10.5-debian-12-r2
== redis-cluster
Files images/redis-cluster/current/debian-12/docker-compose.yml and redis-cluster/bitnami/redis-cluster/8.10/debian-12/docker-compose.yml differ
Only in images/redis-cluster/current/debian-12: version.sh
REDIS_CLUSTER_VERSION=v8.10.5-debian-12-r2
== redis-sentinel
Only in images/redis-sentinel/current/debian-12: version.sh
REDIS_SENTINEL_VERSION=v8.10.5-debian-12-r2
redis line: 8.10
rabbitmq line: 4.3
24
```

(24 checksum files: 22 replaced plus rabbitmq's two unchanged Erlang 27.3.4-3 checksums. Variable names in `version.sh` output may differ slightly from those shown; the version values must match.)

- [ ] **Step 5: Confirm no stray file changed**

```bash
git status --short | grep -vE 'Dockerfile$|/checksums/'
```

Expected: only `?? .claude/` and `?? docs/superpowers/plans/2026-12-17-bitnami-upstream-sync.md`.

- [ ] **Step 6: Commit**

```bash
git add docs/superpowers/plans/2026-12-17-bitnami-upstream-sync.md images/*/current/debian-12/Dockerfile
git add -A images/*/current/debian-12/prebuildfs/opt/bitnami/checksums
git commit -m "Sync all images with upstream Bitnami (redis 8.10.5, rabbitmq 4.3.9, os-shell r88)"
```

(`git add -A <path>` is scoped to the checksum directories so deletions are staged.)

---

### Task 2: Local amd64 build and smoke test

**Files:** none changed.

- [ ] **Step 1: Build each image for amd64**

```bash
for n in os-shell rabbitmq redis redis-cluster redis-sentinel; do
  docker build --platform linux/amd64 -t "$n-smoke-test:local" "images/$n/current/debian-12" || echo "BUILD FAILED: $n"
done
```

Expected: five successful builds, every `sha256sum -c` reporting `OK`, no `BUILD FAILED`. A checksum or download failure means Task 1's copy is wrong or a tarball is gone: stop and report; never edit a checksum.

- [ ] **Step 2: Run each workflow's own smoke-test script**

```bash
for n in os-shell rabbitmq redis redis-cluster redis-sentinel; do
  echo "== $n"
  yq '.jobs.build.steps[] | select(.name == "Smoke test") | .run' ".github/workflows/$n.yml" | bash -e || echo "FAILED: $n"
done
```

Expected: `yq` version output for os-shell, then `RabbitMQ responded to ping`, `Redis responded to ping`, `Redis Cluster responded to ping`, `Redis Sentinel responded to ping`, and no `FAILED` line.

- [ ] **Step 3: Confirm the binaries are the new versions**

```bash
docker run --rm os-shell-smoke-test:local yq --version
for n in redis redis-cluster redis-sentinel; do docker run --rm --entrypoint redis-cli "$n-smoke-test:local" --version; done
docker run --rm --entrypoint bash rabbitmq-smoke-test:local -c 'ls /opt/bitnami/rabbitmq/plugins | grep -E "^rabbit-[0-9]"'
```

Expected: `yq` reports `4.55.1`; each `redis-cli` reports `8.10.5`; rabbitmq lists `rabbit-4.3.9`.

- [ ] **Step 4: Clean up**

Remove the five `*-smoke-test:local` images; `docker ps -a --filter name=-smoke` lists no containers.

---

### Task 3: Push, open the PR, confirm CI

**Files:** none changed.

- [ ] **Step 1: Confirm the branch contains only allowed files**

```bash
git status --short
git diff --name-only main...HEAD | grep -vE '^images/[a-z-]+/current/debian-12/(Dockerfile|prebuildfs/opt/bitnami/checksums/[^/]+\.sha256)$|^docs/superpowers/(specs|plans)/2026-12-17-'
```

Expected: `git status` shows only `?? .claude/`; the second command prints nothing.

- [ ] **Step 2: Push and open the PR**

```bash
git push -u origin sync-upstream-2026-12
gh pr create --base main --title "Sync all images with upstream Bitnami (December 2026)" --body-file <file>
```

The body gives the before/after table from the spec, says the Dockerfiles and checksums are copied unmodified from the five pinned `bitnami/containers` release-branch commits (unmerged upstream release PRs, since upstream `main` stalled on 2026-12-02), and that merging republishes `:latest`, `:v8.10` and `:v4.3`.

- [ ] **Step 3: Watch the five workflow runs**

```bash
gh pr checks --watch
```

Expected: five checks (`os-shell`, `rabbitmq`, `redis`, `redis-cluster`, `redis-sentinel`) passing; each run's build step (amd64 + arm64) succeeded and the GHCR login was skipped. On failure, read `gh run view <id> --log-failed` and report; do not retry blindly.

- [ ] **Step 4: Hand over**

Report the PR URL and the five run results. Do not merge.
