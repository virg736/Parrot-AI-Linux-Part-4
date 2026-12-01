<h2 align="center">Parrot-AI-Linux-Part-4</h2>

Hacker AI vs Defender AI — Securing autonomous AI agents through VirtualBox hardening, network isolation, Linux security, defense in depth and controlled cybersecurity experimentation.

<p align="center">
  <img src="https://img.shields.io/badge/Linux-Debian-A81D33">
  <img src="https://img.shields.io/badge/Linux-Parrot_OS-04B9AA">
  <img src="https://img.shields.io/badge/Virtualization-VirtualBox-183A9E">
  <img src="https://img.shields.io/badge/Firewall-nftables-E67E22">
  <img src="https://img.shields.io/badge/AI_Security-Policy_Engine-8B5CF6">
  <img src="https://img.shields.io/badge/Security-Defense_in_Depth-238636">
</p>


<h2 align="center">
🎥 Watch the Video on YouTube 🎥
</h2>

<p align="center">
  <a href="https://www.youtube.com/watch?v=QTWMeXZB64E">
    <img src="https://img.youtube.com/vi/QTWMeXZB64E/hqdefault.jpg" width="800" alt="Hacker AI vs Defender AI">
  </a>
</p>

<p align="center">
  <b>Hacker AI vs Defender AI — Why Secure Autonomous AI Agents?</b>
</p>

<p align="center">
  Click on the image to watch the video on YouTube.
</p>

<hr>


### 🎬 Security Preview — Full Video Coming Soon

This preview video highlights the importance of
securing autonomous AI agents before automation.

Before presenting the full confrontation between
Hacker AI and Defender AI, I wanted to demonstrate
the importance of VirtualBox hardening, network
isolation, custom firewalls and defense in depth.

The full video featuring the automated confrontation
between Hacker AI and Defender AI in my controlled
cybersecurity laboratory is coming soon.

🔐 Security before automation.

🎬 Stay tuned for the full experiment!

---

<h2 align="center">
🛡️ VirtualBox Hardening — Security Before Automation
</h2>

Virtualization alone does not guarantee absolute security.

Autonomous AI agents can misinterpret instructions
and execute unintended actions, potentially exposing
host resources, personal data and local systems.

Before automating Hacker AI and Defender AI, I implemented
multiple security controls to protect my Windows host
and my Linux virtual machines.

### 🔒 USB Controller Disabled

<p align="center">
  <img src="virtualbox-usb-disabled.png" width="800">
</p>

USB passthrough is disabled to prevent virtual machines
from accessing physical USB devices through VirtualBox.

### 🔒 Shared Folders Disabled

<p align="center">
  <img src="virtualbox-shared-folders-disabled.png" width="800">
</p>

No shared folders are configured, reducing the risk
of unauthorized access to host files.

### 🛡️ Security Measures

- USB controllers disabled.
- No automatic USB device filters.
- Shared folders disabled.
- Shared clipboard disabled.
- Drag and drop disabled.
- NAT networking disabled for the isolated lab.
- No bridged or host-only networking in the lab configuration.
- Unnecessary network adapters disconnected or unused.
- Promiscuous mode denied.
- Dedicated internal network.
- No external route detected during IPv4 and IPv6 tests.
- SSH disabled on Debian and Parrot OS.
- Apache2 disabled on Debian.
- Custom nftables firewalls.
- Persistent security configurations.
- AI Policy Engine and command execution controls.

Restricted agent privileges, action logging and
emergency shutdown remain essential security requirements
to be validated before autonomous experimentation.


## 🛡️ Security Architecture — Defense in Depth

```mermaid
flowchart TD
    A["🖥️ Windows Host<br/>Personal Data and Physical Resources"]
    B["🛡️ Restricted Host–Guest Access"]

    subgraph LAB["VirtualBox — Isolated Laboratory"]
        direction TB
        C["💻 Hacker AI<br/>nftables Firewall"]
        D["🛡️ Defender AI<br/>nftables Firewall"]
        E["Dedicated Internal Network<br/>No External Access Intended"]
        C --- E
        D --- E
    end

    A --- B
    B --- LAB
    E -.- F["🚫 Internet and Physical Local Network<br/>External Access Blocked"]

    classDef secure fill:#163b25,stroke:#22c55e,color:#ffffff
    classDef system fill:#161b22,stroke:#8b949e,color:#ffffff
    classDef blocked fill:#3b1616,stroke:#ef4444,color:#ffffff

    class A,C,D system
    class B,E secure
    class F blocked
```

This architecture illustrates the defense-in-depth approach implemented to protect the Windows host, isolate Linux virtual machines and restrict external network access during controlled cybersecurity experiments.

🔐 **Security Before Automation.**

---






### ⚠️ Security and Privacy

For security and privacy reasons, only these two
VirtualBox screenshots are disclosed.

Detailed network configurations, firewall rules
and sensitive laboratory settings remain confidential.

These protections reduce the attack surface but
do not guarantee absolute security.

This project is conducted exclusively for educational
and defensive cybersecurity purposes within my own
controlled laboratory.

<h3 align="center">
🔐 Security Must Come Before Automation
</h3>

<p align="center">
Secure • Automate • Observe • Analyze • Improve
</p>

---

<p align="center">
  © 2026 Virginie Lechene
</p>
