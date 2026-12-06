# Testing & Verification Report

## หลักฐานที่มีจากการทำ Lab
- `show ip interface brief`: G0/0 และ Subinterface .10, .20, .30 แสดง up/up พร้อม IP Gateway ตามแผน
- `show ip route`: พบ Connected /24 และ Local /32 ครบทั้งสาม VLAN
- ก่อนใช้ ACL ผู้ทำรายงานว่า PC1 ping PC2 ได้ แต่ PC1/PC2 ping PC3 ไม่ได้ และพบ Default Gateway ของ PC3 ผิด
- ผู้ทำรายงานว่า DHCP Configuration เสร็จแล้ว แต่ยังไม่มี Output DHCP Binding ที่ยืนยันการจัดสรรจริงในเอกสารชุดนี้

[Router CLI output ที่ได้รับ](evidence/router-cli.txt)

## Final Acceptance Tests
ทดสอบหลังตั้ง ACL แล้ว โดยใช้ IP จริงจาก `ipconfig /all` ของ PC แต่ละเครื่อง ห้ามระบุ PASS ก่อนทดสอบ

| ID | Test | Expected | Actual | Status |
|---|---|---|---|---|
| T01 | PC1 → PC2 ping | Success | — | Pending |
| T02 | PC2 → PC1 ping | Success | — | Pending |
| T03 | PC3 → PC1 ping | Fail | — | Pending |
| T04 | PC3 → PC2 ping | Fail | — | Pending |
| T05 | PC3 → 192.168.30.1 ping | Success | — | Pending |
| T06 | PC1 → PC3 ping | Fail | — | Pending |
| T07 | PC2 → PC3 ping | Fail | — | Pending |
| T08 | PC3 DHCP renew | Success | — | Pending |
| T09 | PC1/PC2 DHCP renew | Success | — | Pending |

## Verification Commands
| Device | Command |
|---|---|
| SW1 | `show vlan brief` |
| SW1 | `show interfaces trunk` |
| R1 | `show ip interface brief` |
| R1 | `show ip route` |
| R1 | `show ip dhcp pool` |
| R1 | `show ip dhcp binding` |
| R1 | `show access-lists` |
| R1 | `show ip interface g0/0.30` |
| PC | `ipconfig /all`, `ping` |

## Conclusion
รอหลักฐานผลการทดสอบขั้นสุดท้ายจาก Packet Tracer ก่อนสรุปผลการยอมรับระบบ
