* https://openwrt.org/toh/alcatel/hh40v
* https://aboehler.at/doku/doku.php/projects:hh40v
* https://github.com/froonix/HH40V/wiki/RNDIS-config

## /etc/config/network
```ini
config interface 'wwan'
        option ifname 'usb0'
        option proto 'static'
        option ipaddr '192.168.225.111'
        option netmask '255.255.255.0'
        option gateway '192.168.225.1'
        option dns '192.168.225.1'

config interface 'wwan6'
        option device 'usb0'
        option proto 'dhcpv6'
```

## /etc/config/firewall
```ini
config zone
        option name             wan
        list   network          'wan'
        list   network          'wan6'
        list   network          'wwan'
        list   network          'wwan6'
        option input            REJECT
        option output           ACCEPT
        option forward          REJECT
        option masq             1
        option mtu_fix          1
```

<!--
## /etc/config/system
```ini
config led
        option sysfs 'blue:wifi'
        option trigger 'netdev'
        option dev 'phy0-ap0'
        option name 'WLAN'
        list mode 'link'
        list mode 'rx'
        list mode 'tx'
```
-->
