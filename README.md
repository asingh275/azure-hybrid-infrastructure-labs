# Azure Hybrid Infrastructure & Identity Labs

End-to-end cloud networking, hybrid connectivity, identity governance, and operational support labs built around a simulated multi-department enterprise environment (**Fundy Harbour Logistics**).

## Simulated Environment: Fundy Harbour Logistics
All labs in this repository model a single cohesive organization—**Fundy Harbour Logistics**, an 85-user regional logistics company spanning **Operations, Finance, Sales, and IT**—rather than disconnected one-off tutorials.

### Network & Naming Standards
| Component | Standard / Value | Purpose |
| :--- | :--- | :--- |
| **On-Premises Branch LAN** | `192.168.10.0/24` | Simulated branch office network |
| **On-Premises Gateway / FW** | `vyos-branch-fw01` (`192.168.10.1`) | Virtual router/firewall terminating IPsec S2S VPN |
| **On-Premises Test Client** | `Test Host` (`192.168.10.10`) | End-user workstation used for connectivity & policy testing |
| **Azure Virtual Network** | `vnet-fundy-hub` (`10.0.0.0/16`) | Core Azure hub network |
| **Azure Gateway Subnet** | `GatewaySubnet` (`10.0.255.0/27`) | Dedicated subnet hosting `VpnGw1AZ` VPN Gateway |
| **Azure Application Subnet** | `snet-app` (`10.0.1.0/24`) | Private workload subnet protected by subnet-level NSG |
| **Azure Workload VM** | `vm-app-01` (`10.0.1.4`) | Private-only internal application host (no public IP) |

---

## Labs Index

1. **[Lab 01: Hybrid Site-to-Site IPsec VPN](./lab-01-hybrid-s2s-vpn/README.md)** *(In Progress)*
   * Route-based **IKEv2 Site-to-Site IPsec VPN** connecting an on-premises **VyOS** virtual router (`192.168.10.0/24`) to an **Azure VPN Gateway (`VpnGw1AZ`)** (`10.0.0.0/16`).
   * Subnet-level NSG enforcement (`Allow 192.168.10.0/24` $\rightarrow$ `snet-app`; `Deny Internet Inbound`), effective route verification, and end-to-end private connectivity testing.
2. **[Lab 02: Entra ID, RBAC & Endpoint Governance](./lab-02-entra-m365-intune-identity/README.md)** *(Planned)*
   * Department-based security groups, least-privilege Azure RBAC assignments, Conditional Access baseline policies, and Intune device compliance workflows.
3. **[Lab 03: Azure Monitor, Alerting & Incident RCA](./lab-03-monitoring-incidents-support/README.md)** *(Planned)*
   * Log Analytics workspace integration, VPN tunnel/VM health alerting, and structured Tier-2/Tier-3 Root Cause Analysis (RCA) documentation.

---

## Repository Structure

```text
azure-hybrid-infrastructure-labs/
├── README.md                                  # Portfolio overview & architecture standards
├── lab-01-hybrid-s2s-vpn/                     # Hybrid S2S VPN architecture, sanitized configs & evidence
├── lab-02-entra-m365-intune-identity/         # Identity, RBAC & endpoint governance lab
├── lab-03-monitoring-incidents-support/       # Monitoring, alerting & incident RCA runbooks
└── scripts-and-playbooks/                     # Reusable PowerShell & CLI administration scripts