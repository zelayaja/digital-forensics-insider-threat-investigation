
# Forensic Investigation Timeline

## Overview

This timeline documents 36 events identified during a digital forensic investigation of a Windows disk image involving suspected insider threats, unauthorized file access, and potential data exfiltration.

The timeline was developed by correlating timestamps and evidence recovered from multiple forensic artifact sources.

## Timeline File

[View the Full Forensic Timeline (CSV)](DF_Final_Timeline%28Sheet1%29.csv)

## Timeline Structure

| Column | Description |
|---|---|
| Date | Recorded date of the event |
| Time | Recorded time of the event |
| Artifact Source | Origin of the forensic evidence |
| Event ID / Type | Windows Event ID or activity classification |
| Account / Serial Number | Associated user account or device identifier |
| Description | Summary of the observed activity |
| Significance | Investigative relevance of the event |

## Evidence Sources

- Windows Security Event Logs (Security.evtx)
- Windows Registry (USBSTOR)
- ShellBag artifacts (UsrClass.dat)
- Recovered email messages
- Web history and download artifacts
- Recent document artifacts

## Key Events

- User account creation and authentication activity.
- Requests for access to confidential project files.
- Indicators of access beyond authorized permissions.
- Connections and disconnections of removable USB devices.
- Recovered unsent emails discussing sensitive information.
- Project directory access on removable storage.
- Activity consistent with potential bulk file transfers.

## Investigation Period

August 30, 2024 – March 13, 2025

The primary suspicious activity occurred between March 4 and March 13, 2025.

## Purpose

The timeline supports the reconstruction of user activity, correlation of forensic evidence, identification of suspicious behavior, and assessment of potential data exfiltration.

## Limitations

The timeline reflects artifacts recovered from the provided forensic image. Missing, deleted, or overwritten records may result in gaps.

Individual events do not independently establish that data exfiltration occurred. Investigative conclusions require correlation across multiple evidence sources.

## Related Documentation

- [Full Investigation Report](../reports/CS%20473%20DF_%20Final%20Project.pdf)
- [Return to Project Overview](../README.md)
