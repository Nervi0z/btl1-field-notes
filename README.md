<p align="center">
  <img src="assets/img/btl1_banner.svg" alt="btl1-field-notes" width="100%">
</p>

<p align="center">
  <a href="https://nervi0z.github.io/btl1-field-notes/"><img src="https://img.shields.io/badge/docs-read%20online-7C3AED?style=flat-square" alt="Read the docs"></a>
  <a href="https://github.com/Nervi0z/btl1-field-notes/stargazers"><img src="https://img.shields.io/github/stars/Nervi0z/btl1-field-notes?style=flat-square" alt="GitHub stars"></a>
  <a href="https://github.com/Nervi0z/btl1-field-notes/network/members"><img src="https://img.shields.io/github/forks/Nervi0z/btl1-field-notes?style=flat-square" alt="GitHub forks"></a>
  <a href="https://github.com/Nervi0z/btl1-field-notes/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Nervi0z/btl1-field-notes?style=flat-square" alt="License: MIT"></a>
</p>

---

A working reference built around the five BTL1 domains. Cheat sheets, detection workflows, CLI references, and investigation notes — written for use during active lab sessions, not for passive reading before an exam.

If you're mid-investigation and need a filter, a query pattern, or a quick artifact reference, this is the place to grep.

**Read it online:** https://nervi0z.github.io/btl1-field-notes/ — or clone it and grep locally, no setup needed.

> Last reviewed: December 2026. Built from a BTL1 Gold Coin pass — see [My BTL1 Experience](00_Introduction_BTL1/04_My_BTL1_Experience.md).

---

## Contents

- [Domains](#domains)
- [Repository layout](#repository-layout)
- [Searching locally](#searching-locally)
- [Start here](#start-here)
- [Contributing](#contributing)
- [Scope and NDA notice](#scope-and-nda-notice)

---

## Domains

<table>
  <thead>
    <tr>
      <th>Domain</th>
      <th>What's covered</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="01_Phishing_Analysis/">Phishing Analysis</a></strong></td>
      <td>Where most incidents begin. Header inspection, sender authentication analysis, URL pivoting, attachment triage, and extraction workflows.</td>
    </tr>
    <tr>
      <td><a href="02_Threat_Intelligence/">Threat Intelligence</a></td>
      <td>IOC enrichment, TTP mapping to MITRE ATT&CK, adversary profiling, pivot techniques.</td>
    </tr>
    <tr>
      <td><a href="03_Digital_Forensics/">Digital Forensics</a></td>
      <td>Disk and memory analysis — NTFS artifacts, registry hives, file carving, Volatility module reference.</td>
    </tr>
    <tr>
      <td><a href="04_SIEM_Analysis/">SIEM Analysis</a></td>
      <td>Log correlation, SPL query patterns, ECS field mapping, detection logic for common attack scenarios.</td>
    </tr>
    <tr>
      <td><a href="05_Network_Analysis/">Network Analysis</a></td>
      <td>PCAP inspection, BPF filters, protocol anomaly detection, C2 traffic patterns.</td>
    </tr>
    <tr>
      <td><a href="06_Incident_Response/">Incident Response</a></td>
      <td>IR lifecycle, live triage commands for Windows and Linux, containment and eradication steps.</td>
    </tr>
  </tbody>
</table>

---

## Repository layout
