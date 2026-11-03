# CSE363 Network Operation and Management: Team Task Split

Neither brief names the team members, so they are labeled Member 1, 2 and 3. Each project is split by its required screenshots (12 per project, 4 per person), keeping each person's steps contiguous so the lab state can be handed over cleanly.

## Major Task 1: SNMP on Cisco Routers

| Member | Steps | Screenshots to deliver |
|---|---|---|
| **1: Setup and manager** | Part 1 (install software, loopback adapter, PowerShell config, firewall rule) and Part 2, step 3 (R1 agent profile) | Q1 Programs and Features, Q5 loopback PowerShell, Q6b firewall PowerShell, Part 2 Q3 SnmpB Agent Profiles |
| **2: Router and initial SNMP** | Part 2, step 4 (Traps tab), and Part 3, steps 1-10 (build topology, start capture, configure R1, initial traps, walk) | Part 2 Q4 Traps window, step 6 router console, step 9 initial traps, step 10 SnmpB Tree walk result |
| **3: Traps and Wireshark** | Part 3, steps 11-16 (Wireshark capture, e1/0 up and down, trap inspection) | Step 11 Wireshark SNMP packets, step 13 LinkUp bindings, step 15 LinkDown bindings, step 16 Wireshark detail of the last trap |

Step 16 doesn't explicitly ask for a screenshot, but it's the natural fourth item for Member 3, so it's worth capturing one.

## Major Task 2: SNMPv3 Security

| Member | Steps | Screenshots to deliver |
|---|---|---|
| **1: Router-side config** | Part 2, steps 1-9 (engine ID, views, groups, users), then Part 3, steps 1-4 (SnmpB USM profile for USER1) | R1 console (step 3), `show snmp group` (step 8), `show snmp user` (step 9), USER1 USM profile (step 5) |
| **2: Agent profiles and read/write test** | Part 3, step 5 (USER2 USM profile), steps 6-13 (agent profiles R1USER1 and R1USER2, walk, set sysContact and sysLocation, repeat walk) | USER2 USM profile, R1USER1 agent profile, R1USER2 agent profile, walk with R1USER1 (step 10), second walk after the set (step 13) |
| **3: Read-only test and Wireshark** | Part 3, steps 14-15 (USER2 set attempt), and Part 4 (capture, GetBulk, add users to Wireshark's SNMP Users table, decrypt) | Failed set with USER2 (step 15), Wireshark privKey Unknown (Part 4 step 3), Wireshark decrypted messages (Part 4 step 6) |

Member 2's list comes to five items, so the counts are 4 / 5 / 3 on paper. To make it exactly 4 / 4 / 4, have Member 2 hand the step 13 walk screenshot to Member 3, who is already running the lab for steps 14-15. Alternatively, keep it as is, since Member 2 has the lightest router work.

## Practical Notes

- **Shared lab state:** Both projects run on one GNS3 topology (R1, Loop1 at 172.16.0.1 and 172.16.0.2). Each member should either run their steps on a PC with the previous steps already replayed, or the team can do a screen-share where each member drives their own segment.
- **Order of work:** Task 1 Member 1's setup must finish first, then Task 1 Member 2's router config, because Task 2 reuses that topology and the same loopback and SnmpB setup.
- **Contact name:** Task 1 step 7 and Task 2 step 11 ask for "your name" as the sysContact. Agree on which member's name goes in, since only one person's name will appear in the router config.
