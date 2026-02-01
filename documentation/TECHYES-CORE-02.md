# TECHYES-CORE-02

## Summary

- Category: network
- Device type: router
- Management IP: 10.0.139.119
- OS version: 17.4R1.16
- Resolved DNS IP: 10.0.139.119
- Running config: ../configs/TECHYES-CORE-02.cfg
- Interface status command: show interfaces terse
- Running config command: show configuration

## Show Version

```text
Hostname: TECHYES-CORE-02
Model: vmx
Junos: 17.4R1.16
JUNOS OS Kernel 64-bit  [20171206.f4cad52_builder_stable_11]
JUNOS OS libs [20171206.f4cad52_builder_stable_11]
JUNOS OS runtime [20171206.f4cad52_builder_stable_11]
JUNOS OS time zone information [20171206.f4cad52_builder_stable_11]
JUNOS network stack and utilities [20171219.172921_builder_junos_174_r1]
JUNOS libs [20171219.172921_builder_junos_174_r1]
JUNOS OS libs compat32 [20171206.f4cad52_builder_stable_11]
JUNOS OS 32-bit compatibility [20171206.f4cad52_builder_stable_11]
JUNOS libs compat32 [20171219.172921_builder_junos_174_r1]
JUNOS runtime [20171219.172921_builder_junos_174_r1]
JUNOS Packet Forwarding Engine Simulation Package [20171219.172921_builder_junos_174_r1]
JUNOS py extensions [20171219.172921_builder_junos_174_r1]
JUNOS py base [20171219.172921_builder_junos_174_r1]
JUNOS OS vmguest [20171206.f4cad52_builder_stable_11]
JUNOS OS crypto [20171206.f4cad52_builder_stable_11]
JUNOS mx libs compat32 [20171219.172921_builder_junos_174_r1]
JUNOS mx runtime [20171219.172921_builder_junos_174_r1]
JUNOS common platform support [20171219.172921_builder_junos_174_r1]
JUNOS mtx network modules [20171219.172921_builder_junos_174_r1]
JUNOS modules [20171219.172921_builder_junos_174_r1]
JUNOS mx modules [20171219.172921_builder_junos_174_r1]
JUNOS mx libs [20171219.172921_builder_junos_174_r1]
JUNOS mtx Data Plane Crypto Support [20171219.172921_builder_junos_174_r1]
JUNOS daemons [20171219.172921_builder_junos_174_r1]
JUNOS mx daemons [20171219.172921_builder_junos_174_r1]
JUNOS Services URL Filter package [20171219.172921_builder_junos_174_r1]
JUNOS Services TLB Service PIC package [20171219.172921_builder_junos_174_r1]
JUNOS Services SSL [20171219.172921_builder_junos_174_r1]
JUNOS Services SOFTWIRE [20171219.172921_builder_junos_174_r1]
JUNOS Services Stateful Firewall [20171219.172921_builder_junos_174_r1]
JUNOS Services RPM [20171219.172921_builder_junos_174_r1]
JUNOS Services PTSP Container package [20171219.172921_builder_junos_174_r1]
JUNOS Services PCEF package [20171219.172921_builder_junos_174_r1]
JUNOS Services NAT [20171219.172921_builder_junos_174_r1]
JUNOS Services Mobile Subscriber Service Container package [20171219.172921_builder_junos_174_r1]
JUNOS Services MobileNext Software package [20171219.172921_builder_junos_174_r1]
JUNOS Services Logging Report Framework package [20171219.172921_builder_junos_174_r1]
JUNOS Services LL-PDF Container package [20171219.172921_builder_junos_174_r1]
JUNOS Services Jflow Container package [20171219.172921_builder_junos_174_r1]
JUNOS Services Deep Packet Inspection package [20171219.172921_builder_junos_174_r1]
JUNOS Services IPSec [20171219.172921_builder_junos_174_r1]
JUNOS Services IDS [20171219.172921_builder_junos_174_r1]
JUNOS IDP Services [20171219.172921_builder_junos_174_r1]
JUNOS Services HTTP Content Management package [20171219.172921_builder_junos_174_r1]
JUNOS Services Crypto [20171219.172921_builder_junos_174_r1]
JUNOS Services Captive Portal and Content Delivery Container package [20171219.172921_builder_junos_174_r1]
JUNOS Services COS [20171219.172921_builder_junos_174_r1]
JUNOS AppId Services [20171219.172921_builder_junos_174_r1]
JUNOS Services Application Level Gateways [20171219.172921_builder_junos_174_r1]
JUNOS Services AACL Container package [20171219.172921_builder_junos_174_r1]
JUNOS Extension Toolkit [20171219.172921_builder_junos_174_r1]
JUNOS jfirmware [20171219.172921_builder_junos_174_r1]
JUNOS Online Documentation [20171219.172921_builder_junos_174_r1]
JUNOS jail runtime [20171206.f4cad52_builder_stable_11]


Pseudo-terminal will not be allocated because stdin is not a terminal.
```

## Interface Status

```text
Interface               Admin Link Proto    Local                 Remote
ge-0/0/0                up    up
lc-0/0/0                up    up
lc-0/0/0.32769          up    up   vpls
pfe-0/0/0               up    up
pfe-0/0/0.16383         up    up   inet
                                   inet6
pfh-0/0/0               up    up
pfh-0/0/0.16383         up    up   inet
pfh-0/0/0.16384         up    up   inet
ge-0/0/1                up    up
ge-0/0/2                up    up
ge-0/0/3                up    up
ge-0/0/4                up    up
ge-0/0/5                up    up
ge-0/0/6                up    up
ge-0/0/7                up    up
ge-0/0/8                up    down
ge-0/0/9                up    down
cbp0                    up    up
demux0                  up    up
dsc                     up    up
em1                     up    up
em1.0                   up    up   inet     10.0.0.4/8
                                            128.0.0.1/2
                                            128.0.0.4/2
                                   inet6    fe80::e81:b0ff:fefa:1/64
                                            fec0::a:0:0:4/64
                                   tnp      0x4
esi                     up    up
fxp0                    up    up
fxp0.0                  up    up   inet     10.0.139.119/16
gre                     up    up
ipip                    up    up
irb                     up    up
jsrv                    up    up
jsrv.1                  up    up   inet     128.0.0.127/2
lo0                     up    up
lo0.16384               up    up   inet     127.0.0.1           --> 0/0
lo0.16385               up    up   inet
lsi                     up    up
mtun                    up    up
pimd                    up    up
pime                    up    up
pip0                    up    up
pp0                     up    up
rbeb                    up    up
tap                     up    up
vtep                    up    up


Pseudo-terminal will not be allocated because stdin is not a terminal.
```

