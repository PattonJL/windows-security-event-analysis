# Windows Security Event Analysis (SOC-Style Lab)

## Objective
Simulate authentication monitoring by generating Windows Security events and analyzing them like a SOC Analyst.

## Environment
- VirtualBox Windows 10 VM (4GB RAM / 2 CPU / 35GB Disk)
- Advanced Audit Policy enabled

## Events Analyzed
- **4625** Failed logon attempts
- **4624** Successful logons
- **4720** New user created

## Highlights
- Identified repeated authentication failures consistent with brute-force behavior
- Verified successful authentication after failures
- Detected new local account creation (potential persistence technique)

## Screenshots
See `/screenshots`

## Notes
Detailed findings and recommended mitigations are in `/notes/findings.md`
