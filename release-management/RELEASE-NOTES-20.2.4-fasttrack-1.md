# cobaltcore-storage 20.2.4-fasttrack-1

**Upstream base:** 20.2.4 (v20.2.4)
**Downstream tag:** release/cobaltcore-storage-v20.2.4-fasttrack-1
**Branch:** tentacle-20.2.4-cobaltcore-storage

## Built artifacts

- **container-image**: `harbor.clyso.com/c-customers/cobaltcore/ceph/ceph:20.2.4-fasttrack-1` (`sha256:3c5af4162816252109aadc07da91fd6deb5d2e0ec5b4e1d340526511f07c0d23`)
- **container-image**: `ghcr.io/cobaltcore-dev/ceph:cobaltcore-storage-v20.2.4-fasttrack-1` (`sha256:3c5af4162816252109aadc07da91fd6deb5d2e0ec5b4e1d340526511f07c0d23`)

## Verification

See `release-management/releases/v20.2.4-fasttrack-1/RELEASE.md` for the authoritative build and
test record (source commit, artifact digests, RE identity, full test
summary) and `release-management/releases/v20.2.4-fasttrack-1/test-evidence/` for raw
test artifacts.

## New features

### Add Keystone scope information to ops logging

Add OpenStack Keystone authentication scope information to RGW operations logs.
It enables audit trails for multi-tenant and compliance-sensitive environments,
by adding the keystone_scope field (project, user, domain, roles, application
credentials) to RGW ops logs.

#### Related tickets

- cobaltcore-dev/cloud-storage#564
- cobaltcore-dev/cloud-storage#335

#### Behavior change

Keystone scope (project, domain, roles) appears in RGW ops logs. This feature
is OFF by default.

The top-level ops-log user field is not populated with the Keystone username.
That identity is available only as keystone_scope.user, gated on
rgw_keystone_scope_include_user=true. This differs from upstream main and from
the squid backport 01a06155.

#### Risks

Scope logging with rgw_keystone_scope_include_user=true writes human-readable
usernames to ops logs, which may have GDPR / privacy implications.

The cherry-pick drops upstream 47166556c5b commit. It is not in tentacle and
the upstream commit 5d6d51eb556 was written on top of it.
rgw::auth::RemoteApplier::AuthInfo therefore diverges from upstream main by one
positional parameter. Future backports touching those auth paths will conflict
there and must be resolved by hand.

#### Upgrade notes

rgw_keystone_scope_enabled (default: false) - enable Keystone scope in the ops
  log
rgw_keystone_scope_include_roles (default: true) - include role names into the
  ops log
rgw_keystone_scope_include_user (default: false) - adds human-readable names
  for project_name, domain names, user_name and app_cred_name. Leave false
  unless the GDPR implications above are accepted.

**Upstream PRs:** https://github.com/ceph/ceph/pull/66111, https://github.com/ceph/ceph/pull/71580

### rate limit "retry after" header + "rgw_ratelimit_interval" change

Clients rejected by RGW rate limiting receive no guidance on when to retry, so
they either back off far longer than necessary or hammer the endpoint until
they succeed. This backport adds a `Retry-After` header to rate-limited
responses, computed from the client's actual token deficit and replenishment
rate.

It also adds rate limiting for LIST and DELETE operations, which previously
could not be limited independently of general read and write traffic, and makes
the token bucket accumulation window configurable via `rgw_ratelimit_interval`.

Additionally, the backport fixes a bug. With rate limiting enabled but an
individual limit left at 0 (unlimited), ops tokens are still deducted per
request while never being refilled. That is harmless on its own, because the
credit isn't checked while the limit is 0. But if the operator later sets that
limit, the credit may already be far negative and recovers only at the newly 
configured rate, so the user can be blocked for a long time.

#### Related tickets

- cobaltcore-dev/cloud-storage#588
- https://github.com/ceph/ceph/commit/3dae903c9a31fe5161058a4bb1cfe4092839eb29
- https://tracker.ceph.com/issues/64083
- https://tracker.ceph.com/issues/67655
- plus:
- ceph/ceph#64762
- See also the squid backport effort for retry after that includes the
- ratelimit_interval change
- https://github.com/cobaltcore-dev/ceph/pull/19/commits

#### Behavior change

- Rate-limited S3 responses now carry a `Retry-After` header giving the seconds
  until the client's credit recovers. The status code is unchanged, still
  `503` (Swift: `498`). Operators who need `429` must remap at the proxy layer.
- New rate limit dimensions `max_list_ops` and `max_delete_ops` can be set via
  `radosgw-admin ratelimit set` and the admin REST API. Both default to `0`
  (unlimited).
- New config option `rgw_ratelimit_interval` (default `60` seconds) controls
  the token bucket accumulation window. Previously hardcoded at 60, so it stays
  the same in case of the default value.
- Ops counters no longer accumulate unbounded debt while a limit is `0`. A user
  who would previously have been rejected for hours or days on first enabling a
  limit now starts from a clean budget.

#### Risks

**Blast: availability.**
- The backport changes the request admission. A defect is more likely to change
  how traffic is accepted or rejected than to corrupt data.
- `dae572` bumps `RGWRateLimitInfo` from struct_v 1 to 2 to add `max_list_ops`
  and `max_delete_ops`. Reading old records with the new build is safe: the
  `struct_v >= 2` guards default both new fields to `0`, so v1 records decode
  and behave as before.
  The other direction is not. `compat_v` stays at `1` while the new fields are
  inserted in the middle of the field order. So an old decoder doesn't reject a
  v2 record. It reads it positionally and shifts the fields: `max_list_ops`
  ends up in `max_write_bytes`, `max_delete_ops` in `max_read_bytes`, and
  `enabled` gets the low byte of the real `max_write_bytes`. An RGW on the old
  build reading a record written with `max_list_ops = 100` applies a 100 byte
  write bandwidth limit. There is no decode error, just wrong values.
  v2 records only appear once a rate limit is written by the new build
  (`radosgw-admin ratelimit set` or the admin REST API). The upgrade itself
  does not rewrite stored records, so an upgrade without a config change
  produces no v2 data.
- Additionally, there is a minor issue the backport (`91e9f00`) introduces. If
  the user is charged for a request and the bucket rejects the request, the
  user gets the token back. The problem: it also happens if the user has
  unlimited access.
  So the amount of credits for a user can grow over time. However, it doesn't
  matter much because it's corrected by increase_tokens, min(max * 1000, …) on
  the next refill. Compared to the issue the commit is fixing, it's a minor one.

**Conflict: trivial.** `91e9f00` and `3dae903` both cherry-pick onto the branch
with no conflicts at all. Only `dae572` was cherry-picked with minor conflicts
that are documented as part of the commit message.

**Coverage: partial.**
- `91e9f00` adds four regression tests
  (`unlimited_access_not_left_large_*_ops_budget`)
- `3dae903` adds
  `TEST(RGWRateLimitEntry, compute_delay)` and updates the existing suite to
  the new `int64_t` return
- `dae572` contributed both unit and integration tests for the new admin
  options.

No test covers the refund asymmetry described above.

**Build fix carried with this backport.** `5c3e965` is not part of the rate
limit change. It cherry-picks upstream `5aff2216` (ceph/ceph#72108, merged into
main on 2026-09-28). nodeenv 1.11.0 stopped leaving `node-env/src` behind, so
every build with `WITH_MGR_DASHBOARD_FRONTEND` failed at the `chown` step and
the backport PR could not be built or tested. The fix is not in the base:
v20.2.4 was tagged 2026-08-18, and upstream's tentacle backport
(ceph/ceph#72168) merged on 2026-09-29. The commit changes
`src/pybind/mgr/dashboard/frontend/CMakeLists.txt` only, skipping the `chown`
when the directory is absent. No runtime code and no RGW behavior is affected.

#### Upgrade notes

`rgw_ratelimit_interval` is flagged `startup`, so changing it from the default
requires an RGW restart.

Don't change any rate limit configuration until all RGWs run the new build.`RGW_ATTR_RATELIMIT` is shared state read by every RGW, radosgw-admin and the
admin REST API. A `ratelimit set` during the rollout rewrites the record as v2
and any RGW still on the old build misreads it (see Risk notes). Reads are
unaffected, so the rolling restart itself is safe, only writes create v2
records.

**Upstream PRs:** https://github.com/ceph/ceph/pull/64762, https://github.com/ceph/ceph/pull/66509, https://github.com/ceph/ceph/pull/68210

### Write Lock Lua Extensions

RGW Lua scripting extensions to allow "Write Lock" feature

New postAuth Lua hook point that runs after authentication / authorization but before the operation executes.
Lua scripts can now read bucket tags.
Lua scripts can abort request processing.

#### Related tickets

- cobaltcore-dev/cloud-storage#561
- cobaltcore-dev/cloud-storage#310

#### Behavior change

A new postAuth Lua hook point is available. Scripts can read bucket
tags and abort request processing. Lua is inactive out of the box (no
scripts are uploaded by default).

#### Risks

The postAuth hook runs on every request. A slow or buggy Lua script will add latency to all S3 operations.

The blocking-requests feature (ceph/ceph#66065) was already present on tentacle before this branch
point, so only the bucket-tags and postAuth-hook commits were cherry-picked here; the conflicts
encountered were mechanical (doc wording / duplicate test additions already covered by later
upstream formatting changes on this branch), not logic changes.

#### Upgrade notes

No dedicated feature flag; controlled by whether a Lua script is uploaded via radosgw-admin.

**Upstream PRs:** https://github.com/ceph/ceph/pull/67219, https://github.com/ceph/ceph/pull/67548, https://github.com/ceph/ceph/pull/66065

### IAM / Bucket Policy: Keystone role and user ID support

Allows Keystone role names and user IDs to be injected as `keystone:role` and
`keystone:userid` condition keys in S3 bucket policies, enabling role-based and
per-user access control via standard IAM policy conditions.

#### Related tickets

- cobaltcore-dev/cloud-storage#566
- cobaltcore-dev/cloud-storage#565
- cobaltcore-dev/cloud-storage#380
- cobaltcore-dev/cloud-storage#372

#### Behavior change

Requests authenticated via Keystone now expose two additional IAM policy
condition keys: `keystone:role` (one entry per role, lowercased) and
`keystone:userid` (the Keystone user UUID). Requests not authenticated via
Keystone are unchanged, and no existing policy changes behaviour.

#### Two points for policy authors

Role names in policies are case-sensitive. Roles are lowercased on the way into
the policy environment, so how the role is spelled in Keystone does not matter,
but the value typed in the policy is compared exactly. A policy containing
`"TestRole"` never matches and gives no warning. Write role names in lower case,
or use `StringEqualsIgnoreCase`.

Rules that distinguish between users of the same project must be written as
`Deny`. All users in an OpenStack project share a single RGW account, so each is
an owner of buckets created there, and owners are not restricted by `Allow`
conditions. `Deny` statements do apply to owners and discriminate correctly.

#### Risks

**blast: cosmetic** — purely additive. Two new condition keys are populated for
Keystone-authenticated requests. No existing condition key, policy or auth path
changes meaning, and non-Keystone requests are untouched.

**conflict: trivial**

**coverage: strong** — 
47/47 unit tests pass in `unittest_rgw_iam_policy`.
14/14 live checks pass against vstart RGW and a real Keystone, with two
multi-role users in one project: `keystone:role` matching (single value,
multi-value, shared role, absent role), case handling (`StringEquals` is
case-sensitive, `StringEqualsIgnoreCase` is not), `keystone:userid` matching per
user, `StringLike` wildcards, and three `StringNotEquals` cases that confirm the
AND semantics with multiple roles.
7/7 live grant checks pass with non-owner users from a second project: `Allow`
on `keystone:role` or `keystone:userid` grants exactly the listed read, list,
write and delete actions, users without the role or ID get nothing, and `Deny`
overrides `Allow`.

#### Upgrade notes

None.

**Upstream PRs:** https://github.com/ceph/ceph/pull/67752

### KMS Cache

Adds a secure in-memory cache for SSE-KMS encryption keys retrieved
from Barbican (or other KMS backends), eliminating redundant
round-trips on repeated access to the same encrypted objects. Uses a
new SIEVE-based eviction cache (WebCache) and stores decrypted secrets
in the Linux kernel keyring. Please refer to the Ceph documentation on
how to configure this feature.

#### Related tickets

- cobaltcore-dev/cloud-storage#562
- cobaltcore-dev/cloud-storage#125

#### Behavior change

Repeated SSE-KMS access no longer hits the KMS backend on every
request; decrypted secrets are cached in-memory and in the Linux
kernel keyring. KMS-cache is ON out of the box.

#### Risks

- The cache keeps each key for a TTL (time to live, how long an entry
  stays valid). If an operator deletes or rotates a key in Barbican,
  radosgw uses the cached key until the TTL ends.
- The new async function `async::call_once` and the WebCache are new
  library code. This release is the first to ship them.
- For production workloads, you must tune the cache size and the
  system keyring quota. Refer to the Ceph documentation.

#### Known bugs

The two known bugs have low risk. Neither bug changes stored data or
the result of a request that succeeds. Upstream PR
https://github.com/ceph/ceph/pull/73032 fixes both bugs. The PR is
under review, and this backport does not include it.

##### Slow shutdown (https://tracker.ceph.com/issues/81968)

radosgw shutdown can hang for up to 2 minutes. The TTL reaper is a
background task that removes expired cache entries. At shutdown,
radosgw sends a stop signal to the reaper. If the signal arrives
between the end of the reaper timer and the next reaper step, the
reaper does not see it. That window is very short. By default, the
timer ends once every 10 seconds (the smallest cache TTL).

If the reaper misses the stop signal, the `rgw_exit_timeout_secs` alarm
(default 2 minutes) or the systemd stop timeout ends the process. The
result is a rare slow restart. The valgrind leak report in the tracker
comes from the stuck reaper at exit. Memory does not grow while
radosgw runs.

##### No cache in a daemonized radosgw (https://tracker.ceph.com/issues/82031)

The KMS cache does not work in a daemonized radosgw. A daemonized
radosgw starts without `-f` and moves to the background with `fork()`.
This mode is uncommon. Standard deployment tools (e.g. Rook, cephadm)
start radosgw in the foreground.

If a thread reads a secret that a different thread cached, the read
fails. That request returns `ERR_INTERNAL_ERROR`, and the cache turns
itself off. After that, radosgw does one KMS lookup per request, as
before this feature.

To prevent this bug, start radosgw with `-f`. If you cannot use `-f`,
set `rgw_crypt_s3_kms_cache_enabled = false`.

#### Upgrade notes

Feature flag: rgw_crypt_s3_kms_cache_enabled. Set false to disable
caching entirely and revert to per-request KMS lookups.

**Upstream PRs:** https://github.com/ceph/ceph/pull/61256

### Keystone Project RO/Viewer role + Implicit Deny

Adds two Keystone roles: a project reader (`rgw_keystone_accepted_project_reader_roles`), read-only by default, and an implicit-deny role (`rgw_keystone_implicit_deny_roles`), no access by default. Both can be granted more through bucket policy using `keystone:userid` or `keystone:role`.

#### Related tickets

- cobaltcore-dev/cloud-storage#566

#### Behavior change

Two new options, empty by default:

- `rgw keystone accepted project reader roles` — user is read-only within its project.
- `rgw keystone implicit deny roles` — user has no access without an explicit policy grant.

The most permissive accepted role wins (`member` or `admin` gives full control). A bucket policy naming the user or role can grant more, for that bucket only. Bucket creation and STS `AssumeRole` are always refused for these users.

#### Risks

**blast: availability** — off by default, but it changes how permissions are computed for every Keystone user. A mistake could remove access; no data is at risk.

**conflict: substantive** — tentacle lacks some newer upstream code, so STS, SNS topics and the new unit test needed small manual adaptations. Merged code matches upstream otherwise.

**coverage: strong** — unit tests and live tests against RGW and Keystone pass. They cover read-only and no-access defaults, policy overrides by `keystone:userid` and `keystone:role`, `Deny` precedence and cross-project isolation.

#### Upgrade notes

None. Both options default to empty.

**Upstream PRs:** https://github.com/ceph/ceph/pull/70372

## Bug fixes

### Fix Swift ACL evaluation for Glance image sharing

Fix Swift ACL evaluation with Keystone so Glance images stored in a multi-tenant Swift backend can be shared across projects. Without this fix, accepted shared images are visible to destination projects, but downloading them returns an empty file and fails checksum validation.

#### Related tickets

- cobaltcore-dev/cloud-storage#571
- cobaltcore-dev/cloud-storage#477

#### Behavior change

Authenticated Keystone users can now access containers granted through *:*. S3 requests authenticated through Keystone also honor Swift-style project:user and wildcard ACL entries. Bare role-name ACLs remain intentionally unsupported.

#### Risks

There is no runtime configuration toggle for this behavior. To disable it after rollout, roll back to the previous RGW package/build and restart or roll the RGW daemons. As an immediate mitigation, remove or restrict the affected Swift cross-project or wildcard ACL entries; a package rollback requires no data migration or ACL rewrite.
Authorization behavior is affected, but only for Keystone-authenticated RGW requests using Swift/S3 ACL interoperability. The backport is clean with no data structure change and includes focused unit coverage plus validation in a Swift/Glance environment.

#### Upgrade notes

No configuration, data migration, restart sequencing, or ACL rewrite is needed. Deploy the updated RGW packages and restart/roll the RGW daemons according to the normal upgrade procedure. Existing ACLs take effect automatically.

**Upstream PRs:** https://github.com/ceph/ceph/pull/68795, https://github.com/ceph/ceph/pull/71490

### Fix Existing Build Errors

custom github build process uses -Werror and is failing. These errors are fixed in upstream after release 20.2.4

#### Related tickets

- cobaltcore-dev/cloud-storage#601

#### Risks

fixes warnings that will be treated as errors during build for unit tests

#### Upgrade notes

No configuration, data migration, restart sequencing, or ACL rewrite is needed.

**Upstream PRs:** https://github.com/ceph/ceph/pull/71165, https://github.com/ceph/ceph/pull/71190

### tentacle: cephadm/tests: pre-import tracemalloc to avoid pyfakefs setup race

Fixes an intermittent failure in the cephadm unit test suite that caused
`make check` to fail spuriously. No runtime behaviour changes.

#### Related tickets

- cobaltcore-dev/cloud-storage#627
- ceph/ceph#71189
- ceph/ceph#71163
- https://tracker.ceph.com/issues/79677

#### Behavior change

(What changes for users? Empty if pure internal fix.)

#### Risks

(Stage-B rationale: blast / conflict / coverage. Filled during PR prep.)

#### Upgrade notes

(Operator instructions, if any.)

**Upstream PRs:** https://github.com/ceph/ceph/pull/71189, https://github.com/ceph/ceph/pull/71163

## Persistence and format changes

- rate limit "retry after" header + "rgw_ratelimit_interval" change — `RGWRateLimitInfo 1 -> 2`

## Known bugs

### cephadm: OSD restarts on every reconfiguration (https://tracker.ceph.com/issues/80440)

Affects every cephadm cluster with LVM BlueStore OSDs, including this
release. cephadm compares the keyring file as text, and `ceph-bluestore-tool
prime-osd-dir` rewrites that file in a different format on every OSD
start. The key itself is unchanged, but the text never matches, so
cephadm treats every OSD reconfiguration as a keyring rotation and stops
and restarts the OSD. The tentacle backport
(https://tracker.ceph.com/issues/80804, PR 72033) was merged after the
v20.2.4 tag and is therefore not in this release. It is expected in
20.2.5.

Effect: operations that reconfigure all OSDs, for example adding or
removing a monitor, restart the whole cluster's OSDs one after another.

Workaround: before an operation that triggers a reconfiguration,
overwrite each OSD keyring file with the exact output of `ceph auth get
osd.N` (owner `167:167`, mode `0600`), and reapply it after each OSD
restart.

### Monitor log acknowledgements are lost for daemons on a peon (https://tracker.ceph.com/issues/81604)

Daemons connected to a peon monitor never receive an `MLogAck`, so their
cluster-log queue grows without bound. On the monitors the unresolved
routed requests appear as permanent slow operations.

Two parts combine to produce this. An OSD that boots before it has the
real monmap sends cluster log entries with a zero fsid; the leader drops
them on the fsid check in `LogMonitor::prepare_log` without sending a
reply, so the peon keeps the routed request. The earlier workaround for
tracker issue 54489 (commit `56cb53db963`, "LogMonitor: set no_reply for
forward MLog commands") then suppresses the acknowledgement for every
forwarded log message, not only for that path. Both are present in this
release; the tentacle backport (https://tracker.ceph.com/issues/82683,
PR 73630) is not merged.

The tracker gives no workaround. Restarting an affected daemon clears
its queue, and the queue grows again while the daemon stays connected to
a peon.

### KMS cache

The two known bugs below have low risk. Neither bug changes stored data
or the result of a request that succeeds. Upstream PR
https://github.com/ceph/ceph/pull/73032 fixes both bugs. This backport
does not include it.

#### Slow shutdown (https://tracker.ceph.com/issues/81968)

radosgw shutdown can hang for up to 2 minutes. The TTL reaper is a
background task that removes expired cache entries. At shutdown,
radosgw sends a stop signal to the reaper. If the signal arrives
between the end of the reaper timer and the next reaper step, the
reaper does not see it. That window is very short. By default, the
timer ends once every 10 seconds (the smallest cache TTL).

If the reaper misses the stop signal, the `rgw_exit_timeout_secs` alarm
(default 2 minutes) or the systemd stop timeout ends the process. The
result is a rare slow restart. The valgrind leak report in the tracker
comes from the stuck reaper at exit. Memory does not grow while
radosgw runs.

#### No cache in a daemonized radosgw (https://tracker.ceph.com/issues/82031)

The KMS cache does not work in a daemonized radosgw. A daemonized
radosgw starts without `-f` and moves to the background with `fork()`.
This mode is uncommon. Standard deployment tools (e.g. Rook, cephadm)
start radosgw in the foreground.

If a thread reads a secret that a different thread cached, the read
fails. That request returns `ERR_INTERNAL_ERROR`, and the cache turns
itself off. After that, radosgw does one KMS lookup per request, as
before this feature.

To prevent this bug, start radosgw with `-f`. If you cannot use `-f`,
set `rgw_crypt_s3_kms_cache_enabled = false`.

## Active patches

Cumulative; one row per backport carried in this release.

| Component | Title | Category | Risk |
|---|---|---|---|
| build | Fix Existing Build Errors | fix | low (5) |
| build | tentacle: cephadm/tests: pre-import tracemalloc to avoid pyfakefs setup race | fix | low (6) |
| rgw | Fix Swift ACL evaluation for Glance image sharing | fix | medium (8) |
| rgw | Add Keystone scope information to ops logging | feature | medium (9) |
| rgw | rate limit "retry after" header + "rgw_ratelimit_interval" change | feature | medium (7) |
| rgw | Write Lock Lua Extensions | feature | low (6) |
| rgw | IAM / Bucket Policy: Keystone role and user ID support | feature | low (5) |
| rgw | KMS Cache | feature | medium (9) |
| rgw | Keystone Project RO/Viewer role + Implicit Deny | feature | medium (7) |
