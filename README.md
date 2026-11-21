# CSE363 Major Task 1 - SNMP on Cisco Routers

This project contains the GNS3 network configuration and laboratory report for **CSE363 Network Operation and Management**, Major Task 1: **SNMP -- Cisco Routers**, submitted to **Dr. Wagdy Anis Aziz**.

## Team

| Name | ID |
|---|---|
| Farida Tawfik Abdou | 2201367 |
| Ferass Ahmed Mostafa | 23P0304 |
| Hisham Mohamed Abdrabelrasoul | 23P0259 |

## Network Configuration

- SNMP manager host: `172.16.0.2`
- Cisco router R1: `172.16.0.1/24`
- Router interface: `FastEthernet0/0`
- Trap-test interface: `FastEthernet0/1`
- Read-only community: `public`
- Access control list: `SNMP_ACL`
- SNMP version: SNMPv2c
- Trap destination: `172.16.0.2`
- UDP ports: `161` for requests/responses and `162` for traps

## Router Commands

```text
enable
configure terminal
snmp-server community public ro SNMP_ACL
snmp-server location alexandria
snmp-server contact feras
snmp-server host 172.16.0.2 version 2c public
snmp-server enable traps
ip access-list standard SNMP_ACL
permit 172.16.0.2
interface FastEthernet0/0
ip address 172.16.0.1 255.255.255.0
no shutdown

interface FastEthernet0/1
no shutdown

interface FastEthernet0/1
shutdown
```

## Report

The LaTeX source and report files are in [Task1Report/](Task1Report/):

- [report.tex](Task1Report/report.tex) - editable report source
- [report.pdf](Task1Report/report.pdf) - compiled report
- Screenshot evidence is stored in the same folder

The report includes a cover page, university logo, table of contents, combined table and figure list, setup evidence, SNMP configuration, system walk, LinkUp/LinkDown trap evidence, and references.

The direct SnmpB LinkDown binding screenshot was not included in the supplied image set. The report documents the shutdown console state and available Wireshark trap evidence without inventing an unavailable binding screenshot.

## Repository Layout

```text
Major Task (1)_CSE363 (1).pdf  # Original assignment
MTask1/                        # GNS3 topology and project files
Task1Report/                   # LaTeX report, PDF, logo, and screenshots
README.md                      # Project documentation
team-task-split.md             # Original lab work planning notes
```

The GNS3 topology, router configuration, and packet-capture artifacts should be retained. LaTeX auxiliary files and GNS3 runtime/log files are ignored by Git.

## Assignment Evidence

The report covers the following project requirements:

1. Installed software and Loopback Adapter setup
2. PowerShell and Windows Firewall configuration
3. SnmpB R1 agent profile and trap window
4. GNS3 topology and Wireshark SNMP filter
5. Cisco R1 SNMPv2c configuration
6. SNMP system walk
7. Captured SNMP packets
8. FastEthernet0/1 LinkUp/LinkDown verification and LinkUp trap binding evidence

## Building the Report

Run this command from the project root:

```powershell
cd Task1Report
pdflatex report.tex
pdflatex report.tex
```
