![banner](./banner.gif)

# Hey, I'm Jean-Cédrik 👋

### About me

- 🎓 Software engineering at **Université Laval**, concurrent B.Sc. in cybersecurity at **Polytechnique Montréal** (graduating May 2027)
- 💼 **AI Engineer intern at CN** since May 2026, building multi-agent LLM systems that automate the software development lifecycle (Google ADK, Gemini, Vertex AI). I built the Validator agent and the self-healing loop. Third term: January to May 2027
- 🛡️ Security of LLM applications is my angle: I build the agents at work and the tools that catch their failure modes on my own time
- 🎯 Offensive web security: **eWPT** certified
- 🧑‍🏫 **Training Lead**, [Université Laval AI Club (CIA)](https://github.com/cia-ulaval): organizing AI workshops open to every Université Laval student
- ⚛️ Lately also building a real-time quantum error correction decoder, from simulation to FPGA
- 🌎 [jcedrik.com](https://jcedrik.com) · 📫 **jcedrik100@gmail.com**

### Recently

- **Dec 2026** · Shipped [canary 0.2.1](https://github.com/jcedrik/canary/releases/tag/v0.2.1): it now reads Python files the ways CPython 3.9 to 3.13 read them, and I published a [security advisory](https://github.com/jcedrik/canary/security/advisories/GHSA-jg3g-h5mv-xh76) for 6 issues fixed in canary itself
- **Dec 2026** · Became Training Lead at the Université Laval AI Club (CIA)
- **Nov 2026** · 🏆 **1st place, CN × Google AI hackathon** with team RailGuard AI: AI validation of CapEx vs OpEx invoices, prototype built on Google Antigravity with Gemini. I was the team's only developer
- **Oct 2026** · Built [canary-agent](https://github.com/jcedrik/canary-agent) at the Meta Global AI Developer Hackathon and published canary 0.2.0 on PyPI
- **Oct 2026** · UnitedCTF 2026: 16th overall, 3rd among Université Laval participants (46 challenges solved across 10 categories)

### My apps on the App Store

<table>
  <tr>
    <td align="center" width="160">
      <a href="https://apps.apple.com/ca/app/communique/id6797602279"><img src="https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/78/f6/83/78f683aa-63c3-dcf2-6e78-1cfe07ce920f/AppIcon-0-0-1x_U007ephone-0-1-85-220.png/256x256bb.png" width="80" height="80" alt="CommUnique app icon"></a><br>
      <a href="https://apps.apple.com/ca/app/communique/id6797602279"><b>CommUnique</b></a><br>
      <sub>Quebec storefront sign compliance</sub>
    </td>
    <td align="center" width="160">
      <a href="https://apps.apple.com/ca/app/charades-qc-quebec-party-game/id6837011686"><img src="https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/e7/97/dc/e797dc32-c6a8-390c-02bf-1f0a2393cb60/AppIcon-0-0-1x_U007ephone-0-1-85-220.png/256x256bb.png" width="80" height="80" alt="Charades QC app icon"></a><br>
      <a href="https://apps.apple.com/ca/app/charades-qc-quebec-party-game/id6837011686"><b>Charades QC</b></a><br>
      <sub>Quebec party game, FR/EN</sub>
    </td>
  </tr>
</table>

### Organizations

<a href="https://github.com/cia-ulaval"><img src="https://github.com/cia-ulaval.png?size=80" width="48" height="48" alt="Université Laval AI Club (CIA)"></a> &nbsp; **[Université Laval AI Club (CIA)](https://github.com/cia-ulaval)**, Training Lead

---

### Projects

| | What it is | Proof |
|---|---|---|
| [**canary**](https://github.com/jcedrik/canary) | Static security scanner for LLM and agent code: prompt-injection sinks, tool over-privilege, leaked keys, PII in logs. Reads a Python file each way CPython 3.9 to 3.13 was seen to read it (coding declarations, byte order marks, NUL bytes), so those tricks no longer hide code from the scan. SARIF, GitHub Action, OWASP LLM Top 10 mapping, STRIDE threat model. `pip install canary-sast` | Benchmarked on 10 public LLM repos (4,525 files): 2,230 to 222 findings between v0.1 and v0.2 (1,396 to 222 on files both versions read), 94 % precision on the injection rule (first-pass labels, not yet confirmed by me). v0.2.1 catches all 35 files built to hide code from it (v0.2.0: 8); 481 passing tests (plus 36 known bypasses kept as expected failures), CI on Python 3.9 to 3.13; [published advisory](https://github.com/jcedrik/canary/security/advisories/GHSA-jg3g-h5mv-xh76) for its own fixed vulnerabilities |
| [**canary-agent**](https://github.com/jcedrik/canary-agent) | AI triage-and-fix agent on top of canary, built for the **Meta Global AI Developer Hackathon** (Indie track). Muse Spark decides which findings are real, writes a patch, and the patch is kept only if canary re-scans clean and the project's tests still pass. Taint tracking, agentic detectors (OWASP Agentic Top 10), tree-sitter JS/TS rules, MCP server for scan-as-you-code, CI gate | 90 % agreement with the 77 benchmark labels (first pass, not yet confirmed by me), 95 % precision; on 10 open-source agent projects (autogen, crewAI, MetaGPT, Haystack...) it cut 119 raw findings to 37 the agent kept, 14 reaching a tool or shell (agent verdicts, not checked by hand) |
| [**backlog**](https://github.com/jcedrik/backlog) | Real-time quantum error correction decoder from scratch: weighted Union-Find in C++, streaming with parallel windows, Union-Find core in VHDL. Rotated surface code, circuit-level noise from Stim, compared against PyMatching 2 | 12.8 M shots: threshold 0.77 % vs PyMatching's 0.75 %, 15 to 19 % faster at p = 0.1 % from d = 9; bit-exact vs reference on 75,000 fuzzed cases, 18/18 injected bugs caught; 94.5 MHz after place and route on iCE40 |
| [**forge**](https://github.com/jcedrik/forge) | Delivery pipeline that refuses insecure code at build (canary), deploys AWS infra compliant by construction (CloudFormation + 8 cfn-guard rules mapped to PCI DSS / NIST / ISO 27001) and detects attacks at runtime (triage) | Three failure demos the gates refuse, run in CI; cost line by line, zero after `make destroy` |
| [**triage**](https://github.com/jcedrik/triage) | SOC alert correlation: Suricata or JSON in, ranked ATT&CK-mapped incidents out, KQL for Sentinel | Labelled benchmark in CI: 100 % campaign recall, 0 % false-positive rate after a scoring fix that was found by measuring (it was 10.9 %) |
| [**CommUnique**](https://github.com/jcedrik/communique-showcase) | iOS app on the [App Store](https://apps.apple.com/ca/app/communique/id6797602279): photo of a sign, OCR, 7-rule deterministic compliance report with legal citations. Anonymous by design, EXIF stripped, 90-day deletion | ~1,000 automated tests, validated against regulator examples and court rulings |
| [**sentinel**](https://github.com/jcedrik/sentinel) | C++17 detection engine on a from-scratch Aho-Corasick automaton | Measured: 77x faster than naive at 10,000 signatures; compressing the transition table bought 1.9x |
| [**sumi**](https://jcedrik.github.io/sumi/) | A small ink-timing game in one HTML file | Playable |

### Certifications

[INE eWPT, Web Application Penetration Tester](https://certs.ine.com/f156d10c-a244-490b-b8db-12a20f5f3c13#acc.IeiKmHxb) · [AWS Solutions Architect Associate](https://www.credly.com/users/jean-cedrik-dorelas) · [Azure Security Engineer AZ-500](https://learn.microsoft.com/api/credentials/share/en-us/JeanCedrikDorelas-0667/8B72A6A124BD132B?sharingId=FE29143A3AAB6A16) · [Azure AI Apps & Agents Developer AI-103](https://learn.microsoft.com/api/credentials/share/en-us/JeanCedrikDorelas-0667/3B8DD04FA5520FD?sharingId=FE29143A3AAB6A16) · [CompTIA Security+](https://www.credly.com/users/jean-cedrik-dorelas)

---

### Technical Skills

| Languages | Frontend & UI | Backend & AI |
|---|---|---|
| ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/-C++-00599C?style=flat&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/-C-A8B9CC?style=flat&logo=c&logoColor=black) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=flat&logo=gnubash&logoColor=white) ![VHDL](https://img.shields.io/badge/-VHDL-5C2D91?style=flat) | ![React](https://img.shields.io/badge/-React-20232A?style=flat&logo=react&logoColor=61DAFB) ![Angular](https://img.shields.io/badge/-Angular-DD0031?style=flat&logo=angular&logoColor=white) ![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat&logo=nextdotjs&logoColor=white) ![Tailwind](https://img.shields.io/badge/-Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![GSAP](https://img.shields.io/badge/-GSAP-88CE02?style=flat&logo=greensock&logoColor=black) ![Three.js](https://img.shields.io/badge/-Three.js-000000?style=flat&logo=threedotjs&logoColor=white) | ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) ![Spring](https://img.shields.io/badge/-Spring_AI-6DB33F?style=flat&logo=spring&logoColor=white) ![Vertex AI](https://img.shields.io/badge/-Vertex_AI-4285F4?style=flat&logo=googlecloud&logoColor=white) ![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white) ![Firebase](https://img.shields.io/badge/-Firebase-FFCA28?style=flat&logo=firebase&logoColor=black) |

| Cloud & DevOps | Cybersecurity |
|---|---|
| ![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white) ![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white) ![GCP](https://img.shields.io/badge/-GCP-4285F4?style=flat&logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/-Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Vercel](https://img.shields.io/badge/-Vercel-000000?style=flat&logo=vercel&logoColor=white) | ![MITRE ATT&CK](https://img.shields.io/badge/-MITRE_ATT%26CK-C8202F?style=flat&logo=mitre&logoColor=white) ![Elastic SIEM](https://img.shields.io/badge/-Elastic_SIEM-005571?style=flat&logo=elastic&logoColor=white) ![Suricata](https://img.shields.io/badge/-Suricata-EE2A24?style=flat&logo=suricata&logoColor=white) ![Wireshark](https://img.shields.io/badge/-Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white) ![Burp Suite](https://img.shields.io/badge/-Burp_Suite-FF6633?style=flat&logo=burpsuite&logoColor=white) ![OWASP](https://img.shields.io/badge/-OWASP_LLM_%26_Agentic_Top_10-000000?style=flat&logo=owasp&logoColor=white) ![MCP](https://img.shields.io/badge/-MCP-1A1A1A?style=flat) |

---

### Let's connect!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jcedrik)
[![Credly](https://img.shields.io/badge/Credly-FF6B00?style=flat&logo=credly&logoColor=white)](https://www.credly.com/users/jean-cedrik-dorelas)
