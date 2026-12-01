# CLYSO test report — cobaltcore-storage v20.2.4-fasttrack-1

Ceph version (build SHA): `ceph version 20.2.4-69-gb9c38967569 (b9c38967569f7c87d23f091265d410e44ed969bc) tentacle (stable)`

## Production / dashboard observations

- Tests carried out on CLYSO's S3 production service.
- Rollout was smooth.
- Dashboards showed no issues.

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

## Unit tests

Passed

## Teuthology

- Running as successfully as the upstream tests.

## Rook

- Semi-automated Minikube Rook installation connected to Keystone and
  Barbican: tests passed.
- Small-scale SSE-KMS benchmarks using k6: passed.

## Out of scope (covered by SAP)

- Large-scale Ceph cluster tests
- Scalability tests
- Benchmarks
- Additional regression tests of the new features

## Operational guidance (from announcement)

Please be kindly reminded to ensure you have a backup before roll-out.
While the software is designed for high reliability and performance,
please note that CLYSO does not provide a guarantee against data loss.
Data integrity and regular backups remain the sole responsibility of
the customer.
