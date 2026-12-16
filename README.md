# Cybersecurity Lab Environment Setup

### Building an Isolated Virtual Lab for Penetration Testing and Ethical Hacking Practice

![Platform](https://img.shields.io/badge/Platform-VirtualBox-blue)
![Attacker](https://img.shields.io/badge/Attacker-Kali%20Linux-557C94)
![Target](https://img.shields.io/badge/Target-Windows%2010-0078D4)
![Network](https://img.shields.io/badge/Network-NAT%20Network-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 1. Project Overview

This project involved configuring an isolated virtual cybersecurity laboratory using Oracle VirtualBox, Kali Linux, and Windows 10.

The environment was designed to simulate a small internal network consisting of an attacker machine and a target machine. A dedicated NAT Network was configured to enable communication between the virtual machines while maintaining separation from the host machine's broader network.

The lab provides a controlled environment for practicing network reconnaissance, scanning, penetration testing, and other cybersecurity exercises.

## 2. Existing Environment

Oracle VirtualBox, Kali Linux, and a Windows 10 Client VM were already installed on my host machine from previous personal lab projects.

For this assignment, I reused the existing virtual machines and reconfigured their network settings to meet the Networkwalks lab requirements.

This involved creating a custom NAT Network, assigning static IP addresses, verifying connectivity, and establishing clean snapshots for future exercises.

## 3. Lab Architecture

The following diagram illustrates the configured virtual network:

```text
                 HOST MACHINE
                       |
                Oracle VirtualBox
                       |
                NAT Network
                 10.0.0.0/24
                       |
              +--------+--------+
              |                 |
         Kali Linux          Windows 10
         10.0.0.2            10.0.0.10
         ATTACKER             TARGET
              |                 |
              +--------+--------+
                       |
                Network Testing
```

Both virtual machines operate within the same subnet, allowing controlled communication and testing.

## 4. Lab Configuration

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Attacker Machine | Kali Linux 2026.2 |
| Target Machine | Windows 10 Client |
| Network Mode | NAT Network |
| Network Name | NatNetwork |
| Network Subnet | 10.0.0.0/24 |
| Kali IP Address | 10.0.0.2/24 |
| Windows IP Address | 10.0.0.10/24 |
| Default Gateway | 10.0.0.1 |
| DNS Server | 8.8.8.8 |

## 5. Implementation Summary

### Step 1 – VirtualBox Network Configuration

Created a dedicated NAT Network named `NatNetwork` using the subnet `10.0.0.0/24`.

Configured the virtual machines to use this network to enable communication between the attacker and target systems.

### Step 2 – Kali Linux Configuration

Configured the Kali Linux virtual machine with:

- Static IP: `10.0.0.2`
- Subnet: `/24`
- Gateway: `10.0.0.1`
- DNS: `8.8.8.8`

Also configured a shared Downloads folder between the host and Kali Linux for transferring lab resources.

### Step 3 – Windows 10 Target Configuration

Connected the existing Windows 10 virtual machine to the same NAT Network.

Configured:

- Static IP: `10.0.0.10`
- Subnet: `/24`
- Gateway: `10.0.0.1`
- DNS: `8.8.8.8`

Adjusted Windows Defender Firewall settings to permit ICMP ping testing during the lab setup.

### Step 4 – Snapshot Configuration

Shut down both virtual machines and created snapshots to preserve the configured lab environment.

These snapshots provide a recovery point for subsequent cybersecurity exercises.

## 6. Network Verification

Connectivity was tested in both directions to confirm communication between the virtual machines.

| Verification | Command | Expected Result |
|---|---|---|
| Kali IP Configuration | `ip a` | `10.0.0.2` |
| Windows IP Configuration | `ipconfig` | `10.0.0.10` |
| Kali to Windows | `ping 10.0.0.10` | Successful replies |
| Windows to Kali | `ping 10.0.0.2` | Successful replies |
| Internet Connectivity | Open Firefox on Kali | Google loads successfully |

### Evidence 1 – Kali Linux to Windows 10

The screenshot below demonstrates successful ICMP communication from the Kali Linux attacker machine to the Windows 10 target.

![Kali Linux Ping Test](Screenshots/Kali_ping.png)

### Evidence 2 – Windows 10 to Kali Linux

The screenshot below demonstrates successful ICMP communication in the reverse direction.

![Windows Ping Test](Screenshots/Windows_ping.png)

## 7. Troubleshooting & Resolutions

### Issue 1 – Kali Linux Internet Connectivity

**Problem:**

After configuring the static IP address, Kali Linux experienced internet connectivity issues.

**Investigation and Resolution:**

Used NetworkManager to modify the connection's Duplicate Address Detection timeout setting.

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0

sudo nmcli connection down "Wired connection 1"

sudo nmcli connection up "Wired connection 1"
```

**Result:**

Restored network connectivity and verified internet access through Firefox.

### Issue 2 – Kali Linux Unable to Ping Windows

**Problem:**

Kali Linux was unable to communicate with the Windows target machine through ICMP ping requests.

**Observed Behaviour:**

Ping requests failed with connectivity errors, including `Destination Host Unreachable`.

**Investigation and Resolution:**

Identified Windows Defender Firewall as the source of the ICMP communication restriction.

Adjusted firewall settings during the lab exercise to permit ping testing.

**Result:**

Successfully established bidirectional communication between both virtual machines.

## 8. Key Learnings

**Virtualization and Network Isolation**
- Configuring virtual machines using Oracle VirtualBox.
- Understanding NAT Network configuration.
- Establishing communication between isolated virtual machines.

**Network Configuration**
- Assigning static IPv4 addresses.
- Understanding subnet masks, gateways, and DNS.
- Working with NetworkManager through `nmcli`.

**Network Troubleshooting**
- Diagnosing connectivity issues using ICMP.
- Investigating firewall restrictions.
- Verifying network connectivity between different operating systems.

**Lab Management**
- Configuring shared folders between host and guest systems.
- Creating VM snapshots for recovery.
- Maintaining a reusable cybersecurity testing environment.

## 9. Repository Structure

```text
Cybersecurity-Lab-Setup/
│
├── README.md
│
├── Documentation/
│   └── Lab-Configuration.md
│
└── Screenshots/
    ├── Kali_ping.png
    └── Windows_ping.png
```

## 10. Conclusion

This project established a functional virtual cybersecurity laboratory consisting of Kali Linux and Windows 10 machines connected through a custom NAT Network.

The successful bidirectional connectivity tests confirmed that the virtual machines could communicate within the configured environment.

The lab now serves as a reusable foundation for subsequent cybersecurity exercises involving reconnaissance, network scanning, and penetration testing.

## 11. Disclaimer

This environment was configured for educational purposes as part of the Networkwalks Cybersecurity Training Program.

All security testing activities are intended to be conducted within authorized and controlled lab environments.

---

**Author:** Khatija Fatima

**Program:** Networkwalks Cybersecurity Training Program
