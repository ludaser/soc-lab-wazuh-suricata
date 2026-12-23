# Security Configuration Assessment — CIS Ubuntu 24.04 LTS

## 1. Objective

This report evaluates the security configuration of the Linux endpoint before and after the implementation of hardening measures.

The assessment was performed using Wazuh Security Configuration Assessment (SCA) and the CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0.

## 2. Assessment Scope

| Property | Value |
| --- | --- |
| Endpoint | Ubuntu Server 24.04.5 LTS |
| Wazuh Agent ID | 002 |
| Policy | CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0 |
| Total controls | 279 |

## 3. Initial Assessment

The initial assessment produced the following results:

| Status | Controls |
| --- | ---: |
| Passed | 115 |
| Failed | 147 |
| Not applicable | 17 |
| Compliance | 43% |

This baseline identified configuration weaknesses and provided a reference for subsequent hardening.

## 4. Post-Hardening Assessment

The latest assessment, completed on December 23, 2026, produced:

| Status | Controls |
| --- | ---: |
| Passed | 124 |
| Failed | 144 |
| Not applicable | 11 |
| Compliance | 46% |

The final result represents an improvement of three percentage points compared with the initial assessment.

The number of passed controls increased by nine, while failed controls decreased by three. Six controls changed to not applicable.

## 5. Comparison

| Metric | Initial | Final | Difference |
| --- | ---: | ---: | ---: |
| Passed | 115 | 124 | +9 |
| Failed | 147 | 144 | -3 |
| Not applicable | 17 | 11 | -6 |
| Compliance | 43% | 46% | +3 percentage points |

The assessment indicates measurable improvement, although several controls remain unresolved.

The percentage change should be interpreted alongside the individual control results and changes in applicability.

## 6. Verified CIS Improvements

The following controls were verified as passed after the corresponding hardening changes:

### Temporary filesystems

- CIS controls 35510–35513: `/tmp` separate partition and `nodev`, `nosuid`, `noexec`.
- CIS controls 35524–35527: `/var/tmp` separate partition and `nodev`, `nosuid`, `noexec`.
- CIS control 35517: `noexec` enabled on `/dev/shm`.

These results were confirmed in the Wazuh SCA dashboard.

## 7. Remaining Technical Finding — CIS Control 35509

Control 35509 checks whether unused filesystem kernel modules are unavailable.

The assessment checks multiple module names, including:

`afs`, `ceph`, `cifs`, `exfat`, `ext`, `fat`, `fscache`, `fuse`, `gfs2`, `nfs_common`, `nfsd` and `smbfs_common`.

The Linux kernel used by this endpoint does not expose all these names as independent loadable modules.

Validation identified:

- Some modules are not present in the running kernel.
- `fat` and `fuse` are built into the kernel.
- Several available modules have been restricted using `install /bin/false` and blacklist directives.
- No listed modules were shown as loaded by the `lsmod` check.

The CIS control remains failed because its automated checks expect specific `modprobe` output for every listed name.

### Technical decision

The remaining failure was not bypassed by applying unsupported rules or disabling filesystem functionality required by the operating system.

It is retained as a documented technical exception requiring kernel-specific assessment.

## 8. Limitations

- SCA results depend on the installed kernel and the exact policy checks.
- A failed automated check does not always mean that an exploitable weakness exists.
- Not-applicable results can change between scans.
- The overall compliance percentage should not be interpreted as a complete measurement of system security.

## 9. Conclusion

The hardening process improved the measured CIS compliance score from 43% to 46%.

The assessment also confirmed the successful implementation of several filesystem security controls.

Remaining findings were retained for transparent technical review rather than being artificially marked as compliant.

The report demonstrates a measurable, evidence-based hardening process and documents the limitations of automated compliance assessment.
