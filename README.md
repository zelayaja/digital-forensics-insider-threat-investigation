# Digital Forensics – Insider Threat Investigation

## Project Overview

This project was completed as part of CS 473: Digital Forensics at Oregon State University in March 2026. A team of five students conducted a forensic examination of a Windows disk image to investigate suspected unauthorized access to confidential company information and potential data exfiltration through removable storage devices.

## Investigation Objectives

- Reconstruct suspicious user and system activity.
- Investigate unauthorized access to sensitive project files.
- Identify removable storage device connections.
- Examine authentication and account management events.
- Recover and analyze relevant email communications.
- Correlate forensic artifacts to assess potential data exfiltration.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Autopsy | Disk image and artifact analysis |
| FTK Imager | Forensic image examination and evidence preservation |
| Registry Explorer | Windows Registry analysis |
| ShellBags Explorer | Folder navigation and removable storage analysis |
| Event Log Explorer | Windows security and system log analysis |
| Microsoft Excel | Incident timeline reconstruction |

## Investigation Methodology

1. Forensic evidence acquisition and preservation
2. Windows Registry analysis
3. ShellBag artifact analysis
4. Windows Event Log analysis
5. Application execution and Prefetch analysis
6. Email artifact recovery and analysis
7. Event correlation and timeline reconstruction
8. Forensic reporting

## Key Findings

The investigation identified several indicators consistent with a potential insider threat:

- Access to project directories outside the user's authorized scope.
- Multiple removable USB storage device connections.
- Recovered unsent emails discussing sensitive company information and file copying.
- Execution of utilities associated with bulk file copying.
- Evidence of project directory interaction on removable storage.

Correlation of these artifacts supported the conclusion that unauthorized data acquisition and potential data exfiltration likely occurred.

## Project Deliverables

- [Forensic Investigation Report (PDF)](reports/CS%20473%20DF_%20Final%20Project.pdf)
- [Incident Timeline (CSV)](timeline/DF_Final_Timeline%28Sheet1%29.csv)

## Skills Demonstrated

- Digital forensics
- Security event log analysis
- Insider threat investigation
- Endpoint investigation
- Evidence preservation
- Incident timeline reconstruction
- Artifact correlation
- Technical report writing
- Collaborative investigation

## My Contributions

As a member of a five-person investigative team, I contributed across multiple stages of the forensic investigation, including:

- Examining a Windows forensic disk image using industry-standard forensic tools.
- Analyzing Windows Event Logs, registry artifacts, ShellBags, and USB device connection records.
- Reviewing email artifacts, application execution records, and suspicious user activity.
- Correlating evidence from multiple artifact sources to reconstruct a chronological incident timeline.
- Evaluating indicators of unauthorized access, insider threats, and potential data exfiltration.
- Documenting investigative methodologies, findings, supporting evidence, and forensic limitations.
- Collaborating on the development of the final 21-page expert-witness report.

This project provided hands-on experience throughout the digital forensic investigation lifecycle, from evidence examination to analysis and final reporting.

## Investigation Limitations

The investigation was limited to the provided forensic disk image. Individual artifacts do not independently establish that data exfiltration occurred. Findings were developed through correlation of multiple evidence sources.

## Disclaimer

This project was conducted in an academic environment for educational purposes. It was completed collaboratively and does not represent an investigation conducted for a real-world client.
