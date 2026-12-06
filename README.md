# Project 01 | Small Office Network

![Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-087EA4) ![IPv4](https://img.shields.io/badge/Network-IPv4-475569) ![Project](https://img.shields.io/badge/Project-01-2563EB)

## ภาพรวมโครงการ
โครงการส่วนบุคคลสำหรับฝึกออกแบบและจำลองระบบเครือข่ายสำนักงานขนาดเล็กด้วย Cisco Packet Tracer แบ่งผู้ใช้งานเป็น ADMIN, STAFF และ GUEST โดยใช้ VLAN, 802.1Q Trunk, Router-on-a-Stick, DHCP และ Extended ACL เพื่อจัดสรร IP Address และจำกัดการเข้าถึงเครือข่ายภายในจาก Guest

## Network Topology
![Logical network topology](topology.svg)

ภาพนี้เป็น Logical Diagram ตามแผนการออกแบบ ไม่ใช่ภาพจากไฟล์ Packet Tracer จริง

## IP Addressing Plan
| VLAN | Name | Subnet | Gateway | DHCP Range |
|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.21–254 |
| 20 | STAFF | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.21–254 |
| 30 | GUEST | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.21–254 |

สำรองหมายเลข .1–.20 ในแต่ละ Subnet สำหรับ Gateway และ Static IP

## Interface Mapping
| Device | Interface | Purpose |
|---|---|---|
| SW1 | Fa0/1 | PC1 / Access VLAN 10 |
| SW1 | Fa0/2 | PC2 / Access VLAN 20 |
| SW1 | Fa0/3 | PC3 / Access VLAN 30 |
| SW1 | Gi0/1 | Trunk to R1 |
| R1 | Gi0/0 | Physical link to SW1 |
| R1 | Gi0/0.10 | Gateway VLAN 10 |
| R1 | Gi0/0.20 | Gateway VLAN 20 |
| R1 | Gi0/0.30 | Gateway VLAN 30 / Inbound ACL |

## การดำเนินงาน
1. สร้าง VLAN และกำหนด Access Port
2. กำหนด 802.1Q Trunk และ Allowed VLAN 10,20,30
3. สร้าง Subinterface สำหรับ Inter-VLAN Routing
4. กำหนด DHCP Pool และ Excluded Address สำหรับแต่ละ VLAN
5. ออกแบบ Named Extended ACL `GUEST_FILTER` บน G0/0.30 inbound
6. ตรวจสอบ Connectivity, DHCP และ Security Policy พร้อมจัดทำเอกสาร

## Security Policy
| Source | Destination | Expected result |
|---|---|---|
| ADMIN | STAFF | Allow |
| STAFF | ADMIN | Allow |
| GUEST | ADMIN / STAFF | Deny (ยกเว้น UDP 68→67 ตามกฎ DHCP) |
| GUEST | Own gateway (ICMP) | Allow |
| GUEST | DHCP service | Allow |
| ADMIN / STAFF | GUEST (Ping) | Fail เนื่องจาก Echo Reply ถูกกรอง |

ACL เป็น Stateless Packet Filtering ไม่ติดตาม Session และไม่กรอง Traffic ภายใน VLAN เดียวกันโดยปกติ กฎ DHCP ในตัวอย่างมีขอบเขตกว้างเพื่อรองรับ Client ที่ยังไม่มี IP จึงไม่ใช่การแยกเครือข่ายอย่างสมบูรณ์

## Verification & Troubleshooting
ตรวจสอบ `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip route`, `show ip dhcp binding`, `show access-lists` และ `ping`

ระหว่างการทำ Lab พบปัญหา PC1 และ PC2 สื่อสารกันได้ แต่ Ping PC3 ไม่ได้ โดยพบว่า Default Gateway ของ PC3 เป็น `192.169.30.1` แทน `192.168.30.1` แสดงให้เห็นความสำคัญของ Basic IP Configuration และ Return Path

- [Testing Report](docs/testing-report.md)
- [Troubleshooting Report](docs/troubleshooting.md)
- [IP Addressing Plan](docs/ip-addressing.md)

## Project Files
| Path | Description |
|---|---|
| [configurations/](configurations/) | ตัวอย่าง Configuration ตามแผนการออกแบบ |
| [packet-tracer/](packet-tracer/) | ตำแหน่งสำหรับไฟล์ .pkt จริง |
| [screenshots/](screenshots/) | ตำแหน่งสำหรับหลักฐานการทดสอบ |
| [docs/](docs/) | เอกสารการออกแบบและผลการทดสอบ |

## Skills Demonstrated
Network Segmentation · Layer 2 Switching · IPv4 Routing · DHCP · Extended ACL · Troubleshooting · Technical Documentation

## Scope & Limitations
เป็นระบบจำลอง IPv4 ไม่ใช่ Production Network ไม่รวม Internet, NAT/PAT, Dynamic Routing, Wireless, Stateful Firewall หรือ Redundancy

## สถานะหลักฐาน
มี Output ของ Router Interface และ Routing Table จากการทำ Lab รวมถึงรายงานจากผู้ทำว่า DHCP เสร็จแล้ว ส่วนไฟล์ .pkt, Configuration ที่ export จริง และผลทดสอบ ACL ขั้นสุดท้ายยังต้องเพิ่มและตรวจสอบก่อนเผยแพร่
