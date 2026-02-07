# FLOOR01-DIST-01

## Summary

- Category: network
- Device type: router
- Management IP: 10.0.122.150
- OS version: 15.6(2)T
- Resolved DNS IP: 10.0.122.150
- Running config: ../configs/FLOOR01-DIST-01.cfg

## Show Version

```text
Cisco IOS Software, IOSv Software (VIOS-ADVENTERPRISEK9-M), Version 15.6(2)T, RELEASE SOFTWARE (fc2)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2016 by Cisco Systems, Inc.
Compiled Tue 22-Mar-16 16:19 by prod_rel_team


ROM: Bootstrap program is IOSv

FLOOR01-DIST-01 uptime is 3 hours, 30 minutes
System returned to ROM by reload
System image file is "flash0:/vios-adventerprisek9-m"
Last reload reason: Unknown reason



This product contains cryptographic features and is subject to United
States and local country laws governing import, export, transfer and
use. Delivery of Cisco cryptographic products does not imply
third-party authority to import, export, distribute or use encryption.
Importers, exporters, distributors and users are responsible for
compliance with U.S. and local country laws. By using this product you
agree to comply with applicable laws and regulations. If you are unable
to comply with U.S. and local laws, return this product immediately.

A summary of U.S. laws governing Cisco cryptographic products may be found at:
http://www.cisco.com/wwl/export/crypto/tool/stqrg.html

If you require further assistance please contact us by sending email to
export@cisco.com.

Cisco IOSv (revision 1.0) with  with 836841K/209920K bytes of memory.
Processor board ID 993FFZFFPJKG30PKG1VKU
16 Gigabit Ethernet interfaces
DRAM configuration is 72 bits wide with parity disabled.
256K bytes of non-volatile configuration memory.
2097152K bytes of ATA System CompactFlash 0 (Read/Write)
0K bytes of ATA CompactFlash 1 (Read/Write)
1024K bytes of ATA CompactFlash 2 (Read/Write)
0K bytes of ATA CompactFlash 3 (Read/Write)



Configuration register is 0x0
```

## Interface Status

```text
Interface                  IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0         172.16.255.0   YES NVRAM  up                    up
GigabitEthernet0/1         172.16.255.2   YES NVRAM  up                    up
GigabitEthernet0/2         unassigned      YES NVRAM  administratively down down
GigabitEthernet0/3         unassigned      YES NVRAM  administratively down down
GigabitEthernet0/4         unassigned      YES NVRAM  up                    up
GigabitEthernet0/4.101     172.16.101.2   YES NVRAM  up                    up
GigabitEthernet0/5         unassigned      YES NVRAM  up                    up
GigabitEthernet0/5.102     172.16.102.2   YES NVRAM  up                    up
GigabitEthernet0/6         unassigned      YES manual down                  down
GigabitEthernet0/7         unassigned      YES NVRAM  administratively down down
GigabitEthernet0/8         unassigned      YES NVRAM  administratively down down
GigabitEthernet0/9         unassigned      YES NVRAM  administratively down down
GigabitEthernet0/10        unassigned      YES NVRAM  administratively down down
GigabitEthernet0/11        unassigned      YES NVRAM  administratively down down
GigabitEthernet0/12        unassigned      YES NVRAM  administratively down down
GigabitEthernet0/13        unassigned      YES NVRAM  administratively down down
GigabitEthernet0/14        unassigned      YES NVRAM  administratively down down
GigabitEthernet0/15        10.0.122.150    YES DHCP   up                    up
```

## Gateway Redundancy

- VLAN 101 HSRP VIP `172.16.101.1` (priority 110, preempt)
- VLAN 102 HSRP VIP `172.16.102.1` (priority 110, preempt)
