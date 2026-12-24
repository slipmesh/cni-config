# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and follows [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-24

### Breaking changes 💥

- Leave resource requests and limits to each deployment (#95)

### Build system 🛠️

- Update sliplib to v0.45.0 (main) (#94)

### Tests ✅

- Pin hairpin mode, the ipam type and the absence of routes (#93)

## [0.1.16] - 2026-12-23

### Build system 🛠️

- Update sliplib to v0.43.0 (main) (#89)

### Fixed 🐛

- Name the conflist's path once in its write error (#91)

### Tests ✅

- Keep the mesh mtu once the grace period ends (#90)

## [0.1.15] - 2026-12-22

### Build system 🛠️

- Update sliplib to v0.36.1 (main) (#79)
- Update non-major (main) (#80)
- Update sliplib to v0.39.0 (main) (#81)
- Update sliplib to v0.41.0 (#84)
- Update pin-project-lite to 0.2.19 and serde to 1.0.230 (#85)
- Update rust crate tokio to 1.55.0 (main) (#86)
- Update sliplib to v0.42.1 (main) (#83)

### CI/CD ⚙️

- Call the shared workflows from SvarogLab/.github v4.1.0 (#87)

### Changed 🔧

- Drop the memory report (#82)

## [0.1.14] - 2026-12-07

### Build system 🛠️

- Update rust crate kube to 5.1.0 (main) (#53)
- Update rust crate nix to 0.32.0 (main) (#54)
- Update sliplib to v0.18.0 (main) (#55)
- Raise the minor version for a breaking change before 1.0 (#58)
- Update sliplib to v0.19.0 (main) (#61)
- Move to sliplib v0.23.0 and write the conflist through sliplib-fs (#64)
- Update sliplib to v0.28.1 (main) (#67)
- Update rust crate anyhow to 1.0.105 (main) (#63)
- Update sliplib to v0.29.0 (main) (#62)
- Update sliplib to v0.31.0 (main) (#70)
- Update sliplib to v0.32.0 (main) (#71)
- Update sliplib to v0.36.0 (main) (#72)
- Update non-major (main) (#73)
- Update rust crate kube to 5.3.0 (main) (#76)

### CI/CD ⚙️

- Open the release PR as the organisation's ci app (#57)
- Stop tagging the image latest (#59)
- Move the shared workflows to v4.0.2 (#60)
- Move the shared workflows to v4.0.3 (#77)

### Changed 🔧

- Start and watch through sliplib-kube (#68)

### Documentation 📚

- Shorten the README (#69)

### Fixed 🐛

- Convert run's error into main's (#75)

### Miscellaneous 🧹

- Put breaking changes in a changelog section of their own (#56)
- Keep clippy's default thresholds (#74)

### Tests ✅

- Delete the tests another test or sliplib already holds (#65)

## [0.1.13] - 2026-11-11

### Added ✨

- Take the pod mtu from the node's mesh mtu annotation (#50)

### Build system 🛠️

- Update rust crate sliplib-net to v0.11.0 (main) (#48)
- Update rust crate sliplib-runtime to v0.11.0 (main) (#49)
- Update sliplib-net and sliplib-runtime to v0.12.0 (#51)

### Changed 🔧

- Take cidr parsing from sliplib-net (#47)

### Fixed 🐛

- Log info lines when rust_log is unset (#46)

## [0.1.12] - 2026-11-09

### CI/CD ⚙️

- Ship the image's license notices as plain files, not executables (#42)

### Changed 🔧

- Stop on sigterm through sliplib-runtime serve (#44)

### Miscellaneous 🧹

- Name slipmesh contributors as the copyright holder in LICENSE-MIT (#43)

## [0.1.11] - 2026-11-08

### CI/CD ⚙️

- Check licenses and ship third-party notices through slipmesh/.github@v3.1.0 (#36)
- Check the image in pull requests and let shared ci add its notices (#40)

### Changed 🔧

- Stop on sigterm through tokio-graceful-shutdown and log through sliplib-runtime (#37)

## [0.1.10] - 2026-11-08

### Build system 🛠️

- Update rust crate atomic-write-file to 0.3.1 (main) (#32)

### Fixed 🐛

- Install the sigterm handler before startup (#34)

## [0.1.9] - 2026-11-03

### Build system 🛠️

- Move kube to 5 and k8s-openapi to 0.29 (#27)
- Build k8s-openapi for kubernetes 1.37 (#30)

### CI/CD ⚙️

- Call the shared workflows at slipmesh/.github@v2.4 (#29)

### Miscellaneous 🧹

- Hand dependency updates to renovate (#28)

## [0.1.8] - 2026-10-31

### Build system 🛠️

- Commit Cargo.lock (#19)

### CI/CD ⚙️

- Open release PRs from a workflow and release on their merge (#15)
- Take the release notes from git-cliff through slipmesh/.github@v1.2 (#16)
- Build only the merged release PR, through the v2 shared workflows (#17)
- Mark the newest stable release latest, through slipmesh/.github@v2.1 (#18)
- Promote before tagging, through slipmesh/.github@v2.2 (#22)
- Call the shared workflows at slipmesh/.github@v2.3 (#23)

### Fixed 🐛

- Recover when the api is unreachable at startup (#24)
- Restore a removed conflist and restart on a failed write (#25)

## [0.1.7] - 2026-10-27

### Build system 🛠️

- Require tokio 1.54.1 (#13)

### CI/CD ⚙️

- Run checks, image and release through the shared workflows (#12)

## [0.1.6] - 2026-10-20

### Build system 🛠️

- Bump serde_json to 1.0.154 and tokio to 1.54.0

### CI/CD ⚙️

- Build each arch natively instead of with cargo-zigbuild
- Test on the shipped musl target and release the image main built

### Fixed 🐛

- Exit on SIGTERM and replace the conflist atomically

## [0.1.5] - 2026-10-19

### Added ✨

- Log the live heap and resident set every ten minutes
- Keep the memory report at debug level

## [0.1.4] - 2026-10-01

### Build system 🛠️

- Stop tracking Cargo.lock
- Take the latest releases

### Documentation 📚

- Have the release commit move the manifest's image tag too

### Fixed 🐛

- Log the binary's own name and version at start
- Carry the released version in Cargo.toml

## [0.1.3] - 2026-08-27

### Miscellaneous 🧹

- Move markdownlint config to the cli2 file

## [0.1.2] - 2026-08-26

### CI/CD ⚙️

- Build each arch on a runner of its own architecture

### Documentation 📚

- Describe the current routing contract and drop private references
- Describe the routing contract as it is
- Keep the provenance, drop links to repositories that no longer exist

### Miscellaneous 🧹

- Ship the license texts Cargo.toml already claims
- Exclude build/ from markdownlint too

## [0.1.1] - 2026-08-25

### Fixed 🐛

- Never ship a floating image tag, in the repo or in the release asset

## [0.1.0] - 2026-08-11

### Added ✨

- Initial implementation - CNI conflist writer DaemonSet

### Miscellaneous 🧹

- Generate CHANGELOG.md via git-cliff
