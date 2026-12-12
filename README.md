# cse322-packet-tracer-project-Enterprise-Multidepartment-and-Branch-office-Network-Architecture-
Enterprise multi-branch network topology in Cisco Packet Tracer featuring VLAN segmentation, Inter-VLAN routing, OSPF, Extended ACLs, Port Security, and NAT/PAT.

# Enterprise Multi-Branch Network Topology (CSE322)

A multi-site Cisco Packet Tracer network connecting **HQ Network** and **Branch Network** across segmented departmental VLANs.

## Key Features Implemented
- **VLAN & Trunking:** Departmental segmentation across HQ (VLAN 10–70) and Branch (VLAN 80–120) with 802.1Q trunk links.
- **Routing:** Router-on-a-Stick Inter-VLAN routing, OSPF dynamic routing between HQ and Branch routers, and default gateway routing to ISP links.
- **Security & Access Control:** Switch port security and Extended IP ACLs (`HQ-NAT-ACL` / Branch ACLs) controlling inter-branch and external traffic.
- **NAT / PAT:** Port Address Translation (NAT Overload) configured on edge interfaces (`Serial2/0` on `HQ-ROUTER`) to translate internal private subnets (`192.168.100.0/24`, `192.168.101.0/25`, `192.168.102.64/28`) to public IP space.

## Files
- `project.pkt` — Complete Cisco Packet Tracer topology and device configurations.
