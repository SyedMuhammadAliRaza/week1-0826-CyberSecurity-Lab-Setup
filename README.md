<h1 align="center">💻 Cybersecurity Lab Environment Setup</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Cybersecurity-0F172A?style=for-the-badge&labelColor=2563EB&logo=kalilinux&logoColor=white" alt="Cybersecurity" />
  <img src="https://img.shields.io/badge/Kali%20Linux-v2026.2-111827?style=for-the-badge&labelColor=0EA5E9&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/VirtualBox-v7.2.14-111827?style=for-the-badge&labelColor=2563EB&logo=virtualbox&logoColor=white" alt="VirtualBox" />
  <img src="https://img.shields.io/badge/Linux-111827?style=for-the-badge&labelColor=475569&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Networking-111827?style=for-the-badge&labelColor=0891B2" alt="Networking" />
  <img src="https://img.shields.io/badge/Penetration%20Testing-111827?style=for-the-badge&labelColor=7C3AED&logo=kalilinux&logoColor=white" alt="Penetration Testing" />
  <img src="https://img.shields.io/badge/Ethical%20Hacking-111827?style=for-the-badge&labelColor=4F46E5&logo=kalilinux&logoColor=white" alt="Ethical Hacking" />
  <img src="https://img.shields.io/badge/Network-10.0.0.0%2F24-111827?style=for-the-badge&labelColor=0891B2" alt="Network" />
  <img src="https://img.shields.io/badge/Virtualization-111827?style=for-the-badge&labelColor=2563EB&logo=virtualbox&logoColor=white" alt="Virtualization" />
  <img src="https://img.shields.io/badge/Networkwalks-111827?style=for-the-badge&labelColor=2563EB" alt="Networkwalks" />
  <img src="https://img.shields.io/badge/Mentor-Waqas%20Karim%20(CCIE)-111827?style=for-the-badge&labelColor=475569" alt="Waqas Karim CCIE" />
  <img src="https://img.shields.io/badge/Developer-%5BYour%20Name%5D-111827?style=for-the-badge&labelColor=0F766E&logo=github&logoColor=white" alt="Your Name" />
</p>

<p align="center">
  <strong>networkwalks-cybersecurity-lab-setup</strong>
</p>

<p align="center">
  VirtualBox • Kali Linux • Virtual Networking • Linux Networking
</p>

---

# 🎯 Lab Purpose

The purpose of this lab is to build a **controlled and isolated cybersecurity environment** using Oracle VirtualBox and Kali Linux.

A dedicated virtual lab provides a safer environment for practicing cybersecurity concepts without directly experimenting on production systems or unauthorized networks.

The lab will be used as a foundation for practical learning in:

- Networking
- Linux
- Cisco
- Ethical Hacking
- VAPT
- Security Labs
- Python
- Security Automation

---

# 🖥️ Lab Environment

| Component | Details |
|---|---|
| Host Operating System | Windows |
| Processor | Intel Core i3 / i5 |
| RAM | 8 GB or more |
| Storage | 256 GB or more |
| Virtualization Platform | Oracle VirtualBox 7.2.14 |
| Guest Operating System | Kali Linux 2026.2 |
| Network Type | NAT Network |
| Network CIDR | 10.0.0.0/24 |
| Kali Linux IP | 10.0.0.2/24 |
| Gateway | 10.0.0.1 |
| DNS | 8.8.8.8 |

> **Note:** Update the specifications above with your actual system details.

---

# 🔗 Tools & Resources

- **7-Zip:** [https://7-zip.org/download.html](https://7-zip.org/download.html)
- **VirtualBox:** [https://virtualbox.org/wiki/Downloads](https://virtualbox.org/wiki/Downloads)
- **Kali Linux:** [https://kali.org/get-kali](https://kali.org/get-kali)

---

# 📝 Steps 1/6

- 7-Zip
- Oracle VirtualBox
- Kali Linux
- NAT Network
- Linux Networking
- IPv4
- VirtualBox Snapshots

---

# 🛡️ Lab Setup

The Networkwalks Phase 1 workflow consists of six setup steps:

1. Install 7-Zip
2. Install Oracle VirtualBox
3. Configure the VirtualBox NAT Network
4. Download and import Kali Linux
5. Configure Kali Linux IP settings
6. Create a VM snapshot

---
---

# 🚀 Phase 01 — Lab Setup

## 1️⃣ 7-Zip Installation

### What I Did
Installed **7-Zip** to extract and manage the virtual machine files required for the cybersecurity lab.

### Why
The Kali Linux VM files need to be extracted and prepared before importing them into the virtualization environment.

**Status:** ✅ Completed

---

## 2️⃣ Oracle VirtualBox Installation

### What I Did
Installed and configured **Oracle VirtualBox** as the virtualization platform for the cybersecurity laboratory.

### Why
VirtualBox provides the virtualized environment required to run Kali Linux as a separate virtual machine.

**Status:** ✅ Completed

---

## 3️⃣ NAT Network Configuration

### What I Did
Created a dedicated **NAT Network** in Oracle VirtualBox for the cybersecurity lab.

### Why
The NAT Network provides a controlled virtual networking environment for the laboratory machines.

```text
Network Type : NAT Network
Network CIDR : 10.0.0.0/24
DHCP         : Enabled
```

**Status:** ✅ Completed

---

## 4️⃣ Kali Linux VM Setup

### What I Did
Downloaded and imported the **Kali Linux virtual machine** into Oracle VirtualBox and connected the VM to the configured `NatNetwork`.

### Why
Kali Linux is used as the primary cybersecurity operating environment for practical security learning, laboratory exercises, and authorized security testing.

### VM Configuration
```text
Operating System : Kali Linux
Version          : 2026.2
Virtualization   : Oracle VirtualBox
Network          : NatNetwork
Login            : kali / kali
```

**Status:** ✅ Completed

---

## ⚠️ Troubleshooting Encountered

### Issue: GRUB Rescue Error on First Boot

```text
error: ../../../grub-core/fs/fshelp.c:260:file '/boot/grub/i386-pc/normal.mod' not found.
grub rescue>
```

**Root Cause:** The extracted Kali VM files were stored in a OneDrive-synced folder. OneDrive cloud storage ran out of space, leaving the VM files incomplete/corrupted (visible as red "X" sync-failure icons in File Explorer).

**Fix:** Moved the extracted Kali VM folder to a local, non-cloud-synced directory, then re-imported it cleanly into VirtualBox.

**Status:** ✅ Resolved

---

## 5️⃣ Kali Linux Network Configuration

### What I Did
Configured the **Kali Linux network interface** with the required IP address, subnet, gateway, and DNS settings.

### Why
Proper IP configuration is required for Kali Linux to communicate with the configured **NAT Network** and access network resources.

```text
IP Address : 10.0.0.2/24
Gateway    : 10.0.0.1
DNS        : 8.8.8.8
```

### Commands Used
```bash
ip a
sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0
ping google.com
```

**Status:** ✅ Completed

---

## 6️⃣ VirtualBox Snapshot

### What I Did
Created a **VirtualBox snapshot** after completing the initial Kali Linux lab configuration.

### Why
The snapshot provides a **safe restore point** before continuing with future cybersecurity labs and experiments.

**Snapshot Purpose:** Lab Backup & Recovery

**Status:** ✅ Completed

---

# 🏗️ Lab Architecture

```text
Host Machine
     │
     ▼
Oracle VirtualBox
     │
     ▼
NAT Network
10.0.0.0/24
     │
     ▼
Kali Linux VM
10.0.0.2/24
     │
     ▼
Cybersecurity Labs
```

---

# 🧠 Key Learning

During this phase, I gained practical experience with:

- Virtual machine deployment
- VirtualBox configuration
- Kali Linux setup
- IPv4 and subnet configuration
- NAT networking
- Linux network configuration
- Routing and connectivity verification
- Diagnosing cloud-sync storage issues affecting VM files
- VM snapshot and recovery

---

# 🔐 Security & Ethics

This laboratory is intended for **educational and authorized cybersecurity practice only**.

Security testing should only be performed on systems, networks, applications, or devices that you own or have explicit permission to test.

---

# 👨‍🏫 Mentor

**Waqas Karim (CCIE)**

Thank you for the technical guidance and practical learning opportunity throughout the internship.

---

# 📊 Phase 01 Progress

**6 / 6 Steps Completed ✅**

> 🔐 **Learn • Practice • Build • Secure**

**Networkwalks Cybersecurity Internship — Week 01**
