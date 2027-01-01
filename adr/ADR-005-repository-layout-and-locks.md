# ADR-005: Repository layout, dependency allowlist, single configuration owners and locks

- Status: Accepted by the project owner, 2026-12-28. This covers the layout and the rules only; the migration of each component is accepted separately.
- Revision: 3
- Date: 2027-01-01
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

## Amendment of 2027-01-01: two more repositories

Decided by the project owner: chariot-third-party on 2026-12-31, chariot-hardware on 2027-01-01.

| Repository | Holds | Rule |
|---|---|---|
| [chariot-hardware](https://github.com/chariot-ai-dev/chariot-hardware) | mechanical CAD, print files, hardware as configured, BOM, print list | Pin table, schematics, wiring generators and geometry numbers stay in chariot-device, because firmware and simulators are generated from them. chariot-hardware links to them and never repeats a number without its source |
| [chariot-third-party](https://github.com/chariot-ai-dev/chariot-third-party) | foreign sources that Chariot builds itself | Pinned Git submodules, each with a checked licence. No loose downloads. It is the only Chariot repository that may have submodules. Prebuilt test tools stay in the master's lock, firmware inputs in chariot-firmware |

Decision 3 changes in one point: the BOM for people moves from chariot-docs to chariot-hardware. The parts list generated from the schematic stays in chariot-device.

Open: chariot-third-party has no entry in the master's source lock, and its consumers are not on the allowlist.
