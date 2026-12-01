---
# Pre-filled by `just promote`. Edit only the prose `summary:` if needed.
# Tag names are convenience labels. Authoritative fields are SHAs.
release: cobaltcore-storage-v20.2.4-fasttrack-1
release_tag: release/cobaltcore-storage-v20.2.4-fasttrack-1
source_commit: b9c38967569f7c87d23f091265d410e44ed969bc   # the RC commit R; embedded in binaries
rc_tag: cut/v20.2.4-fasttrack-1-rc1                 # label only; SHA is source_commit

manifest_sha256: 46f1b8a7953487d5826b1ba0351765a69c7de9d4f2c4f36e84a736be30defc7a

artifact_digests:
  - kind: container-image
    ref: harbor.clyso.com/c-customers/cobaltcore/ceph/ceph
    tag: 20.2.4-fasttrack-1
    digest: sha256:3c5af4162816252109aadc07da91fd6deb5d2e0ec5b4e1d340526511f07c0d23

release_engineer:
  github_handle: s0nea

test_evidence:
  files:
    - release-management/releases/v20.2.4-fasttrack-1/test-evidence/clyso-test-report.md
  summary: |
    Tested by CLYSO per agreement, with a production S3 soak window from
    2026-11-24 to 2026-12-01.
    The rollout was smooth.
    Four known bugs are carried and documented in the report: OSD restarts on
    every reconfiguration (80440), lost monitor log acknowledgements for
    daemons on a peon (81604), and two low-risk KMS cache bugs (81968, 82031).
    Unit tests passed. Teuthology results match upstream. Rook integration
    passed against a semi-automated Minikube install with Keystone and
    Barbican; small-scale SSE-KMS benchmarks passed. Out of scope (covered by
    SAP): large-scale cluster tests, scalability benchmarks, additional
    regression tests of new features. See test-evidence/clyso-test-report.md
    for the full report.
---
