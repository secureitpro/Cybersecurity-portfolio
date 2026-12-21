# SOC Investigation Report Template

Use this template after completing an authorized training investigation. Replace each placeholder with actual lab evidence. Do not mark a project complete until the investigation and report are finished.

## Case overview

- Case name:
- Platform and lab:
- Status: In progress / Completed
- Alert or investigation objective:
- Date and time zone:
- Affected asset or account (sanitized):
- Initial severity:

## Executive summary

Summarize the observed activity, classification, scope, confidence, and potential impact in two to four sentences. Separate confirmed findings from suspected activity.

## Data sources and tools

List the SIEM, endpoint telemetry, event logs, network captures, or other evidence sources used. Record tools and versions when available. Note gaps in telemetry.

## Investigation timeline

| Time (UTC or stated zone) | Observed activity | Evidence reference |
| --- | --- | --- |
| [time] | [event] | [log or screenshot] |

## Investigation and evidence

Describe the investigative steps, why each step matters, and the findings.

| Step | Query, filter, or action | Observed result |
| --- | --- | --- |
| 1 | [query] | [result] |

Include sanitized screenshots or excerpts where permitted. Capture your actual queries, not examples you did not execute.

## Indicators and threat context

| Indicator type | Sanitized value | Source | Assessment |
| --- | --- | --- | --- |
| [IP, hash, domain, process] | [value] | [source] | [malicious, suspicious, benign, unknown] |

Record the basis for each assessment. Reputation alone does not establish compromise.

## MITRE ATT&CK mapping

| Technique | Evidence supporting the mapping |
| --- | --- |
| [ID and name] | [observation] |

Leave this section blank if evidence does not support a mapping.

## Classification, scope and impact

- Disposition: True positive / False positive / Inconclusive
- Severity and rationale:
- Confirmed affected assets:
- Suspected affected assets:
- Potential impact:
- Confidence and unresolved questions:

## Containment and remediation

Separate actions performed in the lab from recommendations. Describe approval requirements, evidence preservation, proposed countermeasures, and validation steps.

## Escalation and handover

- Incident or ticket reference (simulated):
- Owner or escalation destination:
- Current status:
- Outstanding tasks:
- Next recommended action:

## Lessons and detection improvements

Identify improvements to detection rules, data coverage, alert tuning, or investigation workflow. Describe the validation approach before proposing production changes.

## References and data handling

Include the lab link and permitted evidence references. Remove confidential information, credentials, personal data, and employer artifacts before publishing.
