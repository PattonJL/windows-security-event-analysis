# Windows Security Event Analysis Lab

## Objective
Generate and analyze Windows Security logs to simulate SOC authentication monitoring.

## Tools
- Windows 10 VM (VirtualBox)
- Windows Event Viewer
- Advanced Audit Policy

## Events Collected
- 4625 - Failed Logon
- 4624 - Successful Logon
- 4720 - User Account Created

## What I Observed
### 4625 (Failed Logons)
- Pattern: Multiple failed login attempts for the same user account from a single source within a short window of time.
- Why it matters: This behavior is consistent with a brute-force and could indicate an external attacker attempting to gain unauthorized access.
- What I would do next: Check the firewall and network logs to identify the source IP, check if the same IP is targeting other accounts, temporarily block the source, and enforce account lockout or password reset, if needed.

### 4624 (Successful Logon)
- Pattern: A successful login event occurred shortly after several failed login attempts for the same account.
- Why it matters: This could indicate that an attacker successfully guessed the password or that a legitimate user eventually authenticated, requiring validation.
- What I would do next: Verify whether the login source, device, and time are consistent with normal user behavior and confirm with the user if the activity was legitimate.

### 4720 (New Local User)
- Pattern: A new local user account was created on the system outside of normal provisioning processes.
- Why it matters: Unauthorized account creation can indicate persistence being established by an attacker or misuse of administrative privileges.
- What I would do next: Identify who created the account, review their permissions, disable the account, if unauthorized, and audit for additional changes made around the same time.

## Mitigation / Recommendations
- Account lockout policy
- MFA where possible
- Alerting on abnormal login spikes
- Alerting on new local admin/user creation 