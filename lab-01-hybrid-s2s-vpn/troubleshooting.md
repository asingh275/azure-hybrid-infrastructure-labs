# Session 1: Branch LAN & Out-of-Band SSH Setup

## Overview
This lab sets up basic Layer-3 connectivity on the `Fundy Harbour Logistics` branch network (`192.168.10.0/24`) between the Ubuntu client (`Test Host`) and the branch gateway (`vyos-branch-fw01`). It also configures an isolated out-of-band (OOB) management interface so configuration and troubleshooting can be done over SSH from macOS without disrupting the lab data plane.

## Topology & IP Addressing

| Host / Device | Interface | Network / Role | IP Address | Gateway / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `vyos-branch-fw01` | `eth0` | WAN (UTM Shared Network) | DHCP | Upstream connectivity |
| `vyos-branch-fw01` | `eth1` | Branch LAN Gateway | `192.168.10.1/24` | Default gateway for branch clients |
| `Test Host` | `enp0s1` | Branch LAN Data Plane | `192.168.10.10/24` | Default route via `192.168.10.1` |
| `Test Host` | `enp0s2` | Out-of-Band Management | DHCP (`192.168.64.x`) | Dedicated SSH access from macOS |

## What Was Configured
* **Branch LAN (`192.168.10.0/24`):** Assigned `192.168.10.1/24` to `eth1` on `vyos-branch-fw01` and configured `enp0s1` on `Test Host` statically as `192.168.10.10/24` with `192.168.10.1` as its default gateway.
* **Out-of-Band Management (`enp0s2`):** Added a second UTM network adapter on the Shared Network segment and enabled `openssh-server` on `Test Host` for reliable SSH management from macOS.
* **Persistent Netplan Configs:** Stored `/etc/netplan/99-branch-lan.yaml` and `/etc/netplan/99-mgmt.yaml` with `600` permissions so both interfaces persist across reboots.

## Verification
* Confirmed `enp0s1` (`192.168.10.10/24`) and `enp0s2` (`192.168.64.x/24`) are `UP` via `ip -br a`.
* Verified static default route (`default via 192.168.10.1 dev enp0s1`) via `ip route`.
* Tested ICMP reachability from `Test Host` to `vyos-branch-fw01` (`ping -c 3 192.168.10.1` — 3/3 packets received, 0% packet loss, ~1.9 ms RTT).

### Screenshots
* `screenshots/lab01-testhost-ip-ping-vyos.png` — Interface status, routing table, and ping verification to `192.168.10.1`.

## Troubleshooting & Lessons Learned

### 1. Gateway Unreachable (`192.168.10.1`)
* **Issue:** Pinging `192.168.10.1` from `Test Host` initially failed because `eth1` on VyOS did not have its IPv4 address assigned and committed yet.
* **Resolution:** Configured `192.168.10.1/24` on `eth1`, committed and saved the VyOS configuration, and re-verified ICMP reachability.

### 2. Netplan YAML Syntax Error
* **Issue:** Running `netplan apply` failed on `/etc/netplan/99-branch-lan.yaml` due to stray/misaligned content above `network:`.
* **Resolution:** Removed the malformed file and rewrote clean YAML with standard 2-space indentation and `600` file permissions.

### 3. `dhclient` Not Installed on Ubuntu
* **Issue:** Attempting to pull a temporary DHCP lease on `enp0s2` returned `dhclient: command not found`.
* **Resolution:** Brought the link up manually (`ip link set enp0s2 up`) and used `dhcpcd` to obtain a `192.168.64.x` address for SSH access.

### 4. SSH Session Dropped During `netplan try` / `netplan apply`
* **Issue:** Applying Netplan directly over the active `enp0s2` SSH session reset the network interfaces and severed the connection mid-command.
* **Resolution:** Validated the syntax with `netplan generate` and ran `netplan apply` in a detached background session (`setsid -f sh -c 'sleep 2 && netplan apply'`), then reconnected via SSH to confirm the final state.

## Next Steps
* Configure outbound NAT/masquerade and baseline firewall rules on `vyos-branch-fw01` (`eth0`).
* Start with Azure side of lab. 

---

## Session 2 (2026-12-11): VyOS Outbound NAT & Stateful Firewall

### What I Worked On
* Configured source NAT (`masquerade`) on `vyos-branch-fw01` out `eth0` for `192.168.10.0/24` so `Test Host` (`192.168.10.10`) can reach external destinations (`1.1.1.1`, `google.com`).
* Set up stateful firewall rules on VyOS using global state tracking (`established` / `related` accepted, `invalid` dropped) along with `forward` and `input` filters (`default-action drop`).
* Verified outbound connectivity from `Test Host` and checked NAT translation entries and firewall rule packet counters on `vyos-branch-fw01`.

### Doubts & Things That Clicked
* **How `192.168.64.2` reaches the public internet:** Even though `eth0` gets a private IP on UTM's Shared Network and feels isolated from my Mac, UTM's Shared Network acts like a virtual NAT router that shares my Mac's network connection outward. Traffic from `Test Host` goes through two NAT hops—first masqueraded to `eth0`'s IP on VyOS, then translated again by UTM Shared Network through my Mac's connection.
* **Why input rule 30 (`UDP` 67 -> 68) is there:** Since `eth0` uses DHCP, VyOS needs inbound DHCP lease offers and renewals (`UDP` source port `67`, destination port `68`) to reach the router even when the `input` filter defaults to `drop`.
* **Why `forward` rule 10 counters jumped while `input` rule 20 only bumped slightly:** Pinging `1.1.1.1` passes *through* the router (`forward` chain), whereas pinging `192.168.10.1` is aimed *at* the router itself (`input` chain), with return traffic handled automatically by connection tracking.

### Next Up
* Plan non-overlapping Azure VNet/subnet IP space and start standing up the Azure side for the hybrid site-to-site VPN.
