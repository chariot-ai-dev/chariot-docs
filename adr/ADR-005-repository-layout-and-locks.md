# ADR-005: Repository layout, dependency allowlist, single configuration owners and locks

- Status: Accepted by the project owner, 2026-12-28. This covers the layout and the rules only; the migration of each component is accepted separately.
- Revision: 2
- Date: 2026-12-30
- Decision authority: Project owner
- Scope: chariot-ai-dev repository boundaries, build-dependency rules, configuration ownership, source and artefact locks, verification ownership
## Context
The subsystems have their own repositories. Integration needs one source selection, one owner per configuration and explicit build dependencies.

## Decision
1. **Layout:** the repositories and boundaries in [CH-ARC-002](../architecture/CH-ARC-002-platform-and-repositories.md), section "Product repositories": one per architecture boundary.
2. **Dependencies:** contracts and the platform, plus approved pure libraries recorded in `chariot/manifests/dependencies.yaml` as a DAG. No service-to-service compile coupling. No production dependency on the workbench, testing or learning. The master owns all deployable compositions. Only named consumers may use external sources. Profile classes and enforcement are defined in [ADR-006](ADR-006-source-lock-schema.md).
3. **Single owners:**
   - ArduRover parameter baselines: chariot-firmware. Master profiles carry only overrides plus a generated effective config with its hash.
   - Geometry: chariot-device. Derivatives are generated.
   - Calibration: tools in chariot-perception, measured bundles as versioned artefacts.
   - Recording: live capture in perception, simulator capture in workbench, curation in learning, one schema in contracts.
4. **Locks:**
   - `chariot/manifests/sources.lock.json` is the source graph (full SHAs) and generates the Bazel resolution.
   - Non-Git externals are pinned by version and digest.
   - `chariot-learning/models.lock.json` and the dataset registry hold logical IDs and content hashes.
   - Releases select explicit artefacts.
5. **Verification ownership:** per CH-ARC-002, section "Verification ownership". V3 physical tests are held, not run.

## Consequences and validation
- Review each component at its exact `main` commit under the [migration process](../migration/README.md).
- Check licence, history and secrets before import. Keep key material out of Git.
- Verify direct build edges and product reachability against the master allowlist.
