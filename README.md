# ccna-packet-tracer-labs
Hands-on Cisco Packet Tracer networking labs prepared for **IT Support** and **Network Administrator** roles.

- **Background:** BS IT graduate | Google Cybersecurity Certificate
- **Tools:** Cisco Packet Tracer, Windows CLI (`tracert`, `ping`), Cisco IOS `show` commands
- **Verification Standard:**
  - **Routing labs:** Topology + CLI (`show ip route` / protocol state) + `tracert` path verification
  - **Switching labs:** Topology + `show` commands (`show vlan brief`, `show spanning-tree`, `show etherchannel summary`) + `ping`

## Routing Labs
| Lab | Folder | Key Focus |
| :--- | :--- | :--- |
| Static Routing | `static_routing/` | Manual next-hop/exit-interface routing & `tracert` |
| Floating Static Routing | `floating_static_routing/` | Backup route via Administrative Distance |
| EIGRP (Loopback & Passive Interface) | `eigrp/` | Dynamic routing, loopback advertisement, passive interfaces |
| OSPF (Area 0 & Default Route) | `ospf_prac/` | Single-area OSPF, default-information originate, return route |

## Switching Labs
| Lab | Folder | Key Focus |
| :--- | :--- | :--- |
| VLAN Trunking | `vlan_trunking/` | VLAN segmentation, trunk links, connectivity checks |
| Router-on-a-Stick | `router_on_a_stick/` | Inter-VLAN routing using router subinterfaces |
| Multilayer Switch Inter-VLAN | `router_on_a_multilayer_switch/` | SVI / L3 switching with VLAN trunking |
| Spanning Tree (STP) | `spanning_tree/` | Loop prevention, root/port states |
| EtherChannel Practice | `etherchannel_prac/` | Link aggregation & port-channel verification |
| EtherChannel Routing | `etherchannel_routing/` | Routed port-channels / L3 aggregation |
