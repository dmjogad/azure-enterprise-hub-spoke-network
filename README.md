# Enterprise Hub-and-Spoke Network & Firewall Architecture on Microsoft Azure

## 1. Executive Summary & Business Problem
In enterprise cloud environments, exposing virtual machines directly to the public internet or allowing unrestricted lateral movement between Application and Database tiers creates severe security and compliance risks.

This repository documents the end-to-end architecture, implementation, and operational validation of a **Zero-Trust Hub-and-Spoke Network Topology** on Microsoft Azure aligned with the **Microsoft Cloud Adoption Framework (CAF)**.

### Key Architectural Outcomes
* **Network Isolation:** Segregated multi-tier workloads (`Prod-App` and `Prod-DB`) into isolated Spoke VNets with non-overlapping CIDR blocks.
* **Zero Public IPs on Workloads:** Removed all public IP addresses from Linux VMs, enforcing browser-based SSH over HTTPS (Port 443) exclusively via **Azure Bastion**.
* **Centralized Traffic Inspection:** Forced all outbound internet (`0.0.0.0/0`) and East-West (Spoke-to-Spoke) traffic through a central **Azure Firewall** using symmetric **User Defined Routes (UDRs)**.

---

## 2. Reference Architecture Diagram

```text
                        [ PUBLIC INTERNET ]
                                 |
                     (Inspected & SNAT Translated)
                                 |
+-----------------------------------------------------------------+

|                   HUB-VNET (10.0.0.0/16)                        |
|                                                                 |
|  +---------------------------+   +---------------------------+  |
|  |   AzureBastionSubnet      |   |   AzureFirewallSubnet     |  |
|  |      (10.0.1.0/26)        |   |       (10.0.2.0/26)       |  |
|  |   [ Azure Bastion Std ]   |   |  [ Azure Firewall Std ]   |  |
|  |   (HTTPS 443 Jump Access) |   |  (Private IP: 10.0.2.4)   |  |
|  +---------------------------+   +---------------------------+  |
+-----------------------------------------------------------------+
              ^                                      ^

              | VNet Peering                         | VNet Peering
              | (Allow Forwarded Traffic)            | (Allow Forwarded Traffic)
              v                                      v
+---------------------------------+   +---------------------------------+

|  SPOKE-APP-VNET (10.1.0.0/16)   |   |   SPOKE-DB-VNET (10.2.0.0/16)   |
|                                 |   |                                 |
|  +---------------------------+  |   |  +---------------------------+  |
|  |  snet-app (10.1.1.0/24)   |  |   |  |   snet-db (10.2.1.0/24)   |  |
|  |  [ vm-app-01 (Ubuntu) ]   |  |   |  |   [ vm-db-01 (Ubuntu) ]   |  |
|  |  Private IP: 10.1.1.4     |  |   |  |   Private IP: 10.2.1.4    |  |
|  |  Public IP: None          |  |   |  |   Public IP: None         |  |
|  |  UDR: rt-spoke-app        |  |   |  |   UDR: rt-spoke-db        |  |
|  +---------------------------+  |   |  +---------------------------+  |
+---------------------------------+   +---------------------------------+
```

---

## 3. Network & Security Design Specifications

| Component | Resource Name | Address Space / CIDR | Key Configuration |
| :--- | :--- | :--- | :--- |
| **Hub VNet** | `vnet-hub` | `10.0.0.0/16` | Central connectivity & security boundary |
| **Bastion Subnet** | `AzureBastionSubnet` | `10.0.1.0/26` | Hosts `bastion-hub` (Standard SKU) |
| **Firewall Subnet** | `AzureFirewallSubnet` | `10.0.2.0/26` | Hosts `azfw-hub` (`10.0.2.4`) + Public IP |
| **App Spoke VNet** | `vnet-spoke-app` | `10.1.0.0/16` | Subnet `snet-app` (`10.1.1.0/24`) |
| **DB Spoke VNet** | `vnet-spoke-db` | `10.2.0.0/16` | Subnet `snet-db` (`10.2.1.0/24`) |
| **VNet Peerings** | `Hub <-> Spokes` | Non-overlapping | `Allow Forwarded Traffic` enabled on both links; Spokes not directly peered |
| **Route Tables** | `rt-spoke-app` / `rt-spoke-db` | `0.0.0.0/0` & Cross-Spoke | Next Hop: `Virtual Appliance` (`10.0.2.4`) |

### Firewall Policy Rules (`fw-policy-hub`)
1. **Network Rule Collection (`Allow-Spoke-Traffic` — Priority 100):**
   * Permits TCP ports `22, 3306, 5432` strictly from `10.1.1.0/24` (`snet-app`) to `10.2.1.0/24` (`snet-db`).
2. **Application Rule Collection (`Allow-Web-Updates` — Priority 200):**
   * Whitelists outbound HTTP/HTTPS access only to `*.ubuntu.com` and `ifconfig.me`. All other outbound domains are denied by default.

---

## 4. Operational Validation & Verification Proof

### 4.1 Bidirectional VNet Peering
![VNet Peering Connected](screenshots/01-vnet-peering-connected.png)
*Confirmed `Connected` peering state between `vnet-hub` and both Spokes with `Allow Forwarded Traffic` enabled.*

### 4.2 Effective Routes Validation (UDR Override)
![Effective Routes](screenshots/03-effective-routes-udr.png)
*Inspected `vm-app-01` NIC Effective Routes to verify that `0.0.0.0/0` and `10.2.0.0/16` override default Azure system routes and point to Next Hop `Virtual Appliance (10.0.2.4)`.*

### 4.3 Zero-Public-IP Access via Azure Bastion
![Bastion SSH Session](screenshots/04-bastion-private-ssh.png)
*Established an encrypted browser SSH session to `vm-app-01` (`10.1.1.4`) via Azure Bastion over Port 443 without any Public IP assigned to the VM.*

### 4.4 Positive & Negative Firewall Traffic Tests
![Firewall Verification Tests](screenshots/05-firewall-positive-negative-test.png)
* **Outbound SNAT Test (`curl -s ifconfig.me`):** Returned the Azure Firewall Public IP, proving outbound internet traffic is forced through the Hub Firewall.
* **FQDN Negative Test (`curl -I https://google.com`):** Blocked with `Action: Deny`, confirming unauthorized internet egress is prevented.
* **Symmetric East-West Routing (`ssh azureuser@10.2.1.4`):** Successfully connected from `vm-app-01` to `vm-db-01` across Spokes through the Hub Firewall.

---

## 5. Production Troubleshooting Playbook
See [docs/02-ops-troubleshooting-playbook.md](docs/02-ops-troubleshooting-playbook.md) for real-world Cloud Ops scenarios resolved during this implementation (Asymmetric Routing, Forwarded Traffic drops, and DNS resolution dependencies).
