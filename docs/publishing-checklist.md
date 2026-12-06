# GitHub Publishing Checklist
- [ ] เพิ่มไฟล์ `.pkt` จริง
- [ ] Export running-config ของ R1 และ SW1 และตรวจสอบข้อมูลที่ไม่ควรเผยแพร่
- [ ] ตรวจสอบ Interface Mapping, DHCP Range และ ACL ให้ตรงกับไฟล์จริง
- [ ] บันทึก DHCP leases จริง
- [ ] ทดสอบ Acceptance Tests และกรอก Actual/Status
- [ ] เพิ่มภาพหน้าจอจริง
- [ ] ปรับ README ให้ตรงกับผลจริง
- [ ] สร้าง Repository `small-office-network` และเลือก visibility เอง
- [ ] Push ไฟล์และตรวจสอบการแสดงผล Markdown/SVG

## Suggested description
โครงการจำลองเครือข่ายสำนักงานขนาดเล็กด้วย Cisco Packet Tracer โดยใช้ VLAN, 802.1Q Trunk, Inter-VLAN Routing, DHCP และ Extended ACL

## Topics
network-engineering, ccna, cisco, packet-tracer, vlan, dhcp, acl, network-segmentation, troubleshooting
