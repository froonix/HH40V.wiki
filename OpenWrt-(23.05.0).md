* https://openwrt.org/toh/alcatel/hh40v
* https://aboehler.at/doku/doku.php/projects:hh40v
* https://github.com/froonix/HH40V/wiki/RNDIS-config

## /etc/config/system
```ini
config led
        option name 'Power'
        option sysfs 'orange:lan'
        option trigger 'heartbeat'

config led
        option name 'LTE'
        option sysfs 'orange:wan'
        option trigger 'netdev'
        option dev 'usb0'
        list mode 'link'
        list mode 'tx'
        list mode 'rx'

config led 'led_wan_data'
        option name 'WAN'
        option sysfs 'green:wan'
        option trigger 'netdev'
        option dev 'eth0'
        list mode 'link'
        list mode 'tx'
        list mode 'rx'

config led 'led_lan_data'
        option name 'LAN'
        option sysfs 'green:lan'
        option trigger 'netdev'
        option dev 'eth1'
        list mode 'link'
        list mode 'tx'
        list mode 'rx'

config led
        option sysfs 'blue:wifi'
        option trigger 'netdev'
        option name 'WLAN'
        option dev 'phy0-ap0'
        list mode 'link'
        list mode 'tx'
        list mode 'rx'

config led
        option sysfs 'ath9k-phy0'
        option trigger 'none'
        option default '1'

config led
        option trigger 'timer'
        option mode 'link'
        option default '1'
        option delayon '500'
        option delayoff '500'
```

## /etc/config/network
```ini
config interface 'wwan'
        option device 'usb0'
        option proto 'static'
        option ipaddr '192.168.225.111'
        option netmask '255.255.255.0'
        option gateway '192.168.225.1'
#       option dns '192.168.225.1'

config interface 'wwan6'
        option device 'usb0'
        option proto 'dhcpv6'
        option reqprefix 'no'
        option reqaddress 'try'
        option sourcefilter '0'
        option delegate '0'
        option peerdns '0'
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
        option masq6            1
        option mtu_fix          1

config rule
        option name 'mdm9607'
        option direction 'out'
        option device 'usb0'
        option src '*'
        option dest '*'
        list dest_ip '192.168.225.1'
        option target 'REJECT'
```

## /etc/config/dhcp
```ini
config dhcp 'lan'
        option interface 'lan'
        option start '100'
        option limit '150'
        option leasetime '12h'
        option dhcpv4 'server'
        option dhcpv6 'server'
        option ra 'server'
        list ra_flags 'managed-config'
        list ra_flags 'other-config'
        option ra_default '1'
```

## LTE modem security
### Public SSH/Telnet access
The built-in modem is still vulnerable, thanks to hard-coded credentials!

https://full-disclosure.eu/reports/2020/FDEU-CVE-2020-1C7E-bite-alcatel-hh40v-vulnerable-router.html

_DO NOT USE AN IPV6 ENABLED SIM CARD WITHOUT TAKING SPECIAL PRECAUTIONS._ (i.e. [disable](https://github.com/froonix/HH40V/wiki/RNDIS-config#ipv4ipv6) or [block](https://github.com/froonix/HH40V/wiki/RNDIS-config#block-public-ipv6-access) IPv6)

### DNSmasq exploits
The built-in modem is still vulnerable, thanks to outdated `dnsmasq` package!

https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=dnsmasq

_DO NOT USE THE RESOLVER AT 192.168.225.1 WITHOUT TAKING SPECIAL PRECAUTIONS._
