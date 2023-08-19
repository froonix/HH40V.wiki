Reference: [root@mdm9607](https://github.com/froonix/HH40V/wiki/RNDIS-device)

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