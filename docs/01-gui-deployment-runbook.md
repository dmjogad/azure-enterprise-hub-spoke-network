# Azure Portal (GUI) Deployment Runbook — Hub-and-Spoke Network Architecture

This runbook provides step-by-step instructions to provision, configure, validate, and decommission the **Enterprise Hub-and-Spoke Network & Firewall Architecture** via the Microsoft Azure Portal.

---

## Phase 1: Resource Group & Virtual Networks

1. **Create Resource Group:**
   * Navigate to **Resource groups** > **+ Create**.
   * **Name:** `rg-hub-spoke-prod` | **Region:** `Central India` > **Review + create** > **Create**.

2. **Create Hub VNet (`vnet-hub`):**
   * Navigate to **Virtual networks** > **+ Create**.
   * **Resource group:** `rg-hub-spoke-prod` | **Name:** `vnet-hub` | **Region:** `Central India`.
   * Under **IP addresses**, set Address Space to `10.0.0.0/16` and configure two dedicated subnets:
     * `AzureBastionSubnet` — `10.0.1.0/26`
     * `AzureFirewallSubnet` — `10.0.2.0/26`
   * Click **Review + create** > **Create**.

3. **Create Application Spoke VNet (`vnet-spoke-app`):**
   * Navigate to **Virtual networks** > **+ Create**.
   * **Name:** `vnet-spoke-app` | **Region:** `Central India` | **Address space:** `10.1.0.0/16`.
   * **Subnet:** `snet-app` (`10.1.1.0/24`) > **Review + create** > **Create**.

4. **Create Database Spoke VNet (`vnet-spoke-db`):**
   * Navigate to **Virtual networks** > **+ Create**.
   * **Name:** `vnet-spoke-db` | **Region:** `Central India` | **Address space:** `10.2.0.0/16`.
   * **Subnet:** `snet-db` (`10.2.1.0/24`) > **Review + create** > **Create**.

---

## Phase 2: Bidirectional VNet Peering

1. Open **`vnet-hub`** > **Settings** > **Peerings** > **+ Add**.
2. **Configure Hub <-> App Spoke Peering:**
   * **This virtual network:** Peering link name: `peer-hub-to-app`.
   * Check **Allow 'vnet-hub' to access 'vnet-spoke-app'**.
   * Check **Allow 'vnet-hub' to receive forwarded traffic from 'vnet-spoke-app'**.
   * **Remote virtual network:** Peering link name: `peer-app-to-hub` | Virtual network: `vnet-spoke-app`.
   * Check **Allow 'vnet-spoke-app' to access 'vnet-hub'**.
   * Check **Allow 'vnet-spoke-app' to receive forwarded traffic from 'vnet-hub'**.
   * Click **Add**.
3. **Configure Hub <-> DB Spoke Peering:**
   * Repeat Step 2 for **`vnet-spoke-db`** (`peer-hub-to-db` and `peer-db-to-hub`), ensuring **Allow forwarded traffic** is checked on both ends.
4. **Validation:** Confirm both peerings display **Peering status: `Connected`** *(Capture Screenshot: `01-vnet-peering-connected.png`)*.

---

## Phase 3: Azure Firewall & Policy Configuration

1. **Deploy Azure Firewall:**
   * Navigate to **Firewalls** > **+ Create**.
   * **Resource group:** `rg-hub-spoke-prod` | **Name:** `azfw-hub` | **Region:** `Central India`.
   * **Firewall tier:** `Standard` | **Firewall management:** Create new Firewall Policy (`fw-policy-hub`).
   * **Choose a virtual network:** `Use existing` (`vnet-hub`).
   * **Public IP address:** Create new (`pip-azfw`) > **Review + create** > **Create**.
2. **Record Firewall Private IP:**
   * Once deployed, open **`azfw-hub`** > **Overview** and note the **Private IP address** (typically `10.0.2.4`).
3. **Configure Network Rule (East-West Spoke Traffic):**
   * Open **`fw-policy-hub`** > **Settings** > **Network rules** > **+ Add a rule collection**.
   * **Name:** `Allow-Spoke-Traffic` | **Priority:** `100` | **Action:** `Allow`.
   * **Rule:** Name: `App-to-DB` | Source: `10.1.1.0/24` | Protocol: `TCP` | Destination Ports: `22, 3306, 5432` | Destination IP: `10.2.1.0/24` > **Add**.
4. **Configure Application Rule (Outbound FQDN Filtering):**
   * Open **`fw-policy-hub`** > **Settings** > **Application rules** > **+ Add a rule collection**.
   * **Name:** `Allow-Web-Updates` | **Priority:** `200` | **Action:** `Allow`.
   * **Rule:** Name: `Allow-Ubuntu-Test` | Source: `10.1.1.0/24, 10.2.1.0/24` | Protocol: `http, https` | Destination Type: `FQDN` | Target FQDNs: `*.ubuntu.com, ifconfig.me` > **Add** *(Capture Screenshot: `02-firewall-rules-policy.png`)*.

---

## Phase 4: Symmetric User Defined Routes (UDRs)

1. **App Spoke Route Table (`rt-spoke-app`):**
   * Navigate to **Route tables** > **+ Create** > **Name:** `rt-spoke-app` | **Region:** `Central India` > **Create**.
   * Open **`rt-spoke-app`** > **Settings** > **Routes** > **+ Add**:
     * **Route 1:** Name: `To-Firewall-Internet` | Address prefix: `0.0.0.0/0` | Next hop type: `Virtual appliance` | Next hop address: `10.0.2.4`.
     * **Route 2:** Name: `To-Spoke-DB` | Address prefix: `10.2.0.0/16` | Next hop type: `Virtual appliance` | Next hop address: `10.0.2.4`.
   * Go to **Subnets** > **+ Associate** > Select `vnet-spoke-app` / `snet-app` > **OK**.

2. **DB Spoke Route Table (`rt-spoke-db`):**
   * Create a second route table named **`rt-spoke-db`** in `Central India`.
   * Add two symmetric routes:
     * **Route 1:** `0.0.0.0/0` -> Next hop: `Virtual appliance` (`10.0.2.4`).
     * **Route 2:** `10.1.0.0/16` -> Next hop: `Virtual appliance` (`10.0.2.4`).
   * Associate **`rt-spoke-db`** with `vnet-spoke-db` / `snet-db`.

---

## Phase 5: Azure Bastion & Zero-Public-IP Workloads

1. **Deploy Azure Bastion:**
   * Navigate to **Bastions** > **+ Create**.
   * **Name:** `bastion-hub` | **Region:** `Central India` | **Tier:** `Standard`.
   * **Virtual network:** `vnet-hub` (auto-selects `AzureBastionSubnet`) | **Public IP:** Create new (`pip-bastion`) > **Create**.

2. **Deploy App VM (`vm-app-01`):**
   * Navigate to **Virtual machines** > **+ Create** > **Azure virtual machine**.
   * **Name:** `vm-app-01` | **Image:** `Ubuntu Server 22.04 LTS` | **Size:** `Standard_B1s`.
   * **Networking tab:** Virtual network: `vnet-spoke-app` | Subnet: `snet-app` | **Public IP:** `None` > **Review + create** > **Create**.

3. **Deploy DB VM (`vm-db-01`):**
   * Create **`vm-db-01`** with the same specifications inside `vnet-spoke-db` / `snet-db` with **Public IP:** `None`.

---

## Phase 6: Operational Verification & Cleanup

1. **Verify Effective Routes:**
   * Open **`vm-app-01`** > **Networking** > Click the **Network Interface** name > **Help** > **Effective routes**.
   * Confirm `0.0.0.0/0` and `10.2.0.0/16` resolve to **Next Hop Type: `Virtual Appliance` (`10.0.2.4`)** *(Capture Screenshot: `03-effective-routes-udr.png`)*.
2. **Connect via Azure Bastion:**
   * Open **`vm-app-01`** > **Connect** > **Bastion** > Enter credentials > Click **Connect** to launch the browser SSH terminal *(Capture Screenshot: `04-bastion-private-ssh.png`)*.
3. **Execute Traffic Validation Tests:**
   ```bash
   # 1. Verify outbound SNAT translation via Hub Firewall Public IP
   curl -s ifconfig.me

   # 2. Negative test: Verify non-whitelisted FQDN is blocked by Firewall
   curl -I https://google.com

   # 3. Verify symmetric East-West routing to DB Spoke via Hub Firewall
   ssh azureuser@10.2.1.4
   ```
   *(Capture Screenshot: `05-firewall-positive-negative-test.png`)*.
4. **Cost Cleanup:**
   * Navigate to **Resource groups** > **`rg-hub-spoke-prod`** > **Delete resource group** to decommission all hourly-billed resources (Azure Firewall and Bastion) upon completing validation.
