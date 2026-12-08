---
title: TODO
description: Open TODOs collected from code comments and docs.
---

# TODO

Open TODOs collected from code comments and docs. The docs gardener updates this file daily.

## components

- [ ] Encrypt template-borne state blobs at rest; clone isolation depends on key scoping (per-tenant or pool keys), so design the key hierarchy with template distribution in mind · `components/egress/fastsandbox_policy_persist.go` (package doc) · encryption-at-rest · found 2026-12-01
- [ ] Encrypt template-borne vault blobs at rest, with the same key-scoping constraint as the state blobs · `components/egress/fastsandbox_vault_persist.go` (package doc) · encryption-at-rest · found 2026-12-01
- [ ] Migrate `FilesystemController` to the `vfs.FS` interface, to share the filesystem backend with the `IsolatedSessionController` file handlers · `components/execd/pkg/web/controller/filesystem.go` (`FilesystemController`) · found 2026-12-01
- [ ] Add Windows ACL support if needed · `components/execd/pkg/web/controller/utils_windows.go` (`SetFileOwnership`) · found 2026-12-01
- [ ] Decide on dynamic authentication and remove the legacy container-env token fallback when the binding has no token hash · `components/execd/pkg/web/router.go` (access token middleware) · runtime-init · found 2026-12-01
- [ ] Wire `execd-ebpf` selection end to end: the server sets no `EXECD` env and the Docker / K8s paths install only `/execd` · `components/execd/README.md` ("Known issue / TODO") · OSEP-0018 R-e · found 2026-12-01

## kubernetes

- [ ] Check the performance of one `Get` per allocated pod · `kubernetes/internal/controller/batchsandbox_controller.go` (`getPods` loop over `activePods`) · found 2026-12-01
- [ ] Consider recreating pods that are deleted unexpectedly · `kubernetes/internal/controller/batchsandbox_controller.go` (`needCreateIndex` scale logic) · found 2026-12-01
- [ ] Handle Kubernetes resource name length limits for long BatchSandbox names · `kubernetes/internal/controller/batchsandbox_pause_resume.go` (`internalPauseSnapshotName`) · found 2026-12-01
- [ ] Skip recovery for a brand-new scheduler, where it is unnecessary and costly · `kubernetes/internal/scheduler/default_scheduler.go` (`sch.recover()` call) · found 2026-12-01
- [ ] Decide whether recovery must stop tasks that do not belong to this scheduler (for example after a user scale-in) · `kubernetes/internal/scheduler/recovery.go` (`recover`) · found 2026-12-01
- [ ] Consider caching collected task status · `kubernetes/internal/scheduler/status_collector.go` (`defaultTaskStatusCollector`) · found 2026-12-01
- [ ] Rename `IsResourceReleased` to a clearer name · `kubernetes/internal/scheduler/types.go` (`Task.IsResourceReleased`) · found 2026-12-01

## server

- [ ] Remove `_validate_access_renew_extend_seconds` in 2.0, together with the legacy request entry · `server/opensandbox_server/extensions/validation.py` (`_validate_access_renew_extend_seconds`) · #2289 · found 2026-12-01

## tests

- [ ] Drop the `"Allocated"` tolerance in `get_info` state asserts once upstream BatchSandbox reports `Running` after execd health checks pass · `tests/python/tests/test_sandbox_e2e.py`, `test_sandbox_e2e_sync.py`, `test_code_interpreter_e2e.py`, `test_code_interpreter_e2e_sync.py` (`info.status.state` asserts) · found 2026-12-01
