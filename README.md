# Cybersecurity Project Letter

## Cybersecurity Development Journal | Updated December 22, 2026

**Ayobami Odulaja**  
Cybersecurity Analyst | SOC Operations | Python Automation | Cloud and Linux Security

[LinkedIn](https://www.linkedin.com/in/ayobami-o-077004152) · [TryHackMe](https://tryhackme.com/p/odulajaayobami) · [GitHub Projects](https://github.com/Ayobami-Hash-AI?tab=repositories)

## Quick overview for recruiters

I am a cybersecurity professional with experience in security monitoring, threat investigation, incident documentation, and Windows and Linux environments. I combine an honours diploma in cybersecurity with an MBBS and clinical experience, bringing practical knowledge of healthcare workflows, sensitive information, and time-critical decisions. My focus is security operations, automation, network defense, and cloud and identity security, with a long-term interest in healthcare cybersecurity.

My current CV records a **Security Operations Center Analyst L1** role at **Brookes Automation (September 2026–present)**, following a **Security Analyst Internship (December 2025–August 2026)**. My work includes Microsoft Sentinel alert monitoring, Microsoft Defender endpoint triage, traffic and phishing investigation, and ServiceNow documentation. The projects below provide separate evidence of my independent and training-based work.

## November 2026 — Current Development Update

### Python security automation

My [MedSecure Python Security Automation](https://github.com/Ayobami-Hash-AI/MedSecure-Python-Security-Automation) project has progressed beyond the initial log parser. The repository now documents five completed milestones:

- Parse timestamped synthetic authentication events, validate IPv4 addresses, and group failures by source.
- Detect five or more failed attempts from one IP within a sliding 60-second window.
- Generate structured JSON incident reports with identifiers, timestamps, severity, and investigation status.
- Cover detection and reporting with nine automated tests.
- Package the application in a non-root Docker container and configure GitHub Actions for tests, image builds, and a container smoke test.

This is an on-demand learning prototype. Native Linux log-format support, continuous monitoring, and repeat-alert deduplication remain development goals. A threshold alert requires investigation; it does not establish that an attack occurred.

### MedSecure infrastructure and segmentation

My [MedSecure SOC Home Lab](https://github.com/Ayobami-Hash-AI/Med-Secure) documents a Hyper-V environment with pfSense, four private internal network switches, five firewall interface assignments, and configured internal gateway addresses. Ubuntu Desktop installation and boot are documented.

The next steps are to verify the Ubuntu guest network configuration and pfSense management access, then validate firewall policies. Windows infrastructure, centralized telemetry, and the wider SOC stack remain planned work rather than a completed deployment.

### Project evidence

| Project | Work demonstrated | Current scope |
|---|---|---|
| [MedSecure Python Security Automation](https://github.com/Ayobami-Hash-AI/MedSecure-Python-Security-Automation) | Python, event correlation, JSON reporting, tests, Docker, GitHub Actions | Five milestones documented as complete; further development ongoing |
| [MedSecure SOC Home Lab](https://github.com/Ayobami-Hash-AI/Med-Secure) | Hyper-V, pfSense installation, interface mapping, segmented network design, Ubuntu deployment | Firewall installed; segmentation and management validation in progress |
| [Networkwalks lab setup and Wireshark exercises](https://github.com/Ayobami-Hash-AI/-NETWORKWALKS-AYOBAMI-B084-WK1-PM1-CYBERSECURITY-LAB-SETUP) | VirtualBox, Kali Linux, NAT and static addressing, connectivity checks, traffic analysis | Documented guided lab exercises |
| [Linux Administration and Security](https://github.com/Ayobami-Hash-AI/Linux-Administration-and-Security) | Linux administration practice and user-creation documentation | Ongoing practical learning |
| [TryHackMe Simulations](https://github.com/Ayobami-Hash-AI/THM-SIMULATIONS) | Guided security investigations and incident write-ups | Training-based practice |
| [Python exercises](https://github.com/Ayobami-Hash-AI/Python) | Programming practice and structured problem-solving | Ongoing learning |
| [AI Projects](https://github.com/Ayobami-Hash-AI/AI-Projects) | AI-assisted application development, including Quiz Rally | Contribution, validation, and limitations documented per project |

Additional training projects include Active Directory users, groups, organizational units, permissions and Group Policy, plus FortiGate network segmentation and firewall exercises. These are lab skills, separate from production administration claims.

### Healthcare and AI experience

My ICU experience, Canadian first-response work, clinical administration, and rehabilitation volunteering strengthen my approach to documentation, escalation, confidentiality, and multidisciplinary communication. I have experience with Accuro and OSCAR workflows and exposure to PointClickCare, alongside OHIP verification and vaccination inventory work.

I also contribute to AI training and evaluation, including text-to-image and voice-to-text assignments and clinical reasoning tasks involving synthetic information. This work develops instruction adherence, error identification, structured feedback, and traceable reasoning. Client materials and confidential task content are not included in this public journal.

### Certifications and training added to this update

- **CompTIA Security+ ce** — passed October 1, 2026; credential valid through October 2029.
- **Qualys Certified Specialist — Vulnerability Management Detection and Response (VMDR)** — issued October 2026; valid through October 2028.
- **Qualys Certified Specialist — PCI Compliance** — issued October 2026; valid through October 2028.
- **HIPAA for Administrators — OSHAcademy** — completed October 26, 2026; two-hour training course.

My existing credentials include ISC2 CC, Microsoft Azure Fundamentals (AZ-900), and Fortinet NSE 1 and NSE 2. Course completions, learning badges, and certifications are identified separately in the credential sections below.

**CySA+ status:** Earlier entries recorded an October 31, 2026 exam appointment. An outcome has not been confirmed for this update, so CySA+ is not listed as an earned certification.

### Current priorities

1. Extend the Python detector with more robust parsing, error handling, and deduplication.
2. Verify MedSecure management connectivity and test least-privilege firewall policies.
3. Continue SOC investigations, Linux administration, and evidence-based incident reporting.
4. Develop Microsoft security monitoring, identity, networking, and cloud skills; SC-200, CCNA, and ITIL remain planned credentials.
5. Participate in BSides Ottawa as a scheduled volunteer on November 19–20, 2026.

**Reading guide:** The sections below preserve earlier development notes and dated TryHackMe records. Historical plans and platform statistics describe their recorded dates; this overview states the current project scope.

---

## October 2026 — Archived Development Update

**North star: healthcare cybersecurity.** My immediate work in SOC analysis, Linux, scripting, cloud security, and networking is deliberately building toward protecting healthcare infrastructure, clinical applications, patient information, and the availability of critical care services. My clinical background helps me connect technical incidents to patient-safety and operational consequences.

### Recent milestone: CompTIA Security+ passed — October 1, 2026

I passed **CompTIA Security+** on October 1, 2026. This is a completed certification milestone, not an exam still in preparation. I am now preparing for **CompTIA CySA+ (CS0-004)**, with my exam scheduled for **October 31, 2026**.

### Linux practice — LabEx (started October 2026)

I began structured, hands-on Linux training through **LabEx**. Initial practice includes:
- Creating files with `touch`.
- Changing ownership and groups with `chown`.
- Applying and verifying Unix permissions with `chmod` and `ls -l`.
- Connecting permission models to least privilege and Linux system hardening.

**Next steps:** shell navigation, user and group administration, process and service inspection, networking commands, log analysis, Bash scripting, and Linux incident-response workflows. These are learning goals, not completed projects.

### SOC alert investigations and reporting

Recent guided security simulations have focused on:
- Reviewing phishing alerts, related communications, and event timelines.
- Correlating available telemetry and distinguishing observed evidence from assumptions.
- Examining potentially suspicious ICMP traffic and network artifacts.
- Writing structured incident reports with findings, impact assessment, disposition, and recommended follow-up.
- Practising Splunk Search Processing Language (SPL) for investigative queries.

**Analyst discipline:** A missing data source alone does not establish that an alert is benign; conclusions should reflect the available evidence and visibility gaps.

### Python, cloud, and security engineering

I am developing **Python** for scripting and future security automation, alongside Azure administration and identity-security concepts such as Entra ID, RBAC, logging, and network controls. My practical Python work is tracked separately in the [Python repository](https://github.com/Ayobami-Hash-AI/Python). The [cybersecurity portfolio](https://github.com/Ayobami-Hash-AI?tab=repositories) holds broader lab and security-project work.

### Development roadmap

| Phase | Priority | Healthcare-security connection |
|---|---|---|
| **Now — October 2026** | CySA+ preparation, Linux fundamentals, SOC investigations, Python practice | Detect and investigate threats affecting sensitive clinical environments |
| **Next** | SC-200, deeper Microsoft security monitoring, detection engineering | Improve visibility and incident response across healthcare identities and endpoints |
| **Then** | CCNA and stronger Linux/network administration | Understand and protect clinical networks and connected infrastructure |
| **Later** | ITIL, security engineering, governance and risk | Align reliable security operations with healthcare service continuity |
| **Long-term specialization** | Healthcare SOC, cloud/identity security, medical-device and clinical-system security | Protect patient data, care delivery, and critical healthcare services |

This roadmap describes intended development, not credentials already earned.

---

## Earlier Development Summary

Over the past month, I have deliberately strengthened my practical cybersecurity capabilities across security operations, network traffic analysis, threat detection, cloud administration, and home-lab engineering. My work has combined guided training with hands-on investigation, technical documentation, and repeated problem-solving in controlled environments.

My primary objective has been to move beyond theoretical familiarity and develop the investigation habits expected of a blue-team professional: establish context, identify evidence, filter noise, interpret activity, assess risk, document findings, and recommend appropriate defensive actions.

## Areas of Development

| Focus Area | Practical Work | Skills Demonstrated |
|---|---|---|
| SOC operations | Continued the TryHackMe SOC Level 1 pathway | Alert triage, investigation workflow, evidence interpretation |
| Network forensics | Examined PCAP files with Wireshark and NetworkMiner | Packet filtering, protocol analysis, session reconstruction |
| Threat analysis | Studied attacker behaviors and the Pyramid of Pain | Indicator analysis, defensive prioritization, adversary adaptation |
| Detection engineering | Practised Sigma concepts and network-control logic | Detection logic, firewall rules, DNS blocking |
| AI security | Progressed through the TryHackMe AI Security pathway | Emerging-threat awareness, security implications of AI systems |
| Home-lab engineering | Continued developing the MedSecure SOC environment | Network segmentation, logging architecture, endpoint visibility |
| Certification readiness | Passed CompTIA Security+; preparing for CySA+ | Risk, operations, incident response, vulnerability management |
| Cloud administration | Reinforced Microsoft Azure administration concepts | Entra ID, RBAC, Azure Policy, monitoring, storage, networking |

## Verified TryHackMe Progress — December 22, 2026

The public TryHackMe profile now records a **top-2% ranking**, improving from the **top-3% standing** documented on December 21. This verifies stronger platform percentile standing and continued professionally relevant progress.

The profile continues to display a **capability score of 57**, **192-day highest streak**, current level/title **0xB Master** (hexadecimal level 11), highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view did not verify a newly completed room, badge, certificate, or updated SOC Level 1 or AI Security pathway percentage since the previous entry; therefore, no room-specific, badge-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 21, 2026

The public TryHackMe profile now records a **capability score of 57**, compared with the **56** documented on December 19, and a **192-day highest streak**, compared with the previously documented **190-day highest streak**. These changes verify continued hands-on cybersecurity learning, sustained professional-development discipline, and measurable platform progress.

The profile continues to display the current level/title **0xB Master** (hexadecimal level 11), **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view did not verify a newly completed room, badge, certificate, or updated SOC Level 1 or AI Security pathway percentage since the previous entry; therefore, no room-specific, badge-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 19, 2026

The public TryHackMe profile now records a **190-day highest streak**, compared with the **189-day highest streak** documented on December 18. This verifies one additional day of sustained hands-on cybersecurity learning and continued professional-development discipline.

The profile continues to display a **capability score of 56**, current level/title **0xB Master** (hexadecimal level 11), **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view did not verify a newly completed room, badge, certificate, or updated SOC Level 1 or AI Security pathway percentage since the previous entry; therefore, no room-specific, badge-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 18, 2026

The public TryHackMe profile now records a **189-day highest streak**, compared with the **188-day highest streak** documented on December 16. This verifies one additional day of sustained hands-on cybersecurity learning and continued professional-development discipline.

The profile continues to display a **capability score of 56**, current level/title **0xB Master** (hexadecimal level 11), **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). Review of the expanded public badge and completed-room lists did not verify a newly earned badge or newly completed room since the previous entry, and the public view does not expose an updated SOC Level 1 or AI Security pathway percentage or a new certificate; therefore, no room-specific, badge-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 16, 2026

The public TryHackMe profile now records a **188-day highest streak**, compared with the **187-day highest streak** documented on December 15. This verifies one additional day of sustained hands-on cybersecurity learning and continued professional-development discipline.

The profile continues to display a **capability score of 56**, current level/title **0xB Master** (hexadecimal level 11), **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view does not verify a newly completed room, badge, certificate, or updated SOC Level 1 or AI Security pathway percentage since the previous entry; therefore, no room-specific, badge-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 15, 2026

The public TryHackMe profile now records a **187-day highest streak**, compared with the **185-day highest streak** documented on December 14, and a **capability score of 56**, up from 55. These changes verify two additional days of sustained hands-on cybersecurity learning and continued platform progression.

The profile continues to display the current level/title **0xB Master** (hexadecimal level 11), **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view does not verify a newly completed room, badge, certificate, or updated SOC Level 1 or AI Security pathway percentage since the previous entry; therefore, no room-specific, badge-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 14, 2026

The public TryHackMe profile now records a **185-day highest streak**, compared with the **183-day highest streak** documented on December 11. This verifies two additional days of sustained hands-on cybersecurity learning and continued professional-development discipline.

The profile continues to display a **capability score of 55**, current level/title **0xB Master** (hexadecimal level 11), **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view does not verify a newly completed room, badge, certificate, or updated SOC Level 1 or AI Security pathway percentage since the previous entry; therefore, no room-specific, badge-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 11, 2026

The public TryHackMe profile now records a **183-day highest streak**, compared with the **181-day highest streak** documented on December 10. This verifies two additional days of sustained hands-on cybersecurity learning and continued professional-development discipline.

The profile continues to display a **capability score of 55**, current level/title **0xB Master** (hexadecimal level 11), **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view does not identify a newly completed room or certificate since the previous verified entry, and it does not expose updated SOC Level 1 or AI Security pathway percentages; therefore, no room-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 10, 2026

The public TryHackMe profile now records a **181-day highest streak**, compared with the **178-day highest streak** documented on December 7. This confirms three additional days of sustained hands-on learning and crossing the **180-day streak milestone**. The public badge collection also displays the **180 Day Streak** badge.

The profile’s **capability score has increased from 54 to 55** and its current displayed level/title is **0xB Master** (hexadecimal level 11), advancing from the previously recorded **level 10 (Wizard)**. These changes verify continued platform progression and disciplined cybersecurity practice without assigning unverified room-specific competencies.

The profile continues to show **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The public view does not identify a newly completed room or certificate since the previous verified entry, and it does not expose updated SOC Level 1 or AI Security pathway percentages; therefore, no room-specific, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — December 7, 2026

The public TryHackMe profile now records a **178-day highest streak**, compared with the **176-day highest streak** documented on December 5. This verifies two additional days of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, level change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — December 5, 2026

The public TryHackMe profile now records a **176-day highest streak**, compared with the **175-day highest streak** documented on December 4. This verifies another day of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — December 4, 2026

The public TryHackMe profile now records a **175-day highest streak**, compared with the **174-day highest streak** documented on December 3. Reaching 175 days verifies sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — December 3, 2026

The public TryHackMe profile now records a **174-day highest streak**, compared with the **173-day highest streak** documented on December 2. This verifies another day of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — December 2, 2026

The public TryHackMe profile now records a **173-day highest streak**, compared with the **172-day highest streak** documented on December 1. This verifies another day of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — December 1, 2026

The public TryHackMe profile now records a **172-day highest streak**, compared with the **171-day highest streak** documented on November 30. This verifies another day of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 30, 2026

The public TryHackMe profile now records a **171-day highest streak**, compared with the **170-day highest streak** documented on November 29. This verifies another day of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 29, 2026

The public TryHackMe profile now records a **170-day highest streak**, compared with the **169-day highest streak** documented on November 28. Reaching 170 days verifies continued hands-on cybersecurity learning and sustained professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 28, 2026

The public TryHackMe profile now records a **169-day highest streak**, compared with the **166-day highest streak** documented on November 25. This verifies three additional days of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show **level 10 (Wizard)**, a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 25, 2026

The public TryHackMe profile now records a **166-day highest streak**, compared with the **165-day highest streak** documented on November 24. This verifies another day of sustained hands-on cybersecurity learning and consistent professional-development discipline.

The publicly visible profile continues to show a **capability score of 54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). The current public view does not verify a new room, badge, certificate, numerical rank, level change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no additional technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 24, 2026

The public TryHackMe profile now records a **165-day highest streak**, compared with the **163-day highest streak** documented on November 22. Reaching 165 days verifies continued hands-on cybersecurity learning and sustained professional-development discipline.

The profile continues to show **127 completed rooms**, **32 badges**, **level 10 (Wizard)**, a displayed capability score of **54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). No newly completed room, badge, certificate, level change, capability-score change, or updated SOC Level 1 or AI Security pathway percentage is publicly verified; therefore, no new technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 22, 2026

The public TryHackMe profile now records a **163-day highest streak**, compared with the **162-day highest streak** documented on November 20. This verifies another day of sustained hands-on cybersecurity learning and demonstrates consistent professional-development discipline.

The profile continues to show **127 completed rooms**, **32 badges**, **level 10 (Wizard)**, a displayed capability score of **54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). No newly completed room, badge, certificate, level change, capability-score change, or updated SOC Level 1 or AI Security pathway percentage is publicly verified; therefore, no new technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 20, 2026

The public TryHackMe profile now records a **162-day highest streak**, compared with the **161-day current and highest streak** documented on November 19. This verifies another day of sustained hands-on cybersecurity learning and demonstrates consistent professional-development discipline.

The currently visible profile continues to show **level 10 (Wizard)**, a displayed capability score of approximately **54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). No newly completed room, badge, certificate, numerical global-rank change, level change, capability-score change, or updated SOC Level 1 or AI Security pathway percentage is publicly verified; therefore, no new technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 19, 2026

The public TryHackMe profile now records a **161-day current and highest streak**, compared with the **160-day highest streak** documented on November 18. This verifies another day of sustained, hands-on engagement with cybersecurity learning and demonstrates consistent professional development discipline.

The profile continues to show **127 completed rooms**, **32 badges**, **level 10 (Wizard)**, a displayed capability score of approximately **54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). No newly completed room, badge, certificate, level change, capability-score change, or updated SOC Level 1 or AI Security pathway percentage is publicly verified; therefore, no new technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 18, 2026

The public TryHackMe profile now records a **160-day highest streak**, compared with the **159-day streak** documented on November 17. Reaching 160 days verifies sustained discipline and consistent hands-on engagement with cybersecurity learning.

The profile continues to show a displayed capability score of approximately **54**, **top-3% standing**, highest league **Sapphire**, **level 10 (Wizard)**, **32 badges**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy). No newly completed room, badge, certificate, level change, capability-score change, or updated SOC Level 1 or AI Security pathway percentage is publicly verified; therefore, no new technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 17, 2026

The public TryHackMe profile now records a **159-day current and highest streak**, compared with the **158-day streak** documented on November 16. The numerical global rank improved by **63 positions**, from **66,764** to **66,701**.

The profile continues to show **127 completed rooms**, **32 badges**, **level 10**, a displayed capability score of approximately **54**, **top-3% standing**, and highest league **Sapphire**. No newly completed room, badge, certificate, level change, capability-score change, or updated SOC Level 1 or AI Security pathway percentage is publicly verified; therefore, no new technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 16, 2026

The public TryHackMe profile now records a **158-day current and highest streak**, compared with the **156-day highest streak** documented on November 14. This confirms two additional days of consistent hands-on cybersecurity learning. The profile continues to show **127 completed rooms**, **32 badges**, **level 10**, a displayed capability score of approximately **54**, **top-3% standing**, and highest league **Sapphire**.

The numerical global rank is currently **66,764**, compared with **66,662** on November 14. No newly completed room, badge, certificate, level change, capability-score change, or updated SOC Level 1 or AI Security pathway percentage is publicly verified; therefore, no new technical competency or pathway-progress claim is made.

## Verified TryHackMe Progress — November 14, 2026

The public TryHackMe profile continues to show a **156-day highest streak**, displayed capability score **54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—all unchanged from the November 13 update.

The completed-room list now includes **Living Off the Land Attacks**, bringing the publicly displayed completed-room total to **127**. TryHackMe describes the room as detecting and analysing Living Off the Land attacks using trusted Windows tools; its public metadata identifies Windows, PowerShell, and malware analysis. This completion therefore verifies practical learning in investigating malicious use of legitimate Windows utilities and PowerShell without implying production experience. The current public API also displays **level 10**, global rank **66,662**, and **32 badges**, but the November 13 README does not contain prior values for those fields, so no level, numerical-rank, or badge-count change is claimed. No new certificate or updated SOC Level 1 or AI Security pathway percentage is publicly verified.

## Verified TryHackMe Progress — November 13, 2026

The public TryHackMe profile continues to record a **156-day highest streak**, displayed capability score **54**, **top-3% standing**, highest league **Sapphire**, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—all unchanged from the November 12 update.

The completed-room list now includes **Shadow Trace**. TryHackMe describes the room as analysing a suspicious file, uncovering hidden clues, and tracing the source of an infection, with tasks covering file analysis and alert analysis. This completion therefore verifies hands-on learning in suspicious-file investigation, alert-evidence analysis, and infection-source tracing. The public profile does not expose a new badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no such claim is made.

## Verified TryHackMe Progress — November 12, 2026

The public TryHackMe profile now records a **156-day highest streak**, displayed capability score **54**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on November 11, this confirms **one additional streak day**, while the displayed score, percentile standing, highest league, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—remain unchanged.

The completed-room list now includes **Securing AI Systems**. This completion verifies practical learning in mapping AI-system architecture, identifying OWASP- and MITRE ATLAS-aligned attack surfaces, and applying secure-design thinking to trust boundaries. The public profile does not expose a newly verified badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no such claim is made.

## Verified TryHackMe Progress — November 11, 2026

The public TryHackMe profile now records a **155-day highest streak**, displayed capability score **54**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on November 9, this confirms **three additional streak days**, while the displayed score, percentile standing, highest league, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—remain unchanged.

The completed-room list now includes **Intro to Malware Analysis** and **Malware Classification**. These completions verify foundational malware-investigation practice: using common resources to assess suspicious files, performing basic static and dynamic analysis in a safe environment, classifying common malware by behavior and purpose, distinguishing executable from script-based threats, and applying classification in a simulated SOC alert workflow. Both rooms are publicly associated with SOC Level 1 content, but the profile does not expose an updated pathway percentage. It also does not verify a new badge, certificate, or numerical global-rank change; therefore, no such claim is made.

## Verified TryHackMe Progress — November 9, 2026

The public TryHackMe profile now records a **152-day highest streak**, displayed capability score **54**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on November 6, this confirms **two additional streak days** and a displayed score change from 53 to 54. Because TryHackMe does not explain the score change, it is recorded as a current displayed value rather than an inferred gain in skill. The profile continues to show **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy).

The completed-room list now includes **AI Forensics**. This verifies hands-on learning in AI-assisted digital forensics and incident response, including anomaly-led log and file analysis, phishing and attack-timeline investigation, and the need to validate model findings with human judgment. The room also covers forensic limitations and governance considerations such as probabilistic outputs, precision-recall trade-offs, explainability, chain of custody, bias, privacy, and evidentiary integrity. The public profile does not expose a new badge, certificate, numerical global-rank change, or updated SOC Level 1 or AI Security pathway percentage; therefore, no such claim is made.

## Verified TryHackMe Progress — November 6, 2026

The public TryHackMe profile now records a **150-day highest streak**, displayed capability score **53**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on November 5, this confirms **two additional streak days** and the **150-day milestone**, while the displayed score, percentile standing, highest league, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—remain unchanged.

The completed-room list now extends beyond the previously verified November 2 room to include **Detecting Web Shells**, **Detecting Web DDoS**, and **Prompt Engineering**. These completions verify practical development in detecting web-shell activity through log, file-system, and network analysis; identifying and investigating application-layer DoS/DDoS activity through web logs and SIEM analysis, with related defensive mitigation concepts; and understanding LLM text processing, generation parameters, structured prompting, and prompt use in security and adversarial testing. The rooms are associated publicly with the SOC Level 1 and AI Security learning content, but the profile does not expose a dated pathway percentage, a new badge or certificate, or a numerical global-rank change; therefore, no such claim is made.

## Verified TryHackMe Progress — November 5, 2026

The public TryHackMe profile now records a **148-day highest streak**, displayed capability score **53**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on November 2, this confirms **three additional streak days**, while the displayed score, percentile standing, highest league, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—remain unchanged.

The current public profile does not provide enough dated evidence to attribute a newly completed room, badge, certificate, numerical global-rank change, or SOC Level 1 and AI Security pathway percentage since the previous update. No such claim is made. The verified streak increase demonstrates continued hands-on learning consistency without overstating unverified technical progress.

## Verified TryHackMe Progress — November 2, 2026

The public TryHackMe profile now records a **145-day highest streak**, displayed capability score **53**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on November 1, this confirms **one additional streak day** and a displayed score change from 52 to 53. Because TryHackMe does not explain the score change and platform scoring or presentation may vary, it is recorded as a current displayed value rather than a verified gain in skill.

The completed-room list now includes **Detecting Web Attacks**, verifying practical learning in recognizing web-attack activity through **log analysis and network-traffic analysis**. The profile continues to show **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—with no publicly verified new badge, certificate, numerical global rank, or SOC Level 1 and AI Security pathway percentage; therefore, no such claim is made.

## Verified TryHackMe Progress — November 1, 2026

The public TryHackMe profile now records a **144-day highest streak**, displayed capability score **52**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 29, this confirms **two additional streak days**, while the displayed score, percentile standing, highest league, and **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—remain unchanged.

The completed-room list now shows seven rooms after the previously verified **Snort** completion: **NetworkMiner**, **Web Security Essentials**, **Network Discovery Detection**, **Man-in-the-Middle Detection**, **Network Security Essentials**, **Data Exfiltration Detection**, and **AI Models & Data**. Together, these verify practical development in network-forensics tooling, foundational web and network security, detection of network discovery and man-in-the-middle activity, analysis of data-exfiltration behavior, and security considerations affecting AI models and data. The profile does not publicly expose a numerical global rank, definitive badge total, a new certificate, or SOC Level 1 and AI Security pathway percentages, so no such claim is made.

## Verified TryHackMe Progress — October 29, 2026

The public TryHackMe profile now records a **142-day highest streak**, displayed capability score **52**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 26, this confirms **two additional streak days**. The displayed capability score is now 52 rather than 45; because TryHackMe does not explain the change and platform scoring or presentation may vary, this is recorded as a current displayed value rather than a verified gain in skill.

The completed-room list now publicly includes **Snort**, verifying practical learning in using Snort to detect real-time threats, analyze recorded traffic files, and identify anomalies. The profile continues to show **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—but does not publicly expose a numerical global rank, definitive room total, badge total, a new certificate, or SOC Level 1 and AI Security pathway percentages. Therefore, no unverified rank, badge, certificate, or pathway-progress claim is made.

## Verified TryHackMe Progress — October 26, 2026

The public TryHackMe profile now records a **140-day highest streak**, displayed capability score **45**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 25, this confirms **two additional streak days** and the **140-day streak milestone**. The displayed capability score is now 45 rather than 35; because TryHackMe does not explain the change and platform scoring or presentation may vary, this is recorded as a current displayed value rather than a verified gain in skill. The profile continues to show **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—and does not publicly expose a numerical global rank, completed-room total, badge total, a new certificate, or SOC Level 1 and AI Security pathway percentages. Therefore, no unverified room, badge, certificate, rank, competency, or pathway-progress claim is made. The milestone provides verifiable evidence of sustained hands-on learning consistency and professional discipline.

## Verified TryHackMe Progress — October 25, 2026

The public TryHackMe profile now records a **138-day highest streak**, displayed capability score **35**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 22, this confirms **two additional streak days**, while percentile standing, highest league, and the **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—remain unchanged. The capability score is now displayed as 35 rather than 52; because the public profile does not explain the change and platform scoring or presentation may vary, this is recorded as a current displayed value rather than a skill regression. The public profile does not expose a numerical global rank, a definitive new room or badge, a new certificate, or SOC Level 1 and AI Security pathway percentages, so no such claim is made. This update provides verifiable evidence of sustained hands-on learning consistency and professional discipline.

## Verified TryHackMe Progress — October 22, 2026

The public TryHackMe profile now records a **136-day highest streak**, displayed capability score **52**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 21, this confirms **two additional streak days**, while the displayed capability score, percentile standing, and highest league remain unchanged. The public profile continues to show **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—but does not expose a numerical global rank, completed-room total, badge total, new certificate, or SOC Level 1 and AI Security pathway percentages. Therefore, no unverified rank, room, badge, certificate, or pathway-progress claim is made. This update provides verifiable evidence of sustained hands-on learning consistency and professional discipline.

## Verified TryHackMe Progress — October 21, 2026

The public TryHackMe profile now records a **134-day highest streak**, displayed capability score **52**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 16, this confirms **four additional streak days**, while the displayed capability score, percentile standing, and highest league remain unchanged. The public profile also continues to show **two completed learning paths**—Cyber Security 101 and Pre Security (Legacy)—but does not expose a numerical global rank, completed-room total, badge total, new certificate, or SOC Level 1 and AI Security pathway percentages. Therefore, no unverified rank, room, badge, certificate, or pathway-progress claim is made. This update provides verifiable evidence of sustained hands-on learning consistency and professional discipline.

## Verified TryHackMe Progress — October 16, 2026

The public TryHackMe profile now records a **130-day highest streak**, displayed capability score **52**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 14, this confirms **three additional streak days** and the **130-day streak milestone**, while the displayed capability score, percentile standing, and highest league remain unchanged. TryHackMe's current public profile layout does not expose the numerical global rank, completed-room total, badge total, certificates, or SOC Level 1 and AI Security pathway percentages, so no unverified rank, room, badge, certificate, or pathway-progress claim is made. This milestone provides verifiable evidence of sustained learning consistency and professional discipline.

## Verified TryHackMe Progress — October 14, 2026

The public TryHackMe profile now records a **127-day highest streak**, displayed capability score **52**, **top-3% standing**, and highest league **Sapphire**. Compared with the last verified update on October 12, this confirms **two additional streak days** while the displayed capability score and percentile standing remain unchanged. TryHackMe's current public profile layout does not expose the numerical global rank, completed-room total, badge total, or SOC Level 1 and AI Security pathway percentages, so no unverified rank, room, badge, certificate, or pathway-progress claim is made. This update provides verifiable evidence of sustained learning consistency and professional discipline.

## Verified TryHackMe Progress — October 12, 2026

The public TryHackMe profile now records a **125-day learning streak**, **113 completed rooms**, **29 badges**, a global rank of **79,167**, **top-3% standing**, and displayed platform level **52**. Compared with the last verified update on October 10, this confirms **two additional streak days** and the **125-day streak milestone**, while completed rooms, badges, percentile standing, and displayed level remain unchanged. The numerical global rank moved from 79,104 to 79,167. The public profile does not verify a new room, badge, certificate, or SOC Level 1 or AI Security pathway percentage, so no such competency or completion claim is made. This milestone provides verifiable evidence of sustained hands-on learning consistency and professional discipline.

## Verified TryHackMe Progress — October 10, 2026

The public TryHackMe profile now records a **123-day learning streak**, **113 completed rooms**, **29 badges**, a global rank of **79,104**, **top-3% standing**, and displayed platform level **52**. Compared with the last verified update on October 8, this confirms **two additional streak days**, **one additional completed room**, and a **37-position improvement in global rank** (79,141 to 79,104), while badges and percentile standing remain unchanged. This provides verifiable evidence of continued hands-on cybersecurity practice and consistent professional development. The public profile does not identify which room was newly completed or expose SOC Level 1 or AI Security pathway percentages, and its displayed level differs from the previously recorded level 53; therefore, no room-specific competency, pathway progress, certificate, badge, or level-progression claim is made.

## Verified TryHackMe Progress — October 8, 2026

The public TryHackMe profile now records a **121-day learning streak**, **112 completed rooms**, **29 badges**, a global rank of **79,141**, **top-3% standing**, and platform level **53**. Compared with the last verified update on October 7, this confirms **one additional streak day**, while completed rooms, badges, percentile standing, and level remain unchanged. The numerical global rank moved from 79,073 to 79,141. The publicly visible profile does not verify a new room, certificate, badge, or SOC Level 1 or AI Security pathway percentage, so no such claim is made. This update demonstrates sustained learning consistency and professional discipline without overstating unverified technical progress.

## Verified TryHackMe Progress — October 7, 2026

The public TryHackMe profile now records a **120-day learning streak**, **112 completed rooms**, **29 badges**, a global rank of **79,073**, **top-3% standing**, and platform level **53**. Compared with the last verified update on October 6, this confirms the **120-day streak milestone**, **two additional badges**, and a **2,308-position improvement in global rank**, while completed rooms, percentile standing, and level remain unchanged. The public badge list demonstrates recognized activity in SOC operations, alert handling, phishing analysis, defensive tooling, Windows and Linux threat defense, Wireshark packet analysis, and SOC simulation; however, the profile does not identify which two badges were newly earned, so no badge-specific new competency is claimed. No new room, certificate, or SOC Level 1 or AI Security pathway percentage is publicly verified.

## Verified TryHackMe Progress — October 6, 2026

The public TryHackMe profile now records a **119-day learning streak**, **112 completed rooms**, **27 badges**, a global rank of **81,381**, **top-3% standing**, and platform level **53**. Compared with the last verified update on October 5, this confirms a **453-position improvement in global rank**, while the streak, completed rooms, badges, percentile standing, and level remain unchanged. The publicly visible profile does not verify a new room, certificate, badge, or SOC Level 1 or AI Security pathway percentage, so no such claim is made. This update provides verifiable evidence of improved platform standing without overstating unverified technical progress.

## Verified TryHackMe Progress — October 5, 2026

The public TryHackMe profile now records a **119-day learning streak**, **112 completed rooms**, **27 badges**, a global rank of **81,834**, **top-3% standing**, and platform level **53**. Compared with the last verified update on October 4, this confirms **two additional streak days**, **one additional completed room**, and a **10-position improvement in global rank**, while badges, percentile standing, and level remain unchanged. The completed-room list now includes **AI Security Threats**, which covers AI-introduced vulnerabilities, attacker exploitation methods, and defensive responses. This provides verifiable evidence of continued development in AI-security threat awareness and defensive analysis. The public profile does not expose a completion date or SOC Level 1 or AI Security pathway percentage, so no pathway-completion, certificate, or additional badge claim is made.

## Verified TryHackMe Progress — October 4, 2026

The public TryHackMe profile now records a **117-day learning streak**, **111 completed rooms**, **27 badges**, a global rank of **81,844**, and **top-3% standing**. Compared with the last verified update on October 1, this confirms **two additional streak days**, while completed rooms, badges, and percentile standing remain unchanged. The numerical global rank moved from 81,636 to 81,844. The profile also displays platform level **53**, but the prior entry did not record a level baseline, so no level-change claim is made. The publicly visible profile does not verify a new room, certificate, badge, or SOC Level 1 or AI Security path percentage, so no such claim is made. This update demonstrates sustained learning consistency and professional discipline without overstating unverified technical competencies.

## Verified TryHackMe Progress — October 1, 2026

The public TryHackMe profile now records a **115-day learning streak**, **111 completed rooms**, **27 badges**, a global rank of **81,636**, and **top-3% standing**. Compared with the last verified update on September 30, this confirms **two additional streak days**, while completed rooms, badges, and percentile standing remain unchanged. The numerical global rank moved from 81,573 to 81,636. The publicly visible profile does not verify a new room, certificate, badge, or SOC Level 1 or AI Security path percentage, so no such claim is made. This update demonstrates sustained learning consistency and professional discipline without overstating unverified technical competencies.

## Verified TryHackMe Progress — September 30, 2026

The public TryHackMe profile now records a **113-day learning streak**, **111 completed rooms**, **27 badges**, a global rank of **81,573**, and **top-3% standing**. Compared with the last verified update on September 27, this confirms **three additional streak days** and **one additional badge**, while completed rooms and percentile standing remain unchanged. The numerical global rank moved from 81,512 to 81,573. The newly recorded badge is not publicly identifiable from the available comparison, and the profile does not verify a new room, certificate, or SOC Level 1 or AI Security path percentage, so no badge-specific, room-specific, certificate, or pathway-completion claim is made. This update demonstrates sustained learning consistency and a newly recognized platform achievement without overstating unverified technical competencies.

## Verified TryHackMe Progress — September 27, 2026

The public TryHackMe profile now records a **110-day learning streak**, **111 completed rooms**, **26 badges**, a global rank of **81,512**, and **top-3% standing**. Compared with the last verified update on September 26, this confirms the **110-day streak milestone** while completed rooms, badges, and percentile standing remain unchanged. The numerical global rank moved from 81,467 to 81,512. The publicly visible profile does not verify a new room, certificate, badge, or SOC Level 1 or AI Security path percentage, so no such claim is made. This milestone demonstrates sustained learning consistency and professional discipline without overstating unverified technical progress.

## Verified TryHackMe Progress — September 26, 2026

The public TryHackMe profile now records a **109-day learning streak**, **111 completed rooms**, **26 badges**, a global rank of **81,467**, and **top-3% standing**. Compared with the last verified update on September 24, this confirms **two additional streak days** and an improvement from **top 4% to top 3% globally**. The numerical global rank moved from 81,339 to 81,467, while completed rooms and badges remain unchanged. The publicly visible profile does not verify a new room, certificate, badge, or SOC Level 1 or AI Security path percentage, so no such claim is made. This update demonstrates sustained learning consistency and stronger percentile standing without overstating unverified technical progress.

## Verified TryHackMe Progress — September 24, 2026

The public TryHackMe profile now records a **107-day learning streak**, **111 completed rooms**, **26 badges**, a global rank of **81,339**, and **top-4% standing**. Compared with the last verified update on September 18, this confirms **five additional streak days** and a **209-position improvement in global rank**, while completed rooms and badges remain unchanged. The publicly visible profile does not verify a new room, certificate, badge, or SOC Level 1 or AI Security path percentage, so no such claim is made. This progress demonstrates sustained hands-on learning consistency and continued engagement with cybersecurity practice.

## Verified TryHackMe Progress — September 18, 2026

The public TryHackMe profile now records a **102-day learning streak**, **111 completed rooms**, **26 badges**, a global rank of **81,548**, and **top-4% standing**. Compared with September 17, this verifies **two additional streak days**, **one additional completed room**, and a **710-position improvement in global rank**. The publicly visible profile does not identify which room was newly completed or provide SOC Level 1 or AI Security path percentages, so no room-specific or pathway-completion claim is made. The verified progress demonstrates continued hands-on cybersecurity practice and learning consistency.

## Verified TryHackMe Progress — September 17, 2026

The public TryHackMe profile records a **100-day learning streak**, **110 completed rooms**, **26 badges**, a global rank of **82,258**, and **top-4% standing**. The 100-day milestone demonstrates sustained hands-on practice and professional discipline across the profile’s completed cybersecurity learning activities. Specific new room completions or SOC Level 1 and AI Security path percentages were not publicly identifiable, so no additional completion claims are made here.

## 1. SOC and Network-Traffic Analysis

I worked through practical security-operations exercises requiring the examination of network evidence rather than reliance on assumptions. I developed greater confidence in:

- Opening, navigating, and parsing PCAP files
- Applying Wireshark display filters to isolate relevant traffic
- Using NetworkMiner to identify hosts, sessions, files, and credentials
- Interpreting source and destination addresses, ports, and protocols
- Examining HTTP traffic, requests, responses, and URI structures
- Identifying the security risk of cleartext credentials
- Recognizing patterns associated with ICMP tunnelling
- Decoding encoded data and validating investigative findings
- Following evidence chains to identify lab flags and indicators

This work improved my ability to move from raw packet data to a concise explanation of what occurred, why it matters, and what should be investigated next.

## 2. Threat Intelligence and Detection

I strengthened my understanding of intelligence-led defense through the Pyramid of Pain and related blue-team concepts. I examined how defenders can impose greater operational cost on attackers by progressing from easily changed indicators—such as hashes and IP addresses—to behaviors, tools, tactics, techniques, and procedures.

Practical areas included:

- Differentiating indicators of compromise from attacker behavior
- Understanding why attackers change infrastructure after controls are introduced
- Selecting suitable firewall and DNS controls
- Interpreting the purpose and structure of Sigma detection rules
- Relating technical evidence to defensive decisions
- Documenting how an attacker may evolve in response to detection

## 3. MedSecure SOC Home Lab

I continued developing **MedSecure SOC**, a healthcare-inspired security operations home lab designed to simulate a small enterprise environment. The planned and developing stack includes:

- pfSense firewall
- Windows Server with Active Directory Domain Services
- Windows endpoint
- Kali Linux
- Splunk Enterprise and Universal Forwarder
- Sysmon
- LimaCharlie EDR
- Nessus Essentials

During this period, I progressed the pfSense deployment and virtual network-adapter configuration. The environment is intended to support controlled attack simulation, centralized logging, endpoint telemetry, vulnerability assessment, traffic analysis, and incident investigation.

My healthcare background informs the project’s emphasis on confidentiality, system availability, accurate documentation, and risk-based prioritization.

## 4. Cloud and Identity Development

I reinforced Microsoft Azure administration and security concepts relevant to cloud operations, including:

- Microsoft Entra ID users and groups
- Azure RBAC and the distinction between Azure and Entra roles
- Managed identities
- Azure Policy and resource locks
- Virtual networks, subnets, NSGs, peering, and route tables
- Azure Monitor, activity logs, alerts, and Defender for Cloud
- Storage access, replication, lifecycle management, and encryption
- Availability sets, availability zones, and scale sets
- Load Balancer, Application Gateway, WAF, and Azure Bastion

These topics support my broader goal of working effectively across security operations, identity, infrastructure, and cloud environments.

## 5. Technology Certifications and Credentials

My completed credentials reflect continued development across cybersecurity foundations, governance and risk, cloud computing, enterprise platforms, and applied technical learning.

### Cybersecurity and Governance

| Credential | Issuer | Issued | Validity |
|---|---|---:|---:|
| **CompTIA Security+ ce** | CompTIA | October 2026 | Through October 2029 |
| **Qualys Certified Specialist — VMDR** | Qualys | October 2026 | Through October 2028 |
| **Qualys Certified Specialist — PCI Compliance** | Qualys | October 2026 | Through October 2028 |
| **Cybersecurity Foundations: Governance, Risk, and Compliance (GRC)** | LinkedIn Learning | August 2026 | No expiry stated |
| **Certified in Cybersecurity (CC)** | ISC2 | March 2026 | Through March 2029 |
| **Fortinet NSE 2 Certified in Cybersecurity** | Fortinet | January 2026 | Through January 2028 |
| **Fortinet NSE 1 Certified in Cybersecurity** | Fortinet | January 2026 | Through January 2028 |
| **Cyber Security 101 Certificate** | TryHackMe | July 2026 | Through July 2029 |
| **Pre Security (Legacy) Certificate** | TryHackMe | February 2026 | Through May 2029 |

### Cloud, Platforms, and AI

| Credential | Issuer | Issued |
|---|---|---:|
| **Microsoft Certified: Azure Fundamentals** | Microsoft | August 2026 |
| **Micro-Certification — Welcome to ServiceNow** | ServiceNow | August 2026 |
| **AI Skills Fest 2026** | Microsoft | June 2026 |
| **AWS Cloud Quest: Cloud Practitioner** | Amazon Web Services | May 2026 |
| **AWS Academy Graduate — Cloud Foundations** | Amazon Web Services | April 2026 |

These credentials complement my practical labs by establishing verified foundations in security principles, governance and compliance, Microsoft Azure, AWS cloud concepts, ServiceNow, AI, networking, and defensive-security practice.

## 6. Learning and Certification Goals

My active development plan combines hands-on labs with industry certification preparation:

- **CompTIA Security+** — **passed October 1, 2026**
- **CompTIA CySA+** — previously scheduled for October 31, 2026; outcome not confirmed in this update
- **TryHackMe SOC Level 1** — in progress
- **TryHackMe AI Security** — in progress
- **ISO/IEC 27001 and IT service management** — developing governance and operational knowledge

### Healthcare privacy training

**HIPAA for Administrators — OSHAcademy** | Completed October 26, 2026 | Two training hours. This is course completion, not a professional licence.

## Tools and Technologies Used

`Docker` · `GitHub Actions` · `Git` · `Hyper-V` · `Ubuntu` · `Wazuh` · `Microsoft Sentinel` · `Microsoft Defender for Endpoint` · `ServiceNow` · `Wireshark` · `NetworkMiner` · `TryHackMe` · `pfSense` · `Splunk` · `Sysmon` · `LimaCharlie` · `Nessus` · `Windows Server` · `Active Directory` · `Kali Linux` · `Microsoft Azure` · `PowerShell` · `Python` · `VMware`

## Outcomes This Month

By the end of this period, I had:

1. Improved my ability to analyze network captures systematically.
2. Developed stronger recognition of suspicious protocol and credential activity.
3. Connected threat-intelligence concepts to practical defensive controls.
4. Expanded a realistic, healthcare-oriented SOC lab architecture.
5. Reinforced cloud identity, governance, networking, and monitoring knowledge.
6. Produced clearer technical explanations suitable for project documentation.
7. Maintained consistent hands-on learning while preparing for industry certifications.

## Earlier Objectives and Continuing Roadmap

My next phase will focus on:

- Completing additional SOC Level 1 and AI Security rooms
- Finishing the MedSecure virtual machines and network segmentation
- Forwarding Windows and Sysmon telemetry into Splunk
- Generating controlled attack activity from Kali Linux
- Creating detection searches and documenting incident investigations
- Running Nessus vulnerability assessments and prioritizing remediation
- Continuing CySA+ practice, including performance-based questions, and extending hands-on Linux skills
- Publishing concise, evidence-based project write-ups

## Professional Commitment

I am building toward a career in healthcare cybersecurity through blue-team operations, Linux and network security, cloud security, and ultimately security engineering. I approach every lab as an opportunity to demonstrate analytical discipline, ethical judgment, clear communication, and continuous improvement—not merely tool familiarity.

---

> **Ethical-use statement:** All security exercises and testing described in this repository were conducted in authorized educational or personally controlled lab environments. No production systems or third-party assets were targeted.
