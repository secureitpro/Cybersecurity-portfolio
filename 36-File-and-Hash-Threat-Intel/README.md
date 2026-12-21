# File and Hash Threat Intel

Platform: TryHackMe  
Status: Completion not verified

## Problem Addressed

SOC analysts need to assess suspicious files and identify known malware using file metadata, cryptographic hashes and threat intelligence sources.

## Concepts and Tools

- MD5, SHA-1 and SHA-256 file hashes.
- File reputation and malware indicators.
- Threat intelligence platforms such as VirusTotal and MalwareBazaar.
- Safe handling of suspicious files and sensitive information.

## Skills Covered

- Understanding file hashes as indicators of compromise.
- Checking hash reputation against threat intelligence sources.
- Interpreting malware detection results and file metadata.
- Correlating findings with endpoint telemetry.
- Documenting evidence and assessing confidence before escalation.

## Example Investigation Workflow

1. Obtain the suspicious file's hash from authorized endpoint telemetry.
2. Search trusted reputation sources using the hash.
3. Review detection results, file metadata and related indicators.
4. Correlate findings with internal events and assess potential impact.
5. Document findings and escalate according to incident response procedures.

Avoid uploading confidential files to public analysis services. A clean reputation result does not prove a file is safe.

This workflow is illustrative and does not represent verified lab results.

[View the TryHackMe room](https://tryhackme.com/room/fileandhashthreatintel)
