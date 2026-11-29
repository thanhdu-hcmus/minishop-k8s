# MiniShop documentation

**Start here:** [Local MiniShop operator guide](./minishop-operator-guide.md) —
current WSL2/Kind Helm and Kustomize deployment, inspection, validation, and
scoped cleanup.

1. [Git workflow](./process/git-workflow.md) — Issue-to-PR delivery rules.
2. [Process scaffold baseline](./decisions/0001-process-scaffold-baseline.md) — public-repository protections, history exception, and sanitized backup decision.
3. [Process-controls remediation decision](./decisions/0002-process-controls-remediation.md) — T2 forward-only correction decision.
4. [Local storage foundation decision](./decisions/0003-local-storage-foundation.md) — T2 node-local storage and default-class decision.
5. [Runtime data foundation decision](./decisions/0004-runtime-data-foundation.md) — T2 persistent PostgreSQL and Redis decision.
6. [Backend image publishing decision](./decisions/0005-backend-image-publishing.md) — T2 source-derived Redis-authenticated image and protected-main GHCR publication.
7. [Application workload and network boundary decision](./decisions/0006-application-network-boundary.md) — T2 app workload and internal traffic policy decision.
8. [Platform observability decision](./decisions/0007-platform-observability.md) — T2 least-privilege RBAC, autoscaling, and monitoring decision.
9. [Process scaffold devlog](./devlog/2026-09-25-process-scaffold.md) — Issue #1 implementation and verification record.
10. [Process-controls remediation record](./devlog/2026-09-26-process-controls-remediation.md) — Issue #3 remediation and its validation status.
11. [PR review handoff policy](./devlog/2026-09-27-pr-review-handoff-policy.md) — ready-for-review and owner review-request requirement.
12. [Agent workflow governance](./devlog/2026-09-27-agent-workflow-governance.md) — Issue #13 role boundaries, completion gate, and invocation logging.
13. [Local storage foundation record](./devlog/2026-09-27-local-storage-foundation.md) — Issue #15 storage implementation and verification record.
14. [Runtime data foundation record](./devlog/2026-09-27-runtime-data-foundation.md) — Issue #17 persistent data services and verification record.
15. [Backend image record](./devlog/2026-09-27-backend-image.md) — Issue #21 source-derived Redis-authenticated backend and validation record.
16. [Application network boundary record](./devlog/2026-09-27-application-network-boundary.md) — Issue #20 app deployment, credential setup, network policies, and validation record.
17. [Platform RBAC, scaling, and observability record](./devlog/2026-09-27-platform-rbac-scaling-observability.md) — Issue #26 implementation and verified runtime behavior.
18. [Kustomize packaging decision](./decisions/0008-kustomize-packaging.md) — T2 shared base, dev/prod overlays, and scoped teardown decision.
19. [Kustomize packaging record](./devlog/2026-09-28-kustomize-packaging.md) — Issue #28 implementation, runtime validation, and follow-ups.
20. [Helm packaging decision](./decisions/0009-helm-packaging.md) — T2 Helm chart boundary, prerequisites, and scoped migration/teardown decision.
21. [Helm packaging record](./devlog/2026-09-28-helm-packaging.md) — Issue #30 implementation, lifecycle validation, and preserved-state evidence.
22. [Pod recovery and persistent data record](./devlog/2026-09-28-pod-recovery-data-persistence.md) — Issue #32 scoped recovery, persistence, HPA, and preservation evidence.
23. [MiniShop resilience validation results](./validation-results.md) — Issue #32 runtime evidence and limitations.
24. [CI and runtime troubleshooting](./troubleshooting.md) — curated workflow and runtime failure diagnosis and fixes.
25. [MiniShop operator guide record](./devlog/2026-09-28-minishop-operator-guide.md) — Issue #34 documentation scope and validation evidence.
26. [MiniShop item seeding record](./devlog/2026-11-02-minishop-item-seeding.md) — Issue #36 upload, validator, and interim seed repair, with remaining gaps.
27. [Backend digest pin record](./devlog/2026-11-02-backend-digest-pin.md) — Issue #44 digest pin, pre-deploy `POST /upload` tests, and the gaps tracked in #39.
28. [Backend dependency health decision](./decisions/0010-backend-dependency-health.md) — proposed T2 decision on process-only liveness, dependency readiness, 503/500 classification, and bounded timeouts.
29. [Backend failure handling record](./devlog/2026-11-07-backend-failure-handling.md) — Issue #39 idle-pool fix, error status codes, Redis bounds, `/live` and `/ready`, and Docker failure tests.
30. [Backend health image pin record](./devlog/2026-11-08-health-image-pin.md) — Issue #47 pin of the #46 image, `/live` and `/ready` probes, 500-only unseeded check, and Docker health tests.
31. [Ingress ownership and legacy retirement decision](./decisions/0011-ingress-ownership-and-legacy-retirement.md) — proposed T2 decision on the chart-owned Ingress, exact frontend selectors, ingress-nginx and MetalLB ownership, and deferred data retention.
32. [Legacy retirement runbook](./legacy-retirement-runbook.md) — proposed, owner-approved-per-step order for retiring the hand-applied legacy objects; not yet run.
33. [Ingress ownership record](./devlog/2026-11-08-ingress-ownership.md) — Issue #38 Ingress, selectors, pinned ingress-nginx path, preflight, and read-only verification.
34. [kindnet resource limits decision](./decisions/0012-kindnet-resource-limits.md) — proposed T2 decision to replace the node image's kindnet limits with 100m/128Mi requests, a 256Mi memory limit, no CPU limit, and `system-node-critical` priority.
35. [kindnet iptables lock record](./devlog/2026-11-08-kindnet-iptables-lock.md) — Issue #50 diagnosis of the cgroup thrash that held `/run/xtables.lock` after Docker restarts, `tune-kindnet-resources.sh`, and throwaway-cluster verification.
36. [Data backup and restore decision](./decisions/0013-data-backup-restore.md) — proposed T2 decision on `kubectl exec` logical backups outside the cluster and repo, verified sets, a restore that refuses kind-learn by default, and a manual cadence instead of a CronJob.
37. [Data backup and restore record](./devlog/2026-11-09-data-backup-restore.md) — Issue #40 part 1 `backup-data.sh`, `restore-data.sh`, and `test-data-restore.sh`, with the 2026-11-09 drill from kind-learn into Docker and a throwaway kind cluster.
38. [Seed Job decision](./decisions/0014-seed-job-replaces-upload.md) — proposed T2 decision to remove `POST /upload` and seed through an opt-in, idempotent chart Job rather than a Helm hook.
39. [Seed Job record](./devlog/2026-11-10-seed-job.md) — Issue #40 part 2 seed command, `/upload` removal, seed Job, `validate-app.sh` guard, and throwaway-cluster verification.
40. [Seed image pin record](./devlog/2026-11-10-seed-image-pin.md) — Issue #40 follow-up pinning the #55 backend image `b0c282b0...`, which serves no `/upload` and ships `seed.js`.
41. [Data credential rotation decision](./decisions/0015-data-credential-rotation.md) — proposed T2 decision to rotate the role and both Secrets together with a short auth gap instead of dual roles, Redis restarted before the backend, PostgreSQL not restarted, and legacy Secrets scoped out.
42. [Data credential rotation record](./devlog/2026-11-10-credential-rotation.md) — Issue #40 part 3 `rotate-data-credentials.sh` and `test-data-rotation.sh`, throwaway-cluster verification, and the Secret-exposure incident during discovery.
43. [Data-tier NetworkPolicy decision](./decisions/0016-data-tier-network-policy.md) — proposed T2 decision on pod-selected PostgreSQL and Redis policies admitting only the backend in `webapp`, denied data egress, no toggle, and the read-only proof that kindnet enforces on kind-learn.
44. [Data network policy record](./devlog/2026-11-14-data-network-policy.md) — Issue #40 part 4 chart policies, `validate-helm.sh` checks, `test-data-network-policy.sh` on a two-worker throwaway cluster, and follow-ups.
45. [ECK logging stack decision](./decisions/0017-eck-logging-stack.md) — proposed T2 decision on ELK alongside Grafana, ECK 3.2.0 over Helm, one-node sizing, 3-day ILM retention, default-deny NetworkPolicy, and the owner-approved cluster-wide RBAC.
46. [ECK logging stack record](./devlog/2026-11-14-elk-logging.md) — Issue #59 manifests, deploy, validate and teardown scripts, throwaway-cluster test runs 1-7, measured memory, and owner deploy steps; deployed on kind-learn on 2026-11-29 ([deploy record and measurements](./devlog/2026-11-14-elk-logging.md#deployed-on-kind-learn-2026-11-29)).
47. [Filebeat database toleration record](./devlog/2026-11-29-filebeat-database-toleration.md) — Issue #61 exact `dedicated=database:NoSchedule` toleration, every-Ready-node check in `validate-logging.sh`, tainted-worker throwaway test, and owner re-deploy step.
