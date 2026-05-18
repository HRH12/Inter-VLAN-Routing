# Inter-VLAN Routing Lab (Router-on-a-Stick)

## Scenario
A small company needs communication between three departments using VLANs. Configure the switch and router to allow inter-VLAN communication using Router-on-a-Stick.

---

## Topology

- PC0 → VLAN 10 → Fa0/1-3
- PC1 → VLAN 20 → Fa0/5-10
- PC2 → VLAN 30 → Fa0/11-24
- SW1 Fa0/4 ↔ R1 G0/0 (Trunk Link)

---

## Addressing Table

| Device | Interface | IP Address | VLAN |
|---|---|---|---|
| PC0 | NIC | 192.168.10.5/24 | 10 |
| PC1 | NIC | 192.168.20.5/24 | 20 |
| PC2 | NIC | 192.168.30.5/24 | 30 |
| R1 | G0/0.10 | 192.168.10.1/24 | 10 |
| R1 | G0/0.20 | 192.168.20.1/24 | 20 |
| R1 | G0/0.30 | 192.168.30.1/24 | 30 |
| SW1 | VLAN 99 | 192.168.99.2/24 | 99 |

---
<img width="810" height="522" alt="IP-VLAN" src="https://github.com/user-attachments/assets/800f1b5e-c1c5-43db-8e61-6686c00b598b" />



## Objectives

- Assign IP addresses
- Configure default gateway on SW1
- Create and name VLANs
- Assign VLANs to switch ports
- Configure static trunking
- Configure native VLAN
- Disable DTP
- Change device hostnames
- Verify inter-VLAN connectivity

---
# Step 4 — Verification

## Verify VLANs

```bash
show vlan brief
```

## Verify Trunking

```bash
show interfaces trunk
```

## Verify Router Interfaces

```bash
show ip interface brief
```
---

# Expected Results

✅ VLANs created and assigned correctly  
✅ Static trunk operational  
✅ Native VLAN configured  
✅ DTP disabled  
✅ PCs can communicate between VLANs  
✅ Router-on-a-Stick functioning properly  
