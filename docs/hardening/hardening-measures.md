# Linux Hardening Measures and Validation

## 1. Scope

This document describes the security hardening measures
implemented on the Ubuntu Server 24.04.5 LTS endpoint
monitored by Wazuh Agent 002.

All changes were performed in the isolated SOC laboratory.

## 2. SSH Hardening

The SSH service was configured to strengthen remote
administration security.

Implemented settings:

| Setting                | Value |
|------------------------|-------|
| PasswordAuthentication | no    |
| PermitRootLogin        | no    |
| PubkeyAuthentication   | yes   |
| MaxAuthTries           | 3     |

An Ed25519 SSH key pair was generated for administrative access.

Validation:

- SSH access using the public key was successful.
- Password-only authentication was rejected.
- The effective SSH configuration was checked using `sshd -T`.
- Configuration syntax was validated before applying changes.

## 3. Password Quality Policy

The PAM password quality module `pam_pwquality` was
installed and configured.

Implemented requirements:

- Minimum password length: 12 characters.
- At least four character classes.
- Uppercase letters required.
- Lowercase letters required.
- Numbers required.
- Special characters required.
- Password quality enforcement for root password changes.

A controlled test verified rejection of a weak password
and acceptance of a compliant password. The temporary
test account was removed afterwards.

## 4. Firewall Configuration

UFW was enabled with a restrictive default policy.

| Direction | Policy |
|-----------|--------|
| Incoming  | Deny   |
| Outgoing  | Allow  |

Explicit rules:

- Incoming TCP/22 allowed only from `192.168.56.1`.
- Outgoing TCP/1514 allowed to Wazuh Manager
  `192.168.56.10`.

SSH access, Wazuh Agent operation and Suricata service
status were verified after enabling the firewall.

## 5. Automatic Security Updates

The `unattended-upgrades` service was enabled.

The system logs confirmed successful automatic package
update operations from authorized Ubuntu repositories.

## 6. Secure Temporary Filesystems

Separate ext4 logical volumes were created for `/tmp`
and `/var/tmp`.

Both filesystems were configured with:

- `nodev`
- `nosuid`
- `noexec`

The `/dev/shm` tmpfs mount was also configured with
these security options.

The active mount configuration was validated using `findmnt`.

## 7. Filesystem Kernel Module Restrictions

A dedicated configuration file was created at:

`/etc/modprobe.d/portfolio-cis-35509.conf`

Restrictions were configured for the available and
relevant modules:

- ceph
- cifs
- exfat
- gfs2
- nfsd

The effective configuration was checked using
`modprobe -c`, and loaded module status was reviewed
using `lsmod`.

Some CIS checks remain unresolved because certain
filesystem names are unavailable as independent modules
or are built into the running kernel. These limitations
are documented in the SCA assessment rather than
bypassed with unsupported configuration changes.

## 8. Validation and Evidence

The hardening measures were validated using configuration
checks, service status checks, authentication tests and
Wazuh SCA results.

Related screenshots are available in the repository's
evidence directory.

## 9. Conclusion

The Linux endpoint received several practical security
hardening improvements covering remote access, password
policy, network filtering, automatic updates and temporary
filesystem protections.

The measures were validated without compromising the
operation of the Wazuh Agent and Suricata services.
