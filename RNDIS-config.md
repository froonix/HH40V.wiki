* Reference: [root@mdm9607](https://github.com/froonix/HH40V/wiki/RNDIS-device)
* Security: [Modem is insecure](https://github.com/froonix/HH40V/wiki/OpenWrt-(23.05.0)#lte-modem-security)

## Device options
### sshd: IPv4 only
Uncomment line in file `/etc/ssh/sshd_config`

```
ListenAddress 0.0.0.0
```

And restart SSH daemon: `/etc/init.d/sshd restart`

Do not close the SSH connection before testing a new connection!

### telnetd: IPv4 only
[?]

### Disable dnsmasq
[?]

### Block public IPv6 access
```bash
vi /etc/init.d/firewall
```
```bash
#!/bin/sh
set -e

case "$1" in
    start)
        ip6tables -I INPUT -i rmnet_data0 -j DROP
        ;;
    stop)
        ip6tables -D INPUT -i rmnet_data0 -j DROP
        ;;
    restart)
        $0 stop
        $0 start
        ;;
    *)
        echo "Usage: $0 {start|stop}"
        exit 1
        ;;
esac

exit 0
```
```bash
chmod +x /etc/init.d/firewall
update-rc.d -v firewall defaults
/etc/init.d/firewall start
```

### Change root password
```bash
passwd
```

## Misc options
### Auto connect
```bash
echo "select * from Connection where items = 'ConnMode';" | sqlite3 /jrd-resource/resource/sqlite3/user_info.db3
```
```
ConnMode|0
```

```bash
echo "update Connection set value = 1 where items = 'ConnMode';" | sqlite3 /jrd-resource/resource/sqlite3/user_info.db3
echo "select * from Connection where items = 'ConnMode';" | sqlite3 /jrd-resource/resource/sqlite3/user_info.db3
```
```
ConnMode|1
```

(And reboot the device!)

### IPv4/IPv6
* 0 = IPv4 only
* 2 = IPv6 only
* 3 = Dual stack

```bash
echo "select * from jrd_profile_cfg where items = 'DefaultIpType';" | sqlite3 /jrd-resource/resource/sqlite3/user_info.db3
```
```
DefaultIpType|3
```

```bash
echo "update jrd_profile_cfg set value = 0 where items = 'DefaultIpType';" | sqlite3 /jrd-resource/resource/sqlite3/user_info.db3
echo "select * from jrd_profile_cfg where items = 'DefaultIpType';" | sqlite3 /jrd-resource/resource/sqlite3/user_info.db3
```
```
DefaultIpType|0
```

(And reboot the device!)

## Profiles
Profile files: `/jrd-resource/resource/profile/create/profileXX` where **XX** is `{02..16}`

```text
name:<Profile name>
apn:<APN>
user:<Username>
psw:<Password>
dial:<Dial number>
protocol:<Protocol>
```

### Protocols
* 0 = NONE
* 1 = PAP
* 2 = CHAP
* 3 = PAP & CHAP

### Default profile
Stored at: `/jrd-resource/resource/sqlite3/user_info.db3` (table **jrd_profile_cfg**)

* `items` = `DefaultProfileFilename`
* `value` = `profileXX`

## Predefined profiles
https://en.wikipedia.org/wiki/Public_land_mobile_network#PLMN_code

- `jrd-resource/resource/profile/match/<PLMN>`
- `jrd-resource/resource/profile/cust/<PLMN>`

### Example profiles
#### /jrd-resource/resource/profile/cust/23201
```text
name:A1
apn:a1.net
protocol:3
dial:*99#
user:ppp@a1plus.at
psw:ppp
```

#### /jrd-resource/resource/profile/cust/23201_A1
```text
name:A1
apn:a1.net
protocol:3
dial:*99#
user:ppp@a1plus.at
psw:ppp
```

#### /jrd-resource/resource/profile/cust/23203
```text
name:T-mobile internet
apn:gprsinternet
protocol:0
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23205
```text
name:drei.at
apn:drei.at
protocol:0
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207
```text
name:tele.ring web
apn:web
protocol:0
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207718
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207760
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207761
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207762
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207763
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207764
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207765
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207766
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207767
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207768
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207769
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207799
```text
name:0677 web
apn:webaut
protocol:1
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23207_1
```text
name:HoT Internet
apn:webaut
protocol:0
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23210
```text
name:drei.at
apn:drei.at
protocol:0
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23211
```text
name:bob
apn:bob.at
protocol:3
dial:*99#
user:data@bob.at
psw:ppp
```

#### /jrd-resource/resource/profile/cust/23211_bob
```text
name:bob
apn:bob.at
protocol:3
dial:*99#
user:data@bob.at
psw:ppp
```

#### /jrd-resource/resource/profile/cust/23212
```text
name:Internet
apn:webapn.at
protocol:0
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23212_Ge org:)
```text
name:Internet
apn:webapn.at
protocol:0
dial:*99#
```

#### /jrd-resource/resource/profile/cust/23212_yesss!
```text
name:Internet
apn:webapn.at
protocol:0
dial:*99#
```
