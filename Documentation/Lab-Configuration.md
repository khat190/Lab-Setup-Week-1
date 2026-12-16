# Lab Configuration – Cybersecurity Testing Environment

## 1. Introduction

This document provides the technical configuration details of the virtual cybersecurity laboratory established using Oracle VirtualBox.

The environment consists of two virtual machines:

- Kali Linux – Attacker machine.
- Windows 10 – Target machine.

Both machines were configured to operate within a dedicated NAT Network using static IPv4 addresses.

## 2. Network Topology

| Parameter | Value |
|---|---|
| Network Name | NatNetwork |
| Network Type | NAT Network |
| Network Address | 10.0.0.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.0.1 |
| DNS Server | 8.8.8.8 |

### IP Address Allocation

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | 10.0.0.2/24 | Attacker |
| Windows 10 | 10.0.0.10/24 | Target |

Both virtual machines belong to the same IPv4 subnet, allowing direct communication within the virtual network.

## 3. VirtualBox Network Configuration

A custom NAT Network named `NatNetwork` was created through VirtualBox Network Manager.

The following configuration was applied:

- Network type: NAT Network.
- Network name: NatNetwork.
- IPv4 subnet: 10.0.0.0/24.
- Network gateway: 10.0.0.1.

The network adapters of both virtual machines were configured to use this NAT Network.

This configuration allows the virtual machines to communicate with each other while supporting external network access through VirtualBox NAT.

## 4. Kali Linux Configuration

### 4.1 Network Settings

Kali Linux was configured with the following static network parameters:

| Parameter | Value |
|---|---|
| IPv4 Address | 10.0.0.2 |
| Subnet Prefix | /24 |
| Gateway | 10.0.0.1 |
| DNS | 8.8.8.8 |
| Network Interface | Wired Connection |

### 4.2 Network Verification Commands

The following commands were used to inspect the network configuration.

**Display network interfaces and IP addresses:**

```bash
ip a
```

**Display routing information:**

```bash
ip route
```

**Display NetworkManager connections:**

```bash
nmcli connection show
```

**Test connectivity with Windows:**

```bash
ping 10.0.0.10
```

### 4.3 Troubleshooting Internet Connectivity

After configuring the static IP address, Kali Linux experienced internet connectivity issues.

The issue was addressed by modifying the Duplicate Address Detection timeout parameter through NetworkManager.

Commands executed:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0

sudo nmcli connection down "Wired connection 1"

sudo nmcli connection up "Wired connection 1"
```

The network connection was restarted to apply the changes.

Internet connectivity was subsequently verified using Firefox.

### 4.4 Shared Folder Configuration

A shared Downloads folder was configured between the Windows host and Kali Linux virtual machine.

This allowed lab resources to be transferred between the host and guest operating systems without repeatedly downloading files.

## 5. Windows 10 Configuration

### 5.1 Network Settings

The Windows 10 virtual machine was configured with the following static network parameters:

| Parameter | Value |
|---|---|
| IPv4 Address | 10.0.0.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.0.1 |
| Preferred DNS | 8.8.8.8 |

### 5.2 Network Verification Commands

**Display IP configuration:**

```cmd
ipconfig
```

**Test connectivity with Kali Linux:**

```cmd
ping 10.0.0.2
```

### 5.3 Firewall Configuration

During the initial connectivity tests, Windows Defender Firewall restricted incoming ICMP echo requests.

Firewall settings were adjusted during the lab exercise to permit ping communication.

For a more secure configuration in future lab sessions, an inbound ICMP Echo Request rule restricted to the lab network can be used instead of disabling the firewall.

## 6. Connectivity Testing

Bidirectional connectivity was tested to verify communication between the two virtual machines.

### Test 1 – Kali Linux to Windows 10

Command:

```bash
ping 10.0.0.10
```

Expected result:

Successful ICMP echo replies from the Windows target machine.

### Test 2 – Windows 10 to Kali Linux

Command:

```cmd
ping 10.0.0.2
```

Expected result:

Successful ICMP echo replies from the Kali Linux machine.

### Test 3 – Kali Linux Internet Connectivity

Opened Firefox in Kali Linux and accessed Google to verify external network connectivity.

### Verification Summary

| Test | Source | Destination | Result |
|---|---|---|---|
| ICMP Test 1 | Kali Linux | Windows 10 | Successful |
| ICMP Test 2 | Windows 10 | Kali Linux | Successful |
| Internet Test | Kali Linux | External Network | Successful |

## 7. Snapshot Management

After completing the network configuration and connectivity verification:

1. Shut down both virtual machines.
2. Open VirtualBox.
3. Create a snapshot of the Kali Linux VM.
4. Create a snapshot of the Windows 10 VM.

These snapshots preserve the configured environment and provide a recovery point for future exercises.

## 8. Troubleshooting Summary

| Issue | Cause | Resolution |
|---|---|---|
| Kali internet connectivity failure | Connectivity issue following static IP configuration | Modified DAD timeout using NetworkManager |
| Kali unable to ping Windows | Windows Firewall restricted ICMP traffic | Adjusted firewall settings for lab testing |

## 9. Final Configuration Summary

The final lab environment consisted of:

- One Kali Linux attacker machine.
- One Windows 10 target machine.
- One custom NAT Network.
- Static IP addressing for both virtual machines.
- Bidirectional ICMP connectivity.
- Verified internet access from Kali Linux.
- Shared folder configuration.
- Recovery snapshots for both virtual machines.

The environment was successfully configured and verified for subsequent cybersecurity training exercises.

---

**Author:** Khatija Fatima

**Project:** Networkwalks – Week 1 Cybersecurity Lab Setup
