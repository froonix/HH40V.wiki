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