# Linux Security Hardening

This section documents the security hardening applied to the Ubuntu 24.04.5 LTS endpoint.

## Implemented measures

- SSH public-key authentication.
- SSH password authentication disabled.
- Root SSH login disabled.
- Password quality policy using PAM and pam_pwquality.
- UFW firewall configuration.
- Automatic security updates.
- Secure mount options for `/tmp` and `/var/tmp`.
- Secure mount options for `/dev/shm`.
- Kernel filesystem module restrictions.

## Security assessment

Security Configuration Assessment (SCA) was performed using the CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0.

The initial and post-hardening results, remaining findings and justified technical exceptions are documented separately.

## Documentation

- [Hardening measures and validation](hardening-measures.md)
- [SCA assessment and results](sca-assessment.md)

## Important

Not every CIS control was remediated. Remaining findings must be interpreted in the context of system compatibility, operational requirements and security impact.

All security changes were performed in a controlled virtual laboratory environment. Configuration backups and validation checks were used where appropriate.
