# Awesome-Security-Incident-Response

# Top Security Incident Response Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on SOAR Playbooks, Security Incident Response Platforms (SIRP), Digital Forensics & Incident Response (DFIR), Endpoint Live Forensics & Crisis War-Room Orchestration*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Security Incident Response**. These systems orchestrate end-to-end security incident handling—automating alert triage, IOC enrichment, SOAR containment playbooks, endpoint forensic acquisition, chain-of-custody case management, war-room collaboration, and blameless post-incident reviews.

**Examples** include Palantir Incident Response, CrowdStrike Falcon Complete, Mandiant, Palo Alto Cortex XSOAR, Splunk SOAR, Tines, Torq, incident.io, PagerDuty, and Swimlane (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Security Incident Response Platforms (SIRPs), visual SOAR automation engines, DFIR case & timeline trackers, endpoint live forensics & memory/disk analysis frameworks, and war-room incident commanders — ideal for SOC analysts, DFIR responders, blue teams, and security engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry (Incident Response & AIP Defense)](https://palantir.com)**  
  Operational cyber defense and incident response platform unifying enterprise telemetry, Ontology-driven blast-radius mapping, and AI-assisted containment workflows.

- **[CrowdStrike Falcon Complete (MDR & Incident Response)](https://crowdstrike.com)**  
  24/7 managed detection, threat hunting, and rapid endpoint remediation service backed by CrowdStrike's Falcon telemetry and elite incident response retainers.

- **[Mandiant Incident Response (Google Cloud)](https://google.com)**  
  Frontline breach investigation, ransomware recovery, and threat intelligence retainer service combined with Google SecOps SOAR capabilities.

- **[Palo Alto Networks Cortex XSOAR](https://paloaltonetworks.com)**  
  Enterprise Security Orchestration, Automation, and Response (SOAR) platform combining visual playbooks, real-time war rooms, case management, and 900+ integrations.

- **[Splunk SOAR (formerly Phantom)](https://splunk.com)**  
  Automated security orchestration and response platform enabling SOC teams to codify Python/visual playbooks, enrich alerts, and execute containment actions in seconds.

- **[Tines](https://tines.com)**  
  No-code/low-code workflow automation platform built for security and operations teams to orchestrate complex SOAR playbooks, phishing triage, and AI-assisted enrichment.

- **[Torq](https://torq.io)**  
  Hyperautomation and AI-driven SecOps platform connecting cloud, identity, EDR, and SIEM tools with no-code workflows and autonomous alert investigation.

- **[incident.io](https://incident.io)**  
  Slack- and Teams-native incident response platform automating security war rooms, role assignments, executive updates, status pages, and post-incident reviews.

- **[PagerDuty (Security & Incident Response)](https://pagerduty.com)**  
  Enterprise digital operations and incident response platform automating 24/7 on-call escalations, alert noise reduction, and coordinated cross-team security response.

- **[Swimlane (Turbine)](https://swimlane.com)**  
  Low-code security automation platform engineered for high-volume alert triage, case management, and autonomous SecOps workflows across hybrid environments.

## Open-Source GitHub Projects

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com)**  
  Industry-standard, scalable open-source Security Incident Response Platform (SIRP) enabling SOC and CSIRT teams to triage alerts, track observables, and collaborate on investigations.

- **[Cortex (`TheHive-Project/Cortex`)](https://github.com)**  
  Open-source observable analysis and active response engine designed to pair with TheHive for bulk IOC enrichment and automated containment actions across 100+ analyzers.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com)**  
  Leading open-source Security Orchestration, Automation, and Response (SOAR) platform featuring a visual drag-and-drop workflow builder, OpenAPI app generator, and SIEM/EDR connectors.

- **[DFIR-IRIS (`dfir-iris/iris-web`)](https://github.com)**  
  Collaborative open-source digital forensics and incident response platform built for investigators to manage assets, IOCs, MITRE ATT&CK timelines, notes, and MISP/IntelOwl modules.

- **[Dispatch (`Netflix/dispatch`)](https://github.com)**  
  Netflix's open-source crisis and security incident management orchestration framework automating Slack war rooms, Google Docs postmortems, Zoom bridges, and Jira tickets.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform using VQL queries to hunt, collect artifacts, and quarantine compromised hosts.

- **[GRR Rapid Response (`google/grr`)](https://github.com)**  
  Google's open-source incident response framework focused on remote live forensics, memory/filesystem artifact collection, and fleet-wide hunting across Windows, Linux, and macOS.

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
