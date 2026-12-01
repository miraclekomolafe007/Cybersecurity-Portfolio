# Cybersecurity Portfolio

Short write-ups from my cybersecurity practice exercises: risk and compliance documents, SQL filtering for security investigations, Linux commands and Wireshark filters. The documents are PDFs in this repository.

## Risk, compliance and reporting

| Document | What it is |
|---|---|
| [Controls Assessment](Controls%20Assessment.pdf) | Reviews the assets an IT department manages and lists which administrative and technical controls need to be implemented, with the type and priority of each. |
| [Compliance Checklist](Compliance%20Checklist.pdf) | Checks which regulations apply to the organization (for example FERC-NERC and GDPR) and what each requires. |
| [Stakeholder Memorandum](Stakeholder%20Memorandum.pdf) | An internal IT audit memo for the fictional company Botium Toys: scope, goals, critical findings and recommendations (August 2023). |
| [Vulnerability assessment report](Vulnerability%20assessment%20report.pdf) | Assesses a database server's access controls, guided by NIST SP 800-30 Rev. 1 (September 2023). |

## Hands-on technical exercises

| Document | What it is |
|---|---|
| [Applying Filters to SQL Queries](Applying%20Filters%20to%20SQL%20Queries.pdf) | Uses `SELECT` with filters to find employee and device records during a security investigation. |
| [Utilizing Linux commands](Utilizing%20Linux%20commands.pdf) | Navigating, creating, moving and managing files and directories in the Linux command line. |
| [Utilization of filters in Wireshark](Utilization%20of%20filters%20in%20WireShark%20Packet%20Sniffer.pdf) | Uses Wireshark display filters such as `tcp.port`, `ip.dst`, `ip.addr` and `eth.addr` to inspect packets. |

## More of my work

For infrastructure and networking labs with code and packet captures, see my [Azure Virtual WAN lab](https://github.com/miraclekomolafe007/vwan-p2s-entra-group-pools) and [Azure private batch release lab](https://github.com/miraclekomolafe007/azure-private-batch-release-lab), or read the write-ups on [Medium](https://medium.com/@miraclekomolafe007).

For a hands-on security project, see my write-up on a [cloud honeypot with Microsoft Sentinel](https://medium.com/@miraclekomolafe007/cloud-honeypot-tracking-live-global-cyber-attacks-with-microsoft-sentinel-0182aa472d24), which collects real attack attempts against an exposed Azure VM and maps them.
