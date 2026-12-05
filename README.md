# 🔍 OSINT Atlas v2.0

A centralized, full-investigation web workstation engineered for red teamers, penetration testers, and digital forensics analysts. Instead of juggling dozens of browser tabs, this dashboard consolidates threat intelligence gathering into a single high-performance interface.

🌐 **Live Demo:** [https://osint-atlas-six.vercel.app/](https://osint-atlas-six.vercel.app/)

---

### 🖥️ Dashboard Previews

**Main Dashboard**

![OSINT Atlas Home](home.jpg)

**Tool Directory**

![OSINT Atlas Directory](directory.jpg)

**Category View (Example: Academic / Research)**

![OSINT Atlas Category](category.jpg)

---

### ⚡ Technical Overview

I built **OSINT Atlas** as a standalone HTML, CSS, and JavaScript dashboard with **526 distinct tool links across 32 categories**. It includes fuzzy search, browser-local case folders, and a live DNS lookup that queries Google Public DNS over HTTPS and displays record values, TTLs, and resolver errors.

**Technical changes in the latest version (V2)**
- **Single theme at the CSS level:** Shared color variables apply the black-and-red palette across the dashboard, and `color-scheme: dark` gives native browser controls a dark appearance.
- **Simpler theme code:** I removed the theme toggle and the JavaScript that switched palettes. The animated canvas now renders from one crimson palette.
- **Structured homepage credit:** The hero identifies **Wasif Ali** as the developer and lists **Red Teamer** and **OSINT Investigator** beneath the name.
- *Note: The live DNS lookup, fuzzy search, and tool catalog were already part of the previous version.*

---

### 🛠️ Core Workstations & Capabilities

- 🇵🇰 **Pakistan OSINT:** Regional identity verification & telecoms (NADRA, PTA SIM Info, FBR)
- 🕵️ **Hidden Data:** Google Dorks Builder, Wayback Machine, Sitemap Parser
- 👤 **Target Profiling:** Name Search, Email OSINT, Social Media Frameworks
- 🌐 **Network & Infrastructure:** Shodan, DNSDumpster, VirusTotal, Dark Web Gateways
- ⚙️ **Advanced Automation:** SpiderFoot, Maltego, Recon-ng, theHarvester
- 🤖 **AI & LLM OSINT:** Hugging Face, Perplexity, Ollama, FaceCheck.ID
- ₿ **Cryptocurrency:** Breadcrumbs, Chainalysis, Etherscan

---

### 🚀 Deployment & Usage

This is a client-side static workstation. You can use it directly via the live link or download the code files and run them locally in any modern web browser without any installation required.

---

### ⚖️ License

Distributed under the MIT License.
