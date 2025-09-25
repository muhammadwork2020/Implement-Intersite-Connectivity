# 🔗 AZ-104 Lab 05: Implement Intersite Connectivity

## 📘 Overview
This lab demonstrates how to configure intersite connectivity between segmented virtual networks in Azure. It covers VM deployment, virtual network peering, connection testing, and custom route creation — all aligned with AZ-104 exam objectives.

> **Lab Duration**: ~50 minutes  
> **Region Used**: East US  
> **Resource Group**: `az104-rg5`

---

## 🧱 Architecture Summary
Two virtual networks:
- `CoreServicesVnet` (10.0.0.0/16) — hosts `CoreServicesVM`
- `ManufacturingVnet` (172.16.0.0/16) — hosts `ManufacturingVM`

Peering is configured between both VNets to enable secure communication. A custom route is added to control traffic flow via a future Network Virtual Appliance (NVA).

---

## 🧪 Tasks Breakdown

### ✅ Task 1: Create Core Services VM
- VM Name: `CoreServicesVM`
- VNet: `CoreServicesVnet` (10.0.0.0/16)
- Subnet: `Core` (10.0.0.0/24)
- OS: Windows Server 2019  
- Screenshot: VM Basics tab + Networking tab

---

### ✅ Task 2: Create Manufacturing VM
- VM Name: `ManufacturingVM`
- VNet: `ManufacturingVnet` (172.16.0.0/16)
- Subnet: `Manufacturing` (172.16.0.0/24)
- OS: Windows Server 2019  
- Screenshot: VM Basics tab + Networking tab

---

### ✅ Task 3: Test Connectivity with Network Watcher
- Tool: Connection Troubleshoot
- Source: `CoreServicesVM`
- Destination: `ManufacturingVM`
- Port: 3389 (TCP)
- Result: **UnReachable** (expected pre-peering)  
- Screenshot: Diagnostic result

---

### ✅ Task 4: Configure VNet Peering
- Peering: Bidirectional between `CoreServicesVnet` and `ManufacturingVnet`
- Settings: Allow access + forwarded traffic  
- Screenshot: Peering status showing “Connected”

---

### ✅ Task 5: Test Connectivity via PowerShell
- Command:
  ```powershell
  Test-NetConnection 10.0.0.4 -Port 3389
