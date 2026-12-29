# Component migration

Revision 2 · 2026-12-30

The [subsystems](../architecture/CH-ARC-002-platform-and-repositories.md) now live in their repositories under [ADR-005](../adr/ADR-005-repository-layout-and-locks.md). The [simulation pre-release](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim) is a migration checkpoint. Licence reviews remain pending. The intended policy is Apache-2.0 for original code and GPL where required.

Work on `main`. Report exact commits in the work item for review and attach the tester’s run record. If independent review is skipped, record owner acceptance alongside the tester’s record. Repeat affected checks when a commit changes. Keep source history and archive pointers in controlled records until acceptance.

## Per-migration record (required for every move)

| Field | Content |
|---|---|
| Source | old repo, ref, full SHA, paths |
| Destination | chariot-ai-dev repository and path |
| Licence / secrets | licence review and secret-history scan result; key material never moved |
| Split method | path-filtered history (git filter-repo) and the old-to-new commit map, or a squashed import with a pointer |
| Removed / generated | binaries, bazel-* links, generated files left behind or regenerated |
| Compatibility | the tests that pass on a clean checkout through the master lock |
| Archive pointer | where the original stays (kept until migration acceptance) |
