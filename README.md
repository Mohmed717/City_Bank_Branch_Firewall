# City Bank Branch Firewall Project

An HCIA-Security graduation project developed as a Huawei eNSP firewall lab with NTI. The project demonstrates a segmented bank-branch network, least-privilege traffic controls, verification evidence, and clear documentation of simulator limitations.

## Project highlights

- Segmented branch traffic across Teller, Back Office, ATM, Customer Wi-Fi, CCTV, DMZ, and Untrust zones.
- Designed 16 security-policy rules with a default-deny posture, permitting only required application flows.
- Configured destination NAT for the public-facing WEBBANK lab server and source NAT for selected internal networks.
- Enabled and documented firewall defenses including SYN/UDP/ICMP flood protection, port-scan and IP-sweep detection, IP-spoofing protection, blacklist, and FTP inspection.
- Validated policy behavior using traffic tests and firewall hit counters, and documented evidence, limitations, and verification workarounds.

## Project file

`City_Bank_Branch_Firewall_Project.pptx` contains the project presentation, validation evidence, simulator limitations, and configuration appendices.

## Scope and safety

This is an educational simulation and not a production firewall configuration or security assessment. Network addresses, systems, policies, and test results are part of the lab scenario. Some eNSP features are not fully simulated; the presentation identifies what was verified and what was documented only.
