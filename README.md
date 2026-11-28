# CSE363 Network Operation and Management

This repository contains the GNS3 lab project and LaTeX reports for Major Tasks 1 and 2 in the CSE363 course, Computer & AI Engineering Program, Ain Shams University.

## Team

| Name | ID |
|---|---|
| Farida Tawfik Abdou | 2201367 |
| Ferass Ahmed Mostafa | 23P0304 |
| Hisham Mohamed Abdrabelrasoul | 23P0259 |

Submitted to **Dr. Wagdy Anis Aziz** and **Dr. Vivian Saad**.

## Reports

Each report is in its own folder with its LaTeX source and supporting screenshots:

| Report | Source | Compiled PDF |
|---|---|---|
| Major Task 1 — SNMP and Cisco routers | [Task1Report/report.tex](Task1Report/report.tex) | [Task1Report/report.pdf](Task1Report/report.pdf) |
| Major Task 2 — SNMPv3 security and packet analysis | [Task2Report/report.tex](Task2Report/report.tex) | [Task2Report/report.pdf](Task2Report/report.pdf) |

Both reports use a matching, single-column A4 layout with a cover page, university logo, table of contents, combined list of figures and tables, and references.

### Major Task 1

The report covers the host and loopback setup, firewall rule, SnmpB profile, GNS3 topology, SNMPv2c router configuration, system walk, packet capture, and interface notifications.

**Evidence notes:** Assignment step 13's LinkUp bindings screenshot for FastEthernet0/1 was not captured. The available initial LinkUp screenshot identifies FastEthernet0/0 and is not presented as evidence for that step. The assignment specifies WinPcap, while the supplied installed-software screenshot shows Npcap; the report records this discrepancy rather than claiming WinPcap was separately installed.

### Major Task 2

The report covers the SNMPv3 engine ID, views, groups, USER1 and USER2 with SHA authentication and DES privacy, matching SnmpB profiles, read/write tests, and Wireshark evidence before and after configuring privacy keys. The GNS3 and host network setup is inherited from Major Task 1, as directed by the assignment.

## Network Configuration

The Major Task 1 lab uses the following addresses and settings:

- SNMP manager host: `172.16.0.2`
- Cisco router R1: `172.16.0.1/24` on `FastEthernet0/0`
- Trap-test interface: `FastEthernet0/1`
- Read-only community: `public`
- Access control list: `SNMP_ACL`
- SNMP version: SNMPv2c
- Trap destination: `172.16.0.2`
- UDP ports: `161` for requests and responses; `162` for traps

## Building the Reports

Compile each report from its own folder so LaTeX can resolve the local screenshots and, for Task 2, the shared university logo:

```powershell
Set-Location Task1Report
pdflatex report.tex
pdflatex report.tex

Set-Location ..\Task2Report
pdflatex report.tex
pdflatex report.tex
```

The second LaTeX pass resolves the table of contents, figure/table list, and cross-references.

## Repository Layout

```text
Major Task (1)_CSE363 (1).pdf  # Major Task 1 assignment
Major Task2_CSE363.pdf         # Major Task 2 assignment
MTask1/                        # GNS3 topology and project files
Task1Report/                   # Task 1 source and evidence
Task2Report/                   # Task 2 source and evidence
MT1_Portable.gns3project       # Portable GNS3 project
team-task-split.md             # Original planning notes
README.md                      # Project and report guide
```
