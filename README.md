<h1 align="center">🔒 Building a Home Cybersecurity Practice Lab</h1>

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

# 🎯 Why This Lab Exists

This project documents the process of standing up an **isolated, self-contained cybersecurity lab** using Oracle VirtualBox and Kali Linux.

Running a dedicated virtual environment means security concepts can be tested and practiced without touching real production systems or networks that aren't mine to experiment on.

This setup acts as the groundwork for hands-on skill-building across:

- Networking fundamentals
- Linux administration
- Cisco technologies
- Ethical hacking
- Vulnerability Assessment & Penetration Testing (VAPT)
- Security lab exercises
- Python scripting
- Security automation

---

# 🖥️ System & Lab Specs

| Item | Value |
|---|---|
| Host OS | Windows |
| CPU | Intel Core i3 / i5 |
| Memory | 8 GB minimum |
| Disk Space | 256 GB minimum |
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Guest OS | Kali Linux 2026.2 |
| Networking Mode | NAT Network |
| Subnet | 10.0.0.0/24 |
| Kali Linux Address | 10.0.0.2/24 |
| Default Gateway | 10.0.0.1 |
| DNS Server | 8.8.8.8 |

> **Note:** Swap in your own hardware specs where relevant.

---

# 🔗 Software & Download Links

- **7-Zip:** [https://7-zip.org/download.html](https://7-zip.org/download.html)
- **Oracle VirtualBox:** [https://virtualbox.org/wiki/Downloads](https://virtualbox.org/wiki/Downloads)
- **Kali Linux:** [https://kali.org/get-kali](https://kali.org/get-kali)

---

# 📝 Phase Checklist (1 of 6)

- 7-Zip
- Oracle VirtualBox
- Kali Linux
- NAT Network
- Linux Networking
- IPv4
- VirtualBox Snapshots

---

# 🛡️ Build Overview

The first phase of the Networkwalks program breaks down into six milestones:

1. Get 7-Zip installed
2. Set up Oracle VirtualBox
3. Build the VirtualBox NAT Network
4. Pull down and import the Kali Linux VM
5. Assign Kali Linux its network settings
6. Take a snapshot of the finished VM

---
---

# 🚀 Phase 01 — Standing Up the Lab

## 1️⃣ Getting 7-Zip Ready

### Task
Installed **7-Zip** so the Kali Linux VM archive could be unpacked and staged.

### Reasoning
Before the VM can be imported into the hypervisor, its files need to be extracted from the downloaded archive.

**Status:** ✅ Done

---

## 2️⃣ Setting Up Oracle VirtualBox

### Task
Installed and configured **Oracle VirtualBox** to serve as the lab's virtualization layer.

### Reasoning
VirtualBox is what actually hosts Kali Linux as an isolated virtual machine, separate from the host OS.

**Status:** ✅ Done

---

## 3️⃣ Building the NAT Network

### Task
Set up a dedicated **NAT Network** inside VirtualBox specifically for this lab.

### Reasoning
A NAT Network gives the lab machines a contained, controllable virtual network to operate in.

```text
Network Type : NAT Network
Network CIDR : 10.0.0.0/24
DHCP         : Enabled
```

**Status:** ✅ Done

---

## 4️⃣ Importing the Kali Linux VM

### Task
Downloaded the **Kali Linux VM**, imported it into VirtualBox, and attached it to the `NatNetwork` created above.

### Reasoning
Kali Linux serves as the main platform for hands-on security work — labs, practice exercises, and authorized testing.

### VM Details
```text
Operating System : Kali Linux
Version          : 2026.2
Virtualization   : Oracle VirtualBox
Network          : NatNetwork
Login            : kali / kali
```

**Status:** ✅ Done

---

## ⚠️ A Bump in the Road

### Problem: GRUB Rescue Error on Boot

```text
error: ../../../grub-core/fs/fshelp.c:260:file '/boot/grub/i386-pc/normal.mod' not found.
grub rescue>
```

**What Caused It:** The extracted Kali VM files were sitting in a folder synced to OneDrive. Once OneDrive's cloud storage filled up, the VM files ended up incomplete or corrupted — confirmed by red "X" sync-error icons in File Explorer.

**How It Was Fixed:** Relocated the extracted Kali VM folder to a local drive outside any cloud-sync directory, then re-imported it into VirtualBox from scratch.

**Status:** ✅ Fixed

---

## 5️⃣ Configuring Kali's Network Settings

### Task
Set the **Kali Linux network interface's** IP address, subnet mask, gateway, and DNS.

### Reasoning
Correct IP configuration lets Kali Linux talk to the NAT Network and reach outside resources.

```text
IP Address : 10.0.0.2/24
Gateway    : 10.0.0.1
DNS        : 8.8.8.8
```

### Commands Run
```bash
ip a
sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0
ping google.com
```

**Status:** ✅ Done

---

## 6️⃣ Taking a VirtualBox Snapshot

### Task
Captured a **snapshot** of the VM once initial Kali Linux setup was finished.

### Reasoning
Having a snapshot means there's a clean checkpoint to roll back to before diving into future labs and experiments.

**Snapshot Purpose:** Backup & recovery point

**Status:** ✅ Done

---

# 🏗️ How the Lab Fits Together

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

# 🧠 What I Took Away From This

Working through this phase gave me hands-on exposure to:

- Deploying virtual machines
- Configuring VirtualBox
- Setting up Kali Linux
- IPv4 addressing and subnetting
- NAT-based networking
- Configuring Linux network interfaces
- Verifying routing and connectivity
- Troubleshooting cloud-sync storage problems affecting VM files
- Creating and restoring VM snapshots

---

# 🔐 Responsible Use Notice

This lab exists strictly for **learning and authorized cybersecurity practice**.

Any security testing should be limited to systems, networks, applications, or devices you own — or have explicit, documented permission to test.

---

# 👨‍🏫 Mentorship Credit

**Waqas Karim (CCIE)**

Appreciate the technical direction and the opportunity to learn hands-on throughout this internship.

---

# 📊 Phase 01 Status

**6 / 6 Milestones Complete ✅**

> 🔐 **Learn • Practice • Build • Secure**

**Networkwalks Cybersecurity Internship — Week 01**
