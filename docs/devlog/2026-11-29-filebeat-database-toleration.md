---
title: Filebeat on the database-tainted node
requirement: Issue #61 — Filebeat skips the database-tainted node
status: implemented
last_updated: 2026-11-29
date: 2026-11-29
issue: "#61"
pr: "#62"
tier: T2
reconstructed: false
source: "Recorded during implementation"
metrics: { wall_time: "not recorded", usage: "not recorded", review_rounds: "not recorded", ci_failures: "not recorded" }
---

# Filebeat on the Database-Tainted Node

## Goal
Issue #61: after the ECK logging stack (#59, PR #60) was deployed on
kind-learn, Filebeat ran on 3 of 4 nodes. Make it run on the
database-dedicated node too, and make `validate-logging.sh` fail when a node
has no Filebeat Pod. The PR changes nothing in kind-learn; re-running
`deploy-logging.sh` is the owner's step.

## Baseline (read-only, 2026-11-29)
- kind-learn: 4 Ready nodes, Kubernetes v1.30.13. Taints:
  `learn-control-plane` `node-role.kubernetes.io/control-plane:NoSchedule`;
  `learn-worker3` `dedicated=database:NoSchedule` (label
  `workload-type=database`); `learn-worker` and `learn-worker2` none.
- `kubectl -n logging get beat filebeat`: `green`, `AVAILABLE 3`,
  `EXPECTED 3`. DaemonSet `filebeat-beat-filebeat` desired 3; Pods on
  `learn-control-plane`, `learn-worker`, `learn-worker2`. Its only toleration
  is `node-role.kubernetes.io/control-plane` `Exists` `NoSchedule`.
- Pods on `learn-worker3`: `data/minishop-postgres-1`, `-2` (CNPG),
  `data/redis-0`, kindnet, kube-proxy, node-exporter. The three data Pods
  tolerate the taint as `key: dedicated, operator: Equal, value: database,
  effect: NoSchedule`; the DaemonSets tolerate everything.
- The taint and the `workload-type` labels are cluster state only: neither
  `cluster/kind-config.yaml` nor any manifest in Git sets them (also noted in
  the 2026-11-08 ingress-ownership record).
- WSL `free -m`: 15869 MiB total, 9162 MiB available (the logging stack is
  now running on kind-learn).

## Problems and fixes
- **Filebeat had no Pod on `learn-worker3`, and everything reported green.**
  **Cause:** the DaemonSet controller leaves out a node whose `NoSchedule`
  taint the Pod template does not tolerate, so the desired count was 3.
  ECK's Beat health compares available Pods with that desired count
  (`AVAILABLE 3`, `EXPECTED 3` is green), and `validate-logging.sh` only
  checked the Beat health. The PR #60 throwaway test had no tainted node.
  **Fix:** an exact toleration in `manifests/40-logging/filebeat.yaml`
  (`dedicated`, `Equal`, `database`, `NoSchedule`), the same form the data
  Pods use. No blanket `operator: Exists`: Filebeat runs as root with
  hostPath mounts, so it should reach a new dedicated node only by a
  deliberate change.
- **The validator expected the wrong set of nodes.** Comparing
  `availableNodes` with the nodes whose taints Filebeat tolerates would give
  the DaemonSet's own desired count again (3), so it would have passed on
  kind-learn as it was. **Fix:** `validate-logging.sh` expects a Ready
  Filebeat Pod on every Ready node. It waits up to 60 s and also requires the
  Beat's `availableNodes` to reach that count. The PASS line shows
  `Filebeat green (N/N nodes)`. On failure it names each node as
  `NODE (no Filebeat Pod)` or `NODE (Filebeat Pod NAME not Ready)`. The
  validator checks the Beat's health first and the node coverage after it,
  so a NotReady node normally fails the Beat health check (its Filebeat Pod
  is no longer available) before the coverage loop runs. Only if the Beat
  is still green does the coverage loop skip the NotReady node with a note.
  A node that Filebeat should skip on purpose would need a change to the
  validator; kind-learn has none.
- **Offline guard.** `validate-logging-manifests.sh` requires Filebeat's
  tolerations to be exactly the control-plane toleration and
  `dedicated=database:NoSchedule` (Equal), and rejects a toleration without a
  key. The taint's key, value and effect are constants in
  `scripts/logging-lib.sh` (`LOGGING_DATABASE_TAINT_*`), shared with the
  throwaway test.

## Verification
- Seeded mutations of `filebeat.yaml`, run through
  `validate-logging-manifests.sh` on copies in a scratch directory: the
  unchanged copy passes. Each of these fails with a `FAIL: ... tolerations`
  line: database toleration removed; `operator: Exists` for `dedicated`;
  a blanket `- operator: Exists`; effect `NoExecute`; value `data`.
- Read-only against kind-learn (still on the old Filebeat; only
  `kubectl get` on nodes, Pods and the Beat): the new check, extracted
  verbatim from `validate-logging.sh` with a 10 s timeout, exits 1 with
  `Filebeat runs on 3 of 4 Ready nodes after 10s (Beat availableNodes 3).`
  and `missing: learn-worker3 (no Filebeat Pod)`. That is the Issue's
  symptom, which the old validator reported as green.
- The same check with a stubbed `kubectl`, 8 cases, all as expected: all
  covered (`4/4 nodes`, exit 0); tainted node without a Pod; Pod not Ready;
  Pod not yet scheduled; NotReady node skipped by the coverage loop (`3/3`,
  exit 0, note); Beat `availableNodes` lagging behind the Pods (exit 1); no
  Ready node (exit 1); an old not-Ready Pod next to a new Ready one on the
  same node (exit 0).
- Each commit: ShellCheck v0.10.0 (`koalaman/shellcheck:v0.10.0`) clean on
  the eight logging scripts, `bash -n` on all 34 scripts, yamllint 1.35.1
  `--strict` with the repo config on `manifests/40-logging` and `.github`,
  kubeconform v0.6.7 as CI runs it, `validate-logging-manifests.sh` passes,
  no CRLF, `git diff --check` clean.
- Tooling note: WSL git cannot use a worktree created by Windows git (its
  `.git` file holds a `D:/` path), so commits and `git diff --check` ran
  with Windows git and `-c core.autocrlf=false`; lint and tests ran in WSL.
- **Throwaway-cluster test** (`scripts/test-logging.sh`, run once on the
  final scripts, 2026-11-29): `All logging tests passed.`, exit 0 after
  637 s. `free -m` showed 9080 MiB available before and 9165 MiB after; the
  `minishop-logging-test` cluster was deleted and only `learn` remained. No
  extra node was added: the second worker carries `dedicated=database:
  NoSchedule` and `workload-type=database`, so the memory budget is
  unchanged.
  - `validate-logging.sh PASS: Elasticsearch yellow, Kibana green, Filebeat
    green (3/3 nodes)`; test line searchable after 105 s (70 s in the #59
    record; the default timeout is 180 s).
  - Filebeat Pod Ready on `minishop-logging-test-worker2`; Elasticsearch and
    Kibana both on `minishop-logging-test-worker`, none on the tainted one;
    245 documents with `kubernetes.node.name` of the tainted worker.
  - Blind spot reproduced: with a second, untolerated taint and that Pod
    deleted, `Beat green (2 of 2 expected nodes)`. `validate-logging.sh` then
    failed with `Filebeat runs on 2 of 3 Ready nodes` and `missing:
    minishop-logging-test-worker2 (no Filebeat Pod)`. After the extra taint
    was removed, a new Filebeat Pod was Ready there, and the existing
    restart re-run of `deploy-logging.sh` and `validate-logging.sh` passed.
  - Every earlier check still passes (NetworkPolicy paths, Kibana auth,
    RBAC, teardown, no password in 15 captured files). Usage: Filebeat 104,
    113 and 140 MiB (the tainted worker's Pod the highest, under the 300Mi
    limit), Elasticsearch 1624 MiB, Kibana 837 MiB, operator 55 MiB, total
    2873 MiB and 130m CPU.

## Review fixes (one pass: 0 Blockers, 3 Should-fix, 6 Nits)
- **S1:** the #59 record gained
  [Deployed on kind-learn (2026-11-29)](./2026-11-14-elk-logging.md#deployed-on-kind-learn-2026-11-29)
  with the measured numbers; the operator guide and `docs/README.md` link
  to it. The guide's "11.6 to 9.2 GiB" was wrong for 9185 MiB (8.97 GiB);
  it now gives MiB.
- **S2:** ADR 0017's Issue #61 note now names the data exposure (PostgreSQL
  and Redis server logs readable in Kibana for about 4 days) and the
  `pg_set_password` session settings that keep `ALTER ROLE ... PASSWORD`
  out of the log.
- **N1:** the NotReady wording above (the Beat health check runs first).
- **N2:** `test-logging.sh` now fails unless the Beat reports 2 of 2 with
  the database worker blocked, instead of only printing it. Checked with a
  stubbed `logging_resource_field`: 2/2 passes; 3/3, 2/3 and an empty
  `expectedNodes` fail. The full throwaway test was not re-run: its last
  run printed `Beat green (2 of 2 expected nodes)`, which this assertion
  accepts.
- **N3:** the backfill burst in Follow-ups.
- **N4:** `validate-logging-manifests.sh` fails if Elasticsearch or Kibana
  tolerates the `dedicated` key or every taint (a toleration without a
  key). Seeded on scratch copies: an Elasticsearch `dedicated=database`
  toleration and a Kibana `- operator: Exists` each fail with one `FAIL:`
  line; the unchanged copy passes.
- **N6:** re-wrapped the operator guide's memory paragraph.
- Skipped: N5 (missing `Refs #61` in the bodies of `81380d3` and
  `d4ffd49`), because fixing it rewrites history. The `d4ffd49` header says
  "record kind-learn deploy": that commit records the existing deploy in the
  docs and deploys nothing.

## Decisions
- No new ADR: this applies ADR 0017's Filebeat design to one more node. A dated
  Issue #61 note in [ADR 0017](../decisions/0017-eck-logging-stack.md)
  records the wider Filebeat footprint.
- Expect every Ready node, not only the nodes Filebeat tolerates (see
  Problems).

## Known gaps
- Not deployed: kind-learn keeps Filebeat on 3 of 4 nodes, and
  `validate-logging.sh` fails there naming `learn-worker3`, until the owner
  re-runs `deploy-logging.sh`.
- The `dedicated=database:NoSchedule` taint and the `workload-type` labels
  exist only on the cluster, not in `cluster/kind-config.yaml`; a recreated
  kind-learn would lose them. `LOGGING_DATABASE_TAINT_*` in
  `scripts/logging-lib.sh` must follow any change to that taint.
- Filebeat on `learn-worker3` collects every container's output there,
  including CNPG and Redis, for about 4 days (as on the other nodes).
- The node check needs `list nodes`; an operator without it cannot run
  `validate-logging.sh` (kind-learn's admin kubeconfig has it).
- `validate-logging-manifests.sh` is still not in CI.

## Follow-ups
- Owner: approve and run `bash scripts/deploy-logging.sh`, then
  `bash scripts/validate-logging.sh` and expect `Filebeat green (4/4
  nodes)`; check `kubectl --context kind-learn -n logging get pods -o wide`
  shows a Filebeat Pod on `learn-worker3`. Expect a one-time burst: that
  node has no Filebeat registry yet and `filebeat.yaml` sets no
  `ignore_older`, so the first Pod there backfills every container log the
  kubelet still keeps on the node, including older CNPG and Redis logs.
- Optionally declare the database taint and labels in
  `cluster/kind-config.yaml` (a cluster change; separate Issue).
