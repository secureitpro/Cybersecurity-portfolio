# Living Off the Land Attacks

Platform: TryHackMe  
Status: Completion not verified

## Problem Addressed

Attackers abuse legitimate system utilities to perform malicious activities. SOC analysts need to distinguish normal administrative activity from suspicious behavior.

## Concepts Covered

- Living off the land binaries (LOLBins).
- Legitimate Windows utilities, including PowerShell, WMI and certutil.
- Process creation logs and parent-child process relationships.
- Behavioral detection and MITRE ATT&CK mapping.
- LOLBAS as a defensive research reference.

## Skills Covered

- Recognizing suspicious use of legitimate system tools.
- Reviewing command-line telemetry and process ancestry.
- Correlating endpoint and network events.
- Distinguishing administrative activity from potential threats.
- Documenting findings and recommending escalation.

## Example Investigation Workflow

1. Review an endpoint alert involving a legitimate system utility.
2. Examine process ancestry, user context and command-line telemetry.
3. Compare activity with approved administrative workflows.
4. Correlate relevant endpoint and network events.
5. Document evidence, confidence and recommended response actions.

This workflow is illustrative. Topics reflect general defensive security concepts rather than independently verified room contents or lab results.

[View the TryHackMe room](https://tryhackme.com/room/livingoffthelandattacks)
