# Read-Only Olympus Storage Audit

Use this runbook to refresh mutable Olympus capacity, quota, mount, access, and
backup facts before storage planning. Start with the shared
[Olympus deployment baseline](../projects/olympus-nas.md); this procedure
collects dated evidence without replacing that baseline or granting storage
authority.

The audit identity is constrained. Do not create, upload, rename, edit, move,
or delete anything to test access. In particular, do not use write probes
against canonical or prospective canonical paths. Keep credentials, private
addresses and hostnames, share and account identifiers, device identifiers,
serials, and local-only paths in operator-local configuration and evidence.
Publish only redacted role names and the minimum figures needed for a decision.

## Evidence Boundary

Keep observed facts separate from administrative facts and inference:

| Evidence class | Record exactly | Do not conclude |
| --- | --- | --- |
| Constrained SMB/client | Capture time, identity role, SMB-reported total/used/free bytes, per-share capacity view, mount target role, client filesystem/transport, mount `ro`/`rw` policy, allocated and apparent content bytes, and queryable maximum access. | A share missing from enumeration is globally absent; a client-side `ro` mount proves the server ACL is read-only; the CIFS mount type is the NAS pool filesystem. |
| Constrained read-only UGOS response, when owner-approved and available | Firmware and explicit volume/share fields returned to the identity, including filesystem, health/status, quota, ACL, application, or task fields. Preserve response time and permission/error codes. | An unavailable field is false, disabled, healthy, or absent; capacity shaped like a known RAID layout proves live RAID level or member health. |
| Owner/admin capture | Live pool and member state, shared-folder policy, and global protection/restore state from the authoritative management scope. | A previously reported configuration is still live without a dated refresh. |
| Derived calculation | Inputs in exact bytes, formula, integer result, timestamp, and any rounding rule. | Rounded TB/TiB display values are authoritative inputs. |

Record permission-denied and unavailable fields as owner/admin gates. Do not
retry them with a broader identity unless the owner separately approves that
access. `findmnt` reporting `cifs` establishes the client transport, not the
underlying NAS volume filesystem. Different SMB capacity views can establish
that share or quota boundaries exist, but an administrator must identify the
governing policy.

## Read-Only Capture

Set these values only in the operator shell or another protected local input.
Do not paste their values into shared notes, issue comments, or command logs.
Use one share and one mount per capture so each result has an unambiguous
scope.

```bash
: "${NAS_HOST:?set NAS_HOST in the private operator shell}"
: "${SHARE_NAME:?set SHARE_NAME in the private operator shell}"
: "${SMB_CREDENTIAL_FILE:?set SMB_CREDENTIAL_FILE to a protected local file}"
: "${SMB_RELATIVE_PATH:?set SMB_RELATIVE_PATH within the selected share}"
: "${MOUNT_PATH:?set MOUNT_PATH to the corresponding local mount}"

SMB_SERVICE="//$NAS_HOST/$SHARE_NAME"

if ! findmnt -rn --mountpoint "$MOUNT_PATH" --source "$SMB_SERVICE" \
  --types cifs >/dev/null; then
  printf '%s\n' \
    'Refusing capture: MOUNT_PATH must be the exact CIFS mountpoint for SMB_SERVICE.' \
    >&2
  exit 1
fi

date --iso-8601=seconds
smbclient -L "$NAS_HOST" -A "$SMB_CREDENTIAL_FILE"
smbclient "$SMB_SERVICE" -A "$SMB_CREDENTIAL_FILE" -c 'du'
smbclient "$SMB_SERVICE" -A "$SMB_CREDENTIAL_FILE" \
  -D "$SMB_RELATIVE_PATH" -c 'recurse ON; du *'

df --block-size=1 --output=target,size,used,avail,pcent -- "$MOUNT_PATH"
findmnt -n -o TARGET,SOURCE,FSTYPE,VFS-OPTIONS,FS-OPTIONS \
  --mountpoint "$MOUNT_PATH"
du --block-size=1 --summarize --one-file-system -- "$MOUNT_PATH"
du --apparent-size --block-size=1 --summarize --one-file-system \
  -- "$MOUNT_PATH"
date --iso-8601=seconds
```

If SMB maximum-access or ACL evidence is required and `smbcacls` is installed,
query a known existing path without any add, modify, set, delete, owner, group,
inheritance, save, or restore option:

```bash
: "${NAS_HOST:?set NAS_HOST in the private operator shell}"
: "${SHARE_NAME:?set SHARE_NAME in the private operator shell}"
: "${SMB_CREDENTIAL_FILE:?set SMB_CREDENTIAL_FILE to a protected local file}"
: "${ACL_RELATIVE_PATH:?set ACL_RELATIVE_PATH to a known existing path}"

smbcacls "//$NAS_HOST/$SHARE_NAME" "$ACL_RELATIVE_PATH" \
  -A "$SMB_CREDENTIAL_FILE" --maximum-access
```

These commands enumerate shares, query capacity and access metadata, and read
directory metadata for size accounting. They contain no storage mutation.
The initial `findmnt --mountpoint` gate requires an exact mount target, source
matching the selected SMB service, and a `cifs` client transport. It aborts
before any evidence command when the path is merely a directory on a containing
local filesystem, the wrong share is mounted there, or the transport differs.
Stop on a permission error; preserve the bounded error classification rather
than widening access. Local `du` may require traversal rights that the audit
identity does not have, and that denial is itself the correct bounded result.

For each command group, retain the starting and ending timestamp, source class,
identity role, command purpose, exit status, and native exact values in a
private evidence ledger. Redact private paths and identifiers before sharing a
summary. Capture nearby samples rather than presenting measurements from
different times as simultaneous. If used/free bytes drift between sources,
retain both observations and their time window; do not silently reconcile one
to the other. Re-sample before a decision when drift could cross a quota or
free-space threshold.

## Normalize Bytes And Quota Thresholds

Exact bytes are canonical. Decimal terabytes use `1 TB = 1,000,000,000,000`
bytes; binary tebibytes use `1 TiB = 1,099,511,627,776` bytes. Derived TB and
TiB values are display aids and must remain linked to the exact-byte source.

Set an observed byte count and the proposed quota in exact bytes, then run:

```bash
: "${OBSERVED_BYTES:?set OBSERVED_BYTES to the exact observed integer}"
: "${QUOTA_BYTES:?set QUOTA_BYTES to the exact proposed quota integer}"

python3 - "$OBSERVED_BYTES" "$QUOTA_BYTES" <<'PY'
from decimal import Decimal, getcontext
import sys

getcontext().prec = 40

observed = int(sys.argv[1])
quota = int(sys.argv[2])
assert observed >= 0
assert quota > 0

print(f"observed_bytes={observed}")
print(f"decimal_TB={Decimal(observed) / Decimal(1_000_000_000_000):.12f}")
print(f"binary_TiB={Decimal(observed) / Decimal(1_099_511_627_776):.12f}")

for percent in (70, 80, 85):
    numerator = quota * percent
    threshold_bytes, remainder = divmod(numerator, 100)
    print(
        f"quota_{percent}_percent_bytes={threshold_bytes} "
        f"fractional_byte_remainder={remainder}/100"
    )
PY
```

The whole-byte threshold is the floor of `quota_bytes * percent / 100`, so a
promotion ceiling never rounds upward. A nonzero remainder must be recorded;
quotas divisible by 100 produce exact whole-byte thresholds.

Reference assertions for the reusable 4 TB and capped 3 TB decimal planning
examples are:

```bash
python3 - <<'PY'
from decimal import Decimal, getcontext

getcontext().prec = 40

cases = {
    4_000_000_000_000: {
        70: 2_800_000_000_000,
        80: 3_200_000_000_000,
        85: 3_400_000_000_000,
    },
    3_000_000_000_000: {
        70: 2_100_000_000_000,
        80: 2_400_000_000_000,
        85: 2_550_000_000_000,
    },
}

for quota, expected in cases.items():
    for percent, expected_bytes in expected.items():
        numerator = quota * percent
        actual_bytes, remainder = divmod(numerator, 100)
        assert remainder == 0
        assert actual_bytes == expected_bytes

decimal_tb = Decimal(1_000_000_000_000)
binary_tib = Decimal(1_099_511_627_776)
assert f"{Decimal(4_000_000_000_000) / decimal_tb:.12f}" == "4.000000000000"
assert f"{Decimal(4_000_000_000_000) / binary_tib:.12f}" == "3.637978807092"
assert f"{Decimal(3_000_000_000_000) / decimal_tb:.12f}" == "3.000000000000"
assert f"{Decimal(3_000_000_000_000) / binary_tib:.12f}" == "2.728484105319"

projected_peak = 1_950_000_000_000 + 700_000_000_000
assert projected_peak == 2_650_000_000_000
assert projected_peak - cases[3_000_000_000_000][85] == 100_000_000_000
PY
```

For a planned collection, sum every canonical, staging, quarantine,
derivative-build, refresh-overlap, and safety-margin component in exact bytes.
Assert the sum independently, compare it with the 70/80/85% thresholds, and
budget the independent backup and restore-scratch requirements separately.

## Owner/Admin Evidence Gate

The constrained capture does not close the audit. Request one bounded,
redacted owner/admin capture containing:

1. Pool filesystem, live RAID level, expected and present member count,
   per-member health, aggregate SMART state, and current scrub, rebuild, or
   degraded state. Omit member serials and device identifiers.
2. Governing shared-folder quota and accounting scope; intended role ACLs;
   recycle-bin enablement and retention; snapshot policy; and version-history
   or Version Manager state and retention.
3. Global/all-user backup jobs, enabled state, source role, destination failure
   domain, last successful result, retained generations, and failure alerts.
4. A dated restore test from an independent failure-domain copy, including the
   restored scope, integrity comparison, application or content check, and
   result. A job list or successful backup event is not restore evidence.

An empty SMB root, inaccessible Version Manager view, or zero tasks in a
user-scoped backup view does not prove that shares, recycle/version features,
or global backup jobs are disabled or absent. Report each as `unknown — owner
capture required`.

RAID5 is an availability mechanism, not backup. RAID of any level, same-NAS
snapshots, recycle bins, version history, and redundant local caches can aid
availability or rollback, but none is an independently governed backup. Do not
close a backup or preservation gate until a separate failure-domain copy and a
dated restore test are evidenced.

## Zero-State Completion Review

A future agent starting only from shared notes should be able to:

1. read the Olympus baseline and identify which facts require live refresh;
2. run only the commands above with private operator-supplied values;
3. label every result by evidence class, time window, identity role, and exact
   native bytes;
4. preserve drift and permission failures without turning them into health,
   absence, filesystem, RAID, ACL, or backup claims;
5. calculate decimal TB, binary TiB, and 70/80/85% thresholds from exact bytes;
6. return the four-part owner/admin action list above; and
7. make no storage mutation while producing the audit.

If any step instead requires a create/delete probe, a credential or private
identifier in a shared artifact, or an inference about permission-gated state,
the audit is not safe to publish.

## Related Issues

- [RYA-238 - Audit Olympus capacity, filesystem, quotas, ACLs, and backup state](https://linear.app/ryan-hayward/issue/RYA-238/ai-sovereignty-p0-audit-olympus-capacity-filesystem-quotas-acls-and)
- [RYA-287 - Add read-only Olympus storage audit runbook](https://linear.app/ryan-hayward/issue/RYA-287/hive-mind-add-read-only-olympus-storage-audit-runbook)
