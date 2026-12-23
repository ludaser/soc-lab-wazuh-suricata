# SOC Investigation 02 — Windows Account and Privilege Changes

## 1. Objective

Investigate the creation of a local Windows user account and its subsequent addition to the local Administrators group.

## 2. Scope

| Property | Value |
| --- | --- |
| Endpoint | Windows 10 Home 22H2 |
| Wazuh Agent ID | 001 |
| Account created | soclab_admin_test |
| Account SID suffix | 1006 |
| Group modified | Administrators |

The activity was performed intentionally as part of the controlled laboratory scenario.

## 3. Evidence and Timeline

Two relevant Windows Security events were identified:

| Event ID | Description | Wazuh rule | Level |
| --- | --- | --- | --- |
| 4720 | User account created | 60109 | 8 |
| 4732 | Member added to a security-enabled local group | 60154 | 12 |

The events were recorded on December 18, 2026.

- Event 4720: 10:53:53 CET.
- Event 4732: 10:56:08 CET.

Both events identify the same account SID suffix (`1006`) and the same initiating user (`david`) and logon session.

The account was added to the local Administrators group approximately two minutes and fifteen seconds after creation.

## 4. Analysis

The event sequence confirms that a local account was created and subsequently granted membership in the Administrators group.

The matching account SID establishes that both events refer to the same newly created account.

The activity was generated intentionally for the laboratory scenario. It demonstrates how account creation and privilege changes can be monitored centrally.

## 5. MITRE ATT&CK Mapping

- **T1136.001 — Create Account: Local Account.**
- **T1098 — Account Manipulation.**

These mappings describe the observed account-management behavior and do not imply malicious intent.

## 6. Recommendations

- Monitor Windows events 4720 and 4732.
- Review unexpected additions to privileged groups.
- Apply least-privilege principles.
- Investigate accounts created outside approved administrative procedures.
- Maintain an inventory of authorized privileged accounts.

## 7. Conclusion

Wazuh successfully detected local account creation and subsequent administrator-group membership changes.

The correlation of event IDs, account SID, initiating user and logon session provides useful context for a SOC investigation.
