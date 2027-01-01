# ADR-006: Source-lock schema and reproducible dependency resolution

- Status: Proposed schema revision 3, text revision 4. Baseline acceptance pending.
- Revision: 4
- Date: 2027-01-01
- Decision authority: Project owner
- Scope: master integration source/dependency closure, migration locks and reproducible build inputs; no migration, deployment or engineering acceptance by this ADR alone.
- Parent decision: [ADR-005](ADR-005-repository-layout-and-locks.md)
- Related: [CH-ARC-002](../architecture/CH-ARC-002-platform-and-repositories.md), [CH-DEP-001](../deployment/CH-DEP-001-deployment-topology.md), [CH-VV-001](../verification/CH-VV-001-verification-strategy.md), R-11 and [migration](../migration/README.md).

## Context

The master lock selects subsystem sources for [v0.1.0-sim](https://github.com/chariot-ai-dev/chariot/releases/tag/v0.1.0-sim). Licence reviews and a reviewed resolution snapshot are pending. A component build cannot establish a working V1 composition.

## Options

1. **Keep submodules, branch pins and manually maintained Bazel overrides.** Easy initially, but distinct source-of-truth files and mutable dependencies defeat reproducibility.
2. **Use a master source lock and deterministic generated build resolution.** One reviewed source selection, separating artifact and profile selection; requires a resolver, validation and initial inventory. **Proposed.**
3. **Use only Bazel's own lock.** Useful for module graph/toolchain resolution, but not sufficient for Git history migration, firmware, CARLA, native libraries and non-Bazel inputs. Keep its applicable resolved graph as generated/checked dependency evidence, not an independent editable source pin.

## Proposed decision

### Canonical source data

`chariot/manifests/sources.lock.json` is the canonical, human-reviewed source selection. Format version 1 uses arrays, with IDs stable across changes. Proposed top-level keys:

| Field | Type / semantics |
|---|---|
| `schema_version` | integer `1`; unknown version fails validation |
| `status` | `migration` or `baseline`; an incremental lock is not a release or complete profile |
| `sources` | array of Git source entries; unique IDs, canonical credential-free remote, one full commit per canonical source repo |
| `artifacts` | array of immutable **external build/runtime inputs** that are not Git source entries (engine/SDK/toolchain/sysroot, package or image); unique IDs, version and content identity |
| `resolution_snapshots` | optional array of reviewed profile/target/scope-specific resolution snapshot references (required when necessary for selected closure); each gives a relative immutable snapshot path and SHA256, scope ID, and selection digest; empty/absent does not establish a complete profile |

Each `sources` entry:

| Field | Rule |
|---|---|
| `id` | Stable logical identifier, unique across sources and artifacts (e.g. `chariot-contracts`, `theia`); initial identifier matches repo/module inventory |
| `remote` | Canonical Git URL, no token/password; not a mutable checkout pathname |
| `sha` | Full 40-character lowercase Git SHA-1 for current repositories; commit must exist and be accessible from the declared remote under project-controlled refs; no branch, tag or abbreviated fallback |
| `role` | `component`, `platform`, `firmware`, `device`, `workbench`, `learning`, `verification`, `tooling`, `governance` or `external` (sources only) |
| `consumers` | Required for `external` and forbidden otherwise. Only named sources may depend on it. The master cannot be a consumer. A profile selecting it must include at least one named consumer. |
| `gitlinks` | For `platform`, a commit per path. For `external`, a complete recursive inventory of `{sha, remote, absent?}`. Give the reason for each required absence, such as ArduPilot’s bundled Zephyr when the separate fork is used. |
| `modules` | Map of every selected Bazel module name to its canonical relative module root (`.` for repository root); required for Bazel-bearing sources, especially repositories with multiple/subdirectory modules; omit or empty for non-Bazel sources. Verify name and root against pinned `MODULE.bazel`; reject traversal and absolute paths. |
| `init_submodules` | Boolean, default false; permitted only for `platform` and `external` sources with explicitly inventoried and verified gitlinks, including recursively referenced inputs; Chariot-owned repositories must not introduce Git submodules, except chariot-third-party ([ADR-005](ADR-005-repository-layout-and-locks.md), amendment of 2027-01-01). Its place in this schema is open. |
| `notes` | Optional non-secret provenance notes; never a source of versions or conditions |
| `license_review` | `pending`, `approved` or `blocked`; reference to scope/provenance of reviewed license/secret import separately; pending/blocked does not mean released or approved for migration |

Each `artifacts` entry: `id`, `role` (excluding `external`), `uri` (credential-free locator or logical resolver ID whose retrieved content must match the immutable digest), `version` (release identifier), `digest` (`sha256:` followed by 64 lowercase hex characters, or an OCI manifest digest using that form), `fetch` (`bazel`, `script` or `oci`), `license_review`, optional platform/ABI descriptor and `notes`. The fetch mode selects the verified retrieval mechanism, not a bypass for digest checking. The digest covers the declared archive/blob or OCI manifest; record type and verification method in retrieval metadata. If a third-party source is already described by a Git entry, do not introduce a second independent source pin for it. If the artifact is a built product of that source, the release/run manifest records its hash and exact source identity, rather than selecting a competing source.

Illustrative minimal migration document (empty is structurally expressible, **not a passing G0 profile**):

```json
{
  "schema_version": 1,
  "status": "migration",
  "sources": [],
  "artifacts": [],
  "resolution_snapshots": []
}
```

Never use fake SHAs/digests or a mutable `latest` value to fill a gap. Record unresolved inputs in migration record/issues; a profile that requires them fails closure. Access to private repositories and licensed inputs is controlled outside the lock.

### Profile class

Every profile declares its `class`. A `product` profile covers what runs on the chair or is generated into it. Neither direct selection nor build dependencies may include sources or artefacts with role `workbench`, `verification` or `learning`. A `scope` profile describes a bench or tool. Nothing it selects ships. Script and OCI artefacts block the baseline only when selected by a product profile. Class grants no release or approval.

### Canonical ownership and closure

External sources stay out of `dependencies.yaml`. The Bazel edge check cannot see the non-module ArduPilot and Zephyr forks. Apply consumer, profile and checkout checks to them. For `pure-library`, accept only a Bazel-reported `cc_library`. Reject aliases, binaries and nodes.

- The master checkout is identified by its own Git commit in each evidence/release manifest; do not make a self-referential master SHA entry in its source lock. The lock selects other repositories and immutable build inputs. No submodules in chariot-ai-dev repositories. External nested submodules are allowed only where explicitly enabled, with exact gitlink commits, remote identities and recursive expected gitlink inventory bound to the reviewed selection (lock or its immutable resolution snapshot). Do not silently substitute another revision.
- The master `manifests/dependencies.yaml` remains the approved pure-library build edge allowlist under ADR-005; no duplicate manually curated graph in JSON. Derive the selected graph from module declarations **and actual target-level build dependencies**, including generated/transitive targets. For every actual **direct cross-repository edge**, validate its source, destination and allowed target/type against the allowlist (contracts and platform under ADR-005). Check direct edges independently of indirect paths. Separately reject cycles and forbidden *reachability*: any production target reaching workbench, verification or learning, even through intermediate libraries, fails. A declared `bazel_dep` check alone is not target-level proof; inspect actual configured target edges in the selected build scope. `addresses.yaml` remains the address ledger.
- Each profile under `manifests/profiles/` selects required source/artifact IDs and explicit model, calibration, firmware/config IDs/hashes. Resolver proves all required dependencies available and compatible with the target/profile. A lock may contain several profiles' sources; selected closures must obey profile-specific rules. **Exactly one provider per effective Bazel module name in each selected profile/target/scope**, including the root and any selected external module identities. Reject duplicate/conflicting providers independently of entry order; do not choose first/last or implicitly disambiguate by source ID. Distinct non-overlapping profiles may select different providers. Registry fallback must not override a specified provider. No hidden optional fallbacks. Partial migration lock may build a scoped component/test when its **own** closure passes; V1/V2/V3 are not passed by that result.
- `chariot-learning/models.lock.json` and dataset registry own model/data provenance. Device owns geometry, firmware owns parameter baselines; master selects versioned owners and scopes overrides, generating effective configuration/geometry derivatives with hashes. Never insert duplicate model parameters or manual geometry values into the source lock.
- A release/evidence record selects the master commit + SHA256 of exact lock bytes, resolved profile/config hashes, target, external toolchain/sysroot and relevant image/model/calibration artifact identities. Build artifact hashes are evidence, not commits pretending to be artifacts.

### Expected transitive resolution and cold-cache integrity

Every selected external input (including registry metadata/patches and resolved source archives, submodules, native libraries and language dependencies) must have an expected version and integrity **before baseline retrieval or resolution**. Expected values come from the reviewed lock or a reviewed immutable snapshot referenced by `resolution_snapshots`; do not infer them from whatever a first fetch happens to return. Git commits serve as Git content identities; non-Git inputs require verified expected digests. A pinned owning-repo package lock (e.g. `uv.lock`, hashed requirements, Yarn lock) is part of the reviewed selection if its exact contents and expected external integrity are validated; record its hash in the snapshot/run manifest. Missing digest/identity, mutable registry content, unrecorded dependencies or resolution drift fails baseline closure, even on a cold cache.

Each snapshot reference names the exact profile/target/scope and relative snapshot file, SHA256 of its bytes, and a deterministic selection digest covering the selected source/artifact entries, effective profile dependency selection, relevant build/module/package lock inputs, generator and pinned toolchain identities, **excluding the snapshot reference itself** to avoid a self-hash cycle. The generator and validator must define and test the canonical digest encoding. The snapshot specifies expected resolved module/package graph, immutable retrieval identities and expected integrity for every input not already covered by the source lock, including any external gitlink inventory. References are reviewed alongside the selected lock/profile and carried by the master commit. Generated Bazel/module/package resolution records may be included in the snapshot or hash-referenced by it. They cannot be treated as an independent editable source pin list.

A separate discovery/update mode may collect a candidate snapshot for an incomplete migration scope with controlled external access. It cannot grant G0 readiness or overwrite the expected snapshot; review the new identities and integrity as an explicit lock/snapshot change before any baseline build. Baseline mode validates prior reviewed expectations, rejects any new or changed input and checks actual resolution equals the expected graph; never regenerate a new expected snapshot after a baseline mismatch. Evidence includes exact snapshot/lock/package lock hashes. Avoid relying on warm-cache success.

### Reproducible resolution

1. Bootstrap checks schema and required IDs; resolves each selected credential-free remote to the exact commit, checks detached HEAD/clean checkout and expected external gitlink identities. Compare nested external remotes and verify that paths marked `absent` are missing. Nested Theia platform remotes remain unchecked. Cached material is acceptable only after integrity verification. A dirty checkout or mismatched SHA fails baseline checks. Credentials are outside tracked files. Online checking must fetch the exact commit and prove reachability from a remote branch/tag (a successful shallow fetch alone is insufficient; obtain enough history/ref evidence). Offline static validation checks schema, uniqueness, roles, digests, graph policy inputs and deterministic generation, but does not establish remote reachability or profile/build readiness.
2. **Proposed concrete Bazel mechanism:** the master root `MODULE.bazel` includes the generated `//:lock.MODULE.bazel`; the generator writes one `git_override` per selected external Bazel module with its exact `remote`, `commit`, relative `strip_prefix` where applicable and required external `init_submodules`. The generator emits the appropriate integrity-pinned Bazel repo rules for `fetch=bazel` artifacts (archive/file with URL and expected SHA256), verified script retrieval for `fetch=script` (e.g. engine/SDK), and OCI digest retrieval for `fetch=oci`. Exact syntax and artifact fixtures to be tested in the master implementation. A private registry is deferred unless a demonstrated need arises; any reachable registry inputs must be pinned in the reviewed resolution. Generation is deterministic by effective profile/target/scope; tracked generated outputs, if retained, are checked byte-identical by regeneration for their declared scope. No hand-maintained sibling paths or overrides. Master owns `.bazelversion`; component copies must match it and cannot select a different version. Component CI uses the master resolver at the exact reviewed lock with a temporary root/overlay for the component-under-test checkout; component `MODULE.bazel` declares module dependencies, not independent source pins. Candidate/developer overrides including local paths (`--dev`) are disposable, explicitly identified in output/evidence, and not a baseline pass; repeat against the reviewed exact pinned candidate/source commit for acceptance.
3. Validate the selected scope against the reviewed expected transitive snapshot/lock before fetching uncovered inputs; after retrieval verify digests/commits and compare actual graph with the reviewed graph. Generate/check pinned Bazel resolution and applicable owner package locks; fail on missing inputs, graph/integrity drift or attempted unpinned fallback. Use verified clean checkout, deterministic generation and canonical ordering/normalized relative mappings. Run cold-cache integrity checks as well as warm-cache checks. Do not equate reported fixture success with validation of existing Chariot scripts.
4. Check selected profiles from a clean checkout: source closure, import/licence review, actual direct target dependencies, forbidden reachability/cycles, unique module providers, addresses/config derivation, exact expected build target, component compatibility tests. Distinguish structural/static validity, scoped G0 readiness, and observed G1/G2 results; record PASS/FAIL/BLOCKED/NOT RUN for each scope and archive evidence under CH-VV-001.

## Migration sequence and acceptance

Check invalid pins, credential-bearing remotes, digest and checkout mismatches, dirty trees, recursive gitlinks and deterministic generation. Exercise the generated include with a local Git fixture.

| Test | Expected outcome |
|---|---|
| Allowed workbench → motion/control → spatial/spr two-hop path | Check both edges independently of any direct workbench → spatial permission |
| Direct workbench → spatial node import | Fail (even if reachable indirectly through an allowed path); cycle fails independently |
| Production reaching workbench through intermediate library | Fail forbidden reachability even if individual direct edges exist |
| Conflicting module providers in the same scope in both source orders | Fail; disjoint profiles selecting separate providers pass independently |
| Cold cache with unchanged reviewed expected snapshot but altered registry/archive content | Fail integrity; no silent resolution or expected snapshot change |
| Missing expected transitively fetched input/digest; attempted alternate graph for same reviewed scope | Fail baseline closure; discovery mode may propose reviewed update, cannot pass G0 |
| Empty migration lock / offline structural pass / candidate overlay | No full-profile G0 readiness or G1/G2 credit |

Treat locked external/registry package resolution and licensing as evidence work, not assumed facts.

Follow the [migration record](../migration/README.md) on `main`. Require reviewed validator evidence, compatibility checks and scoped acceptance before baseline selection. Repeat affected checks if the selected commit changes.

## Consequences / review questions

- A source update is a reviewable lock change, with impact analysis and relevant verification. No source refresh on application startup.
- No separate handwritten technical specification of schemas/params; owning repo produces the contract catalogue and README, linked by [CH-IF-001](../interfaces/CH-IF-001-interface-baseline.md).
- Record validator coverage and remaining gaps before owner acceptance.

- Source reproducibility and passing host tests do not establish full chair-loop performance, actual firmware, accepted security/safety policy or physical qualification.
