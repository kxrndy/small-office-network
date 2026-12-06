# IP Addressing Plan
| VLAN | Network | Mask | Gateway | Reserved | DHCP Range |
|---|---|---|---|---|---|
| 10 | 192.168.10.0 | 255.255.255.0 | 192.168.10.1 | .1–.20 | .21–.254 |
| 20 | 192.168.20.0 | 255.255.255.0 | 192.168.20.1 | .1–.20 | .21–.254 |
| 30 | 192.168.30.0 | 255.255.255.0 | 192.168.30.1 | .1–.20 | .21–.254 |

แต่ละ Subnet มี 254 usable host addresses โดยกำหนด 234 addresses สำหรับ DHCP ตามแผน ไม่รวม Network Address .0 และ Broadcast Address .255

## Client IP ที่ได้รับจริง
| Device | VLAN | Leased IP | MAC / Client ID |
|---|---|---|---|
| PC1 | 10 | รอตรวจสอบ | รอตรวจสอบ |
| PC2 | 20 | รอตรวจสอบ | รอตรวจสอบ |
| PC3 | 30 | รอตรวจสอบ | รอตรวจสอบ |
