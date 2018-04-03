```
root@hh40:~# ifconfig
ath0      Link encap:Ethernet  HWaddr 9C:4F:CF:37:E8:F4  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:749 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

br-lan    Link encap:Ethernet  HWaddr 9C:4F:CF:52:5C:1A  
          inet addr:192.168.1.1  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fe80::9e4f:cfff:fe52:5c1a/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:32843 errors:0 dropped:0 overruns:0 frame:0
          TX packets:43954 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:1851858 (1.7 MiB)  TX bytes:56051195 (53.4 MiB)

eth0      Link encap:Ethernet  HWaddr 9C:4F:CF:55:DE:55  
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
          Interrupt:4 

eth1      Link encap:Ethernet  HWaddr 9C:4F:CF:52:5C:1A  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:32843 errors:0 dropped:0 overruns:0 frame:0
          TX packets:43954 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:2311660 (2.2 MiB)  TX bytes:56051195 (53.4 MiB)
          Interrupt:5 

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:16436  Metric:1
          RX packets:94 errors:0 dropped:0 overruns:0 frame:0
          TX packets:94 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:9437 (9.2 KiB)  TX bytes:9437 (9.2 KiB)

usb0      Link encap:Ethernet  HWaddr BA:D4:CB:55:0D:B6  
          inet addr:192.168.225.111  Bcast:192.168.225.255  Mask:255.255.255.0
          inet6 addr: fe80::b8d4:cbff:fe55:db6/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:1597 errors:0 dropped:0 overruns:0 frame:0
          TX packets:1668 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:310881 (303.5 KiB)  TX bytes:258276 (252.2 KiB)

wifi0     Link encap:UNSPEC  HWaddr 9C-4F-CF-37-E8-F4-00-6D-00-00-00-00-00-00-00-00  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:576480 errors:0 dropped:0 overruns:0 frame:0
          TX packets:103736 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:2699 
          RX bytes:150392762 (143.4 MiB)  TX bytes:26186328 (24.9 MiB)
          Interrupt:47 Memory:b8100000-b8120000
```

```
root@hh40:~# ip -4 r
default via 192.168.225.1 dev usb0  proto static 
192.168.1.0/24 dev br-lan  proto kernel  scope link  src 192.168.1.1 
192.168.225.0/24 dev usb0  proto kernel  scope link  src 192.168.225.111
```

```
root@hh40:~# ip -6 r
fe80::/64 dev br-lan  proto kernel  metric 256 
fe80::/64 dev usb0  proto kernel  metric 256 
default dev usb0  metric 1024 
```

```
root@hh40:~# ip -4 n
192.168.225.1 dev usb0 lladdr 36:b7:c0:d3:24:52 STALE
192.168.1.190 dev br-lan lladdr 00:13:3b:5f:05:9a REACHABLE
```

```
root@hh40:~# ip -6 n
```

```
root@hh40:~# ip -4 a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 16436 qdisc noqueue state UNKNOWN 
    inet 127.0.0.1/8 scope host lo
7: usb0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UNKNOWN qlen 1000
    inet 192.168.225.111/24 brd 192.168.225.255 scope global usb0
9: br-lan: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP 
    inet 192.168.1.1/24 brd 192.168.1.255 scope global br-lan
```

```
root@hh40:~# ip -6 a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 16436 
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
7: usb0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qlen 1000
    inet6 fe80::b8d4:cbff:fe55:db6/64 scope link 
       valid_lft forever preferred_lft forever
9: br-lan: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 
    inet6 fe80::9e4f:cfff:fe52:5c1a/64 scope link 
       valid_lft forever preferred_lft forever
```
