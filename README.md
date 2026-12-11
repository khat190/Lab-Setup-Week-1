# Cybersecurity Lab Environment Setup

**Building an isolated virtual lab for penetration testing and ethical hacking practice**

## Project Overview
This project focuses on setting up a virtual cybersecurity and penetration-testing laboratory using VirtualBox, Kali Linux, and a Windows 10 target machine. The purpose is to create a controlled environment where network scanning, reconnaissance, and other security-testing activities can be performed safely and repeatedly.

## Pre-existing Setup
I already had Oracle VirtualBox, Kali Linux, and a Windows 10 Client VM installed on my host machine from previous personal lab projects. For this specific project, I utilized my existing VMs and re-configured their network settings to meet the requirements of the Networkwalks lab environment (NAT Network).

## Objectives
- Create a private NAT Network for the lab.
- Configure static IP addresses for both Kali and Windows.
- Verify connectivity (Ping tests) between all VMs.
- Take a clean snapshot for recovery.

## Lab Configuration (My Setup)
| Component | Configuration |
| :--- | :--- |
| Host OS | [Your Laptop OS, e.g., Windows 11] |
| Host RAM | [Your Laptop RAM, e.g., 16 GB] |
| Hypervisor | VirtualBox [Your Version, e.g., 7.0] |
| Attacker OS | Kali Linux 2026.2 |
| Target OS | Windows 10 |
| Virtual Network | NAT Network |
| Network Address | 10.0.0.0/24 |
| Kali IP Address | 10.0.0.2/24 |
| Windows IP Address | 10.0.0.10/24 |
| Default Gateway | 10.0.0.1 |
| DNS Server | 8.8.8.8 |

## Lab Setup Procedure
**Step 1: VirtualBox Network Setup**
Created a dedicated NAT Network named `NatNetwork` with the subnet `10.0.0.0/24`. This allows the VMs to communicate with each other while still having internet access.

**Step 2: Kali Linux Setup**
Imported the Kali Linux VM. Set the network adapter to the NAT Network. Configured a manual static IP (`10.0.0.2`), gateway (`10.0.0.1`), and DNS (`8.8.8.8`). Shared a `/downloads` folder from the host machine.

**Step 3: Windows 10 Target Setup**
Configured my existing Windows 10 VM onto the same NAT Network. Set the static IP to `10.0.0.10`, gateway `10.0.0.1`, and DNS `8.8.8.8`. Turned off the Windows Firewall to allow ICMP (ping) requests.

**Step 4: Snapshots**
Shut down both VMs and took a clean snapshot of each to preserve this baseline configuration for future labs.


## Lab Verification
| Test | Command | Result |
| :--- | :--- | :--- |
| Check IP address | `ip a` (on Kali) | `10.0.0.2` displayed |
| Windows to Kali | `ping 10.0.0.2` (on Windows) | Successful replies |
| Kali to Windows | `ping 10.0.0.10` (on Kali) | Successful replies |
| Internet Access | Open Firefox on Kali | Google loaded successfully |



## Problems Encountered & Solutions
**Problem 1: Kali 2026 Internet Issue**
After setting the static IP, Kali lost internet connectivity due to a known VirtualBox bug with Kali 2026+.
**Solution:** Ran the following commands in the Kali terminal:
`sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0`
`sudo nmcli connection down "Wired connection 1"`
`sudo nmcli connection up "Wired connection 1"`

**Problem 2: Kali could not ping Windows**
Kali kept getting "Destination Host Unreachable" when pinging the Windows VM.
**Solution:** Discovered that Windows Defender Firewall was blocking ICMP echo requests. Turned off the firewall for Private and Public networks, and the ping succeeded.

## What I Learned
**Network Segmentation & Attack Surface**: Transitioning from standard NAT to a custom NAT Network (10.0.0.0/24) effectively isolated the lab environment. This setup mimics a real-world internal network segment, allowing for multi-VM interaction while preventing the target (Windows 10) from being exposed to the host's broader network.

**NetworkManager (nmcli) & DAD Conflict**: Encountered a known edge case with Kali Linux 2026.2 and VirtualBox 7 where static IP assignment caused a connectivity drop. Resolved by disabling Duplicate Address Detection (DAD) via nmcli (ipv4.dad-timeout 0), demonstrating the need to understand underlying Linux network daemons rather than relying solely on GUIs.
## Author
**Khatija Fatima**

