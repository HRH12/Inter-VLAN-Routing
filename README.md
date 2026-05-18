# Inter-VLAN Routing Lab (Router-on-a-Stick)

## Scenario
A small company needs communication between three departments using VLANs. Configure the switch and router to allow inter-VLAN communication using Router-on-a-Stick.

---

## Topology

- PC0 → VLAN 10 → Fa0/1-3
- PC1 → VLAN 20 → Fa0/5-10
- PC2 → VLAN 30 → Fa0/11-24
- SW1 Fa0/4 ↔ R1 G0/0 (Trunk Link)
<img width="1117" height="562" alt="layout-Inter-vlan" src="https://github.com/user-attachments/assets/c2d0be32-07bd-4809-841e-ce3d3aee5c3e" />

---

## Addressing Table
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
