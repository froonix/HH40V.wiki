Connected via `192.168.225.1` (usb0)

### SSH / Telnet ###
* Username: **root**
* Password: **oelinux123**

Found at `/rom/sbin/module_execute`

### nmap
I think, I've killed it… 🤓 (by connecting to TCP port 5555!)

```
[11582.800000] usb 1-1: USB disconnect, device number 2
[11582.800000] rndis_host 1-1:1.0: usb0: unregister 'rndis_host' usb-ehci-platform.0-1, RNDIS device
[11582.830000] sd 0:0:0:0: [sda] Synchronizing SCSI cache
[11582.840000] sd 0:0:0:0: [sda]  Result: hostbyte=0x01 driverbyte=0x00
```

Works fine after a reboot…

```
Discovered open port   22/tcp on 192.168.225.1 (SSH)
Discovered open port   80/tcp on 192.168.225.1 (?)
Discovered open port 8888/tcp on 192.168.225.1 (Netconsole RX)
Discovered open port   53/tcp on 192.168.225.1 (DNS)
Discovered open port   23/tcp on 192.168.225.1 (Telnet)
Discovered open port 5555/tcp on 192.168.225.1 (!!!)
```

### […]
```
# df -h
Filesystem                Size      Used Available Use% Mounted on
ubi0:rootfs              39.8M     27.0M     12.8M  68% /
tmpfs                    64.0K      4.0K     60.0K   6% /dev
tmpfs                    28.4M     28.0K     28.3M   0% /run
tmpfs                    28.4M     68.0K     28.3M   0% /var/volatile
tmpfs                    28.4M         0     28.4M   0% /media/ram
ubi0:usrfs                9.6M     24.0K      9.6M   0% /data
/dev/ubi1_0              29.0M     19.3M      9.7M  67% /firmware
/dev/ubi2_0               3.8M      1.4M      2.4M  37% /jrd-resource
/dev/ubi3_0               4.3M    264.0K      3.7M   6% /cache
/dev/ubi4_0              62.8M      2.6M     56.9M   4% /forloop
/dev/loop0               59.7M     38.0K     59.7M   0% /extern
```

```
root@mdm9607:~# cat /proc/cpuinfo 
processor       : 0
model name      : ARMv7 Processor rev 5 (v7l)
BogoMIPS        : 38.40
Features        : half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 lpae 
CPU implementer : 0x41
CPU architecture: 7
CPU variant     : 0x0
CPU part        : 0xc07
CPU revision    : 5

Hardware        : Qualcomm Technologies, Inc MDM9207
Revision        : 0000
Serial          : 0000000000000000
Processor       : ARMv7 Processor rev 5 (v7l)
```
