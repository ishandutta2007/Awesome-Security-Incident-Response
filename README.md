![Awesome Security Incident Response](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img align="right" alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Security-Incident-Response

## 🚨 Top Security Incident Response Ecosystem



**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on SOAR Playbooks, Security Incident Response Platforms (SIRP), Digital Forensics & Incident Response (DFIR), Endpoint Live Forensics & Crisis War-Room Orchestration*  

**Last updated: December 2026**



This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Security Incident Response**. These systems orchestrate end-to-end security incident handling—automating alert triage, IOC enrichment, SOAR containment playbooks, endpoint forensic acquisition, chain-of-custody case management, war-room collaboration, and blameless post-incident reviews.



**Examples** include Palantir Incident Response, CrowdStrike Falcon Complete, Mandiant, Palo Alto Cortex XSOAR, Splunk SOAR, Tines, Torq, incident.io, PagerDuty, and Swimlane (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for Security Incident Response Platforms (SIRPs), visual SOAR automation engines, DFIR case & timeline trackers, endpoint live forensics & memory/disk analysis frameworks, and war-room incident commanders — ideal for SOC analysts, DFIR responders, blue teams, and security engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#saashosted-platforms)
- [🧰 Open-Source GitHub Projects](#open-source-github-projects)
- [⭐ Star History](#star-history)
- [💖 Support](#support)



## 📊 Sector Overview & Market Dynamics

The global **Security Incident Response** services and solutions market is estimated at **$41 billion to $49 billion** (2025–2026), while the dedicated **SOAR** software segment accounts for roughly **$2.0 billion to $2.6 billion**. The broader incident response services landscape remains **fragmented** across boutique DFIR consultancies, MSSPs, and global tech giants, whereas the enterprise SOAR software market is **moderately concentrated and consolidating**—with major platform vendors (Palo Alto Networks, Cisco/Splunk, CrowdStrike, Google/Mandiant) capturing significant share by bundling automation into broader SIEM, XDR, and cloud security suites.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Foundry (Incident Response & AIP Defense)](https://palantir.com)** | Operational cyber defense and incident response platform unifying enterprise telemetry, Ontology-driven blast-radius mapping, and AI-assisted containment workflows. | ~$415B market cap (~$4.48B FY25 revenue; ~$8.53B FY26 guidance) | Enterprise contracts typically start at ~$500K–$1M+/yr (core/data-volume based) | No self-serve free tier; guided AIP Bootcamps (few days) or developer sandbox via `build.palantir.com` |
| **[Palo Alto Networks Cortex XSOAR](https://paloaltonetworks.com)** | Enterprise Security Orchestration, Automation, and Response (SOAR) platform combining visual playbooks, real-time war rooms, case management, and 900+ integrations. | ~$360B market cap (~$11.5B FY26 revenue) | Quote-only enterprise licensing (typically ~$50K+/yr based on seats & action volume) | 30-day free trial, then transitions to forever-free Community Edition (capped platform requests & event volumes) |
| **[CrowdStrike Falcon Complete (MDR & Incident Response)](https://crowdstrike.com)** | 24/7 managed detection, threat hunting, and rapid endpoint remediation service backed by CrowdStrike's Falcon telemetry and elite incident response retainers. | ~$250B market cap (~$4.81B FY26 revenue; $5.25B ARR) | Falcon platform starts at $29.99/device/yr (Falcon Go); Falcon Complete MDR is custom quote | 15-day free trial for core Falcon platform (Prevent, Device Control, mobile); Falcon Complete via sales PoC |
| **[Splunk SOAR (formerly Phantom)](https://splunk.com)** | Automated security orchestration and response platform enabling SOC teams to codify Python/visual playbooks, enrich alerts, and execute containment actions in seconds. | Cisco ~$230B+ market cap (Splunk acquired for $28B in 2024) | Quote-only commercial tiers based on action volume (enterprise deployments typically ~$40K+/yr) | Forever-free Community Edition: $0, capped at 100 licensed actions/day, 1 tenant, 5 New/Open cases |
| **[Mandiant Incident Response (Google Cloud)](https://google.com)** | Frontline breach investigation, ransomware recovery, and threat intelligence retainer service combined with Google SecOps SOAR capabilities. | Google Cloud / Alphabet (Mandiant acquired for $5.4B; ~$483M pre-acquisition revenue) | Retainers & emergency break-fix billed by scope/hours; Mandiant Advantage software averages ~$83K/yr ACV | No free trial for IR services; Threat Intelligence has a limited free community tier + 14-day trial (30-day trial for ASM) |
| **[PagerDuty (Security & Incident Response)](https://pagerduty.com)** | Enterprise digital operations and incident response platform automating 24/7 on-call escalations, alert noise reduction, and coordinated cross-team security response. | ~$1.25B market cap (~$493M annual revenue) | $21/user/mo billed annually ($25/user/mo monthly) for Professional; Reliability Platform starts at $2,800/yr | Forever-free tier: up to 5 users, 1 on-call schedule, 1 escalation policy, 100 phone/SMS notifications/mo, 3-month history |
| **[Torq](https://torq.io)** | Hyperautomation and AI-driven SecOps platform connecting cloud, identity, EDR, and SIEM tools with no-code workflows and autonomous alert investigation. | ~$1.2B valuation (Series D, Jan 2026) | Quote-only enterprise annual commitments (typically ~$50K–$100K+/yr) | No free tier or self-serve trial; guided proof-of-concept (PoC) / pilot via sales engineering |
| **[Tines](https://tines.com)** | No-code/low-code workflow automation platform built for security and operations teams to orchestrate complex SOAR playbooks, phishing triage, and AI-assisted enrichment. | ~$1.125B valuation (~$85M–$100M ARR) | $500/mo billed annually (Starter Edition; median paid ACV ~$52K/yr) | Forever-free Community Edition: 3 live workflows, 1 primary builder seat, ~25,000 monthly events, ~$50 AI credit / ~20 daily AI messages |
| **[Swimlane (Turbine)](https://swimlane.com)** | Low-code security automation platform engineered for high-volume alert triage, case management, and autonomous SecOps workflows across hybrid environments. | ~$55M–$60M+ estimated annual revenue ($300M+ total funding) | Quote-only tiers (Starter at ~50k actions/day up to Elite) | No self-serve free trial; guided sandbox environment and PoC via sales engineering |
| **[incident.io](https://incident.io)** | Slack- and Teams-native incident response platform automating security war rooms, role assignments, executive updates, status pages, and post-incident reviews. | ~$400M valuation (~$10M–$27M ARR) | $15/user/mo billed annually ($19/user/mo monthly) for Team plan (+$10/user/mo for On-Call) | Forever-free Basic plan: single-team on-call, Slack/Teams integration, 1 status page, 1 workflow, 1 custom field |



## 🧰 Open-Source GitHub Projects

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![GitHub stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation, monitoring, and analytics framework for endpoint visibility and incident response across Linux, macOS, and Windows.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![GitHub stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform providing threat detection, integrity monitoring, incident response, and compliance across cloud and on-prem workloads.

- **[MISP (`MISP/MISP`)](https://github.com/MISP/MISP)** [![GitHub stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Leading open-source Threat Intelligence Platform for sharing, storing, and correlating structured IOCs and observables with TheHive, Shuffle, and SIEM/SOAR tools.

- **[Dispatch (`Netflix/dispatch`)](https://github.com/Netflix/dispatch)** [![GitHub stars](https://img.shields.io/github/stars/Netflix/dispatch?style=social&color=white)](https://github.com/Netflix/dispatch/stargazers)  
  Netflix's open-source crisis and security incident management orchestration framework automating Slack war rooms, Google Docs postmortems, Zoom bridges, and Jira tickets.

- **[GRR Rapid Response (`google/grr`)](https://github.com/google/grr)** [![GitHub stars](https://img.shields.io/github/stars/google/grr?style=social&color=white)](https://github.com/google/grr/stargazers)  
  Google's open-source incident response framework focused on remote live forensics, memory/filesystem artifact collection, and fleet-wide hunting across Windows, Linux, and macOS.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com/Velocidex/velociraptor)** [![GitHub stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform using VQL queries to hunt, collect artifacts, and quarantine compromised hosts.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com/TheHive-Project/TheHive)** [![GitHub stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Industry-standard, scalable open-source Security Incident Response Platform (SIRP) enabling SOC and CSIRT teams to triage alerts, track observables, and collaborate on investigations.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com/Shuffle/Shuffle)** [![GitHub stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Leading open-source Security Orchestration, Automation, and Response (SOAR) platform featuring a visual drag-and-drop workflow builder, OpenAPI app generator, and SIEM/EDR connectors.

- **[FIR (`certsocietegenerale/FIR`)](https://github.com/certsocietegenerale/FIR)** [![GitHub stars](https://img.shields.io/github/stars/certsocietegenerale/FIR?style=social&color=white)](https://github.com/certsocietegenerale/FIR/stargazers)  
  Fast Incident Response platform designed by CERT Societe Generale for CSIRTs, CERTs, and SOCs to track, triage, and manage security incidents efficiently.

- **[DFIR-IRIS (`dfir-iris/iris-web`)](https://github.com/dfir-iris/iris-web)** [![GitHub stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  Collaborative open-source digital forensics and incident response platform built for investigators to manage assets, IOCs, MITRE ATT&CK timelines, notes, and MISP/IntelOwl modules.

- **[Cortex (`TheHive-Project/Cortex`)](https://github.com/TheHive-Project/Cortex)** [![GitHub stars](https://img.shields.io/github/stars/TheHive-Project/Cortex?style=social&color=white)](https://github.com/TheHive-Project/Cortex/stargazers)  
  Open-source observable analysis and active response engine designed to pair with TheHive for bulk IOC enrichment and automated containment actions across 100+ analyzers.



- **[Timesketch (`google/timesketch`)](https://github.com)**  

  Collaborative open-source forensic timeline analysis tool from Google allowing DFIR teams to organize, search, annotate, and correlate millions of multi-host log events.



- **[Plaso / log2timeline (`log2timeline/plaso`)](https://github.com)**  

  Foundational open-source forensic super-timeline engine extracting timestamps from disk images, Windows Event Logs, registry hives, browser histories, and cloud logs.



- **[Volatility 3 (`volatilityfoundation/volatility3`)](https://github.com)**  

  Premier open-source volatile memory forensics framework for extracting running processes, injected malware, network sockets, and credentials from RAM dumps.



- **[CyberChef (`gchq/CyberChef`)](https://github.com)**  

  GCHQ's indispensable open-source "Cyber Swiss Army Knife" web app for decoding obfuscated payloads, deobfuscating PowerShell/maldoc scripts, and parsing forensic artifacts.



- **[IntelOwl (`intelowlproject/IntelOwl`)](https://github.com)**  

  Scalable open-source threat intelligence and malware triage orchestration API running 150+ analyzers (VirusTotal, YARA, Shodan, GreyNoise, CAPEv2) on suspicious files and IPs.



- **[CAPEv2 (`kevoreilly/CAPEv2`)](https://github.com)**  

  Open-source automated malware detonation and dynamic analysis sandbox extracting behavioral IOCs, unpacked payloads, and network PCAPs during incident triage.



- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  

  Unified open-source XDR and SIEM platform featuring Active Response capabilities to automatically block malicious IPs, kill processes, and quarantine files on endpoints.



- **[Grafana OnCall (`grafana/oncall`)](https://github.com)**  

  Developer-friendly open-source incident response and on-call management tool automating 24/7 SOC alert routing, escalation chains, and Slack/Teams war rooms.



- **[GoAlert (`target/goalert`)](https://github.com)**  

  Open-source on-call scheduling, automated escalation, and incident notification platform built by Target for round-the-clock security and reliability responders.



- **[Keep (`keephq/keep`)](https://github.com)**  

  Open-source alert management and AIOps platform acting as a unified console to deduplicate, correlate, and route security alerts into incident response workflows.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Fair-code/open-source workflow automation tool with 400+ integrations widely adapted by security teams as a Tines/Torq-style SOAR automation engine.



- **[Autopsy & The Sleuth Kit (`sleuthkit/autopsy`)](https://github.com)**  

  Comprehensive open-source digital forensics platform and GUI for analyzing disk images, recovering deleted files, inspecting artifacts, and generating forensic reports.



- **[MISP (`MISP/MISP`) & OpenCTI (`OpenCTI-Platform/opencti`)](https://github.com)**  

  Leading open-source Threat Intelligence Platforms integrating with TheHive and Shuffle to enrich incident observables and share confirmed breach IOCs.



### Additional Strong Open-Source Options



- **[KAPE / Eric Zimmerman's Tools (`EricZimmerman`)](https://github.com)** for indispensable open-source Windows DFIR command-line parsers covering Registry, Prefetch, Amcache, MFT, and Event Logs.

- **[Sigma (`SigmaHQ/sigma`)](https://github.com)** for vendor-agnostic detection rules used during incident response sweeps to hunt for attacker TTPs across SIEM logs.

- **[Tracecat (`TracecatHQ/tracecat`)](https://github.com)** for a modern, open-source AI-assisted security automation and alert triage platform (Tines alternative).

- **[RITA (`activecm/rita`)](https://github.com)** for an open-source framework analyzing Zeek network logs to detect command-and-control (C2) beaconing, DNS tunneling, and long connections.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Security-Incident-Response&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Security-Incident-Response&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Incident-Response&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Incident-Response&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Security-Incident-Response**! 🙏 If you find this list helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** it with your security and DFIR community.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
