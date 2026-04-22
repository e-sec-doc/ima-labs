# Entra ID IAM Mini-Lab: Group-based SSPR + MFA (Security Defaults)

## Goal
Demonstrate basic IAM controls in Microsoft Entra ID: create users, manage group membership, scope SSPR to a security group, and require MFA using Security Defaults.

## Environment
- Microsoft 365 trial tenant
- Conditional Access: not available in this tenant due to licensing

## What I did
1. Created users: `test.user1`, `test.user2`
2. Created security group: `IAM-Lab-Group`
3. Added `test.user1` to `IAM-Lab-Group`
4. Enabled SSPR for **Selected** users and targeted `IAM-Lab-Group`
5. Enabled **Security Defaults** and confirmed MFA registration prompt for `test.user1`

## Evidence (screenshots)
- `sspr-targeting.png` (SSPR set to Selected + group targeted)
- `group-membership.png` (IAM-Lab-Group showing test.user1 membership)
- 'MFA-securitydefaults' (Shows MFA setup)

## Key takeaways
- What I configured: Group-scoped SSPR + baseline MFA using Security Defaults.
- What it changes for users/admins: Reduces admin password reset workload; adds stronger sign-in protection via MFA.
- Real-world risk/gotcha: SSPR can be abused if recovery methods are compromised (e.g., SIM swap); group membership must be controlled to avoid expanding SSPR to unintended users.

## Concepts (SSO vs MFA vs Conditional Access)
- SSO: One login session allows access to multiple approved apps without repeated sign-in.
- MFA: Adds an extra verification factor beyond the password.
- Conditional Access: Policy-based controls that can require MFA or block access based on context (user/group, app, device, location, risk).
- Security Defaults vs CA: Security Defaults is a baseline; CA is more flexible and granular.
- Licensing: Security Defaults is included; CA typically requires Entra ID P1/P2.
