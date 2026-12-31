# Cloud Ops Troubleshooting Playbook — Hub-and-Spoke Architecture

## Issue 1: Spoke-to-Spoke Traffic Times Out Despite Allow Rule on Firewall
* **Symptom:** `vm-app-01` (`10.1.1.4`) cannot SSH/connect to `vm-db-01` (`10.2.1.4`), even though Firewall Network Rules allow TCP 22.
* **Root Causes & Fixes:**
  1. **Missing `Allow Forwarded Traffic`:** VNet peering links drop packets whose source IP does not belong to the peered VNet. Enabled *Allow Forwarded Traffic* on both `Hub <-> Spoke-App` and `Hub <-> Spoke-DB` peerings.
  2. **Asymmetric Routing:** `Spoke-App` had a UDR pointing `10.2.0.0/16` to the Firewall, but `Spoke-DB` lacked a return UDR pointing `10.1.0.0/16` back to the Firewall. Return packets bypassed the Firewall, causing stateful connection drops. Added symmetric UDRs on both Spokes.

## Issue 2: Application Rule FQDNs Fail Even When Whitelisted
* **Symptom:** `curl -I https://ubuntu.com` fails with a name resolution error despite being allowed in Firewall Application Rules.
* **Root Cause & Fix:** Forced tunneling (`0.0.0.0/0 -> Firewall`) redirects DNS queries (UDP Port 53) to the Firewall. Enabled **DNS Proxy** on Azure Firewall (or permitted UDP 53 in Network Rules) so FQDNs resolve before Application Rules evaluate HTTP/HTTPS headers.

## Issue 3: Bastion Connection Fails with Timeout
* **Symptom:** Browser SSH via Azure Bastion hangs and times out.
* **Root Cause & Fix:** Verified target VM subnet NSG permits **Inbound TCP Port 22** from `AzureBastionSubnet` (`10.0.1.0/26`).
