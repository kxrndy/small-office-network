# Troubleshooting Report

## INC-001 | Inter-VLAN Connectivity Failure
**Symptom:** PC1 ping PC2 ได้ แต่ PC1 และ PC2 ping PC3 ไม่ได้ ก่อนกำหนด ACL

**Investigation:** ตรวจสอบสถานะ Interface และ Routing Table ของ R1 พบ Subinterface ทั้งสาม up/up และ Connected Route ครบ จำกัดขอบเขตปัญหาไปยัง VLAN 30 แล้วตรวจสอบ IP Configuration ของ PC3

**Root Cause:** พบ Default Gateway ของ PC3 ผิด
| Parameter | Value |
|---|---|
| Incorrect | 192.169.30.1 |
| Correct | 192.168.30.1 |

**Impact:** PC3 ไม่สามารถใช้ Gateway ที่ถูกต้องเพื่อส่ง Traffic กลับไปยัง Subnet อื่นได้

**Resolution:** แก้ Default Gateway เป็น 192.168.30.1 และต่อมานำ DHCP มาใช้ตามแผนเพื่อลดข้อผิดพลาดจากการตั้งค่าด้วยตนเอง

**Verification:** ผู้ทำดำเนินการต่อถึง DHCP แล้ว แต่ไม่มีผล Ping หลังแก้ Gateway ที่ส่งมาโดยตรง จึงควรแนบหลักฐานการทดสอบก่อน ACL หากยังมี หรืออธิบายว่าเป็นผลที่ไม่ได้บันทึกไว้

**Lessons learned:** up/up และ Connected Route ไม่ได้ยืนยัน End-to-End Connectivity; ตรวจสอบ IP, Mask, Gateway และ Return Path ก่อนแก้ Routing หรือ Trunk โดยไม่จำเป็น
