```
[    0.000000] Linux version 3.3.8 (yanping.an@TctSwd) (gcc version 4.6.3 20120201 (prerelease) (Linaro GCC 4.6-2012.02) ) #1 Wed Nov 1 21:38:55 CST 2017
[    0.000000] MyLoader: sysp=20090600, boardp=04012428, parts=20010201
[    0.000000] bootconsole [early0] enabled
[    0.000000] CPU revision is: 00019374 (MIPS 24Kc)
[    0.000000] SoC: Qualcomm Atheros QCA9531 rev 2
[    0.000000] Clocks: CPU:650.000MHz, DDR:597.143MHz, AHB:216.666MHz, Ref:25.000MHz
[    0.000000] Determined physical RAM map:
[    0.000000]  memory: 08000000 @ 00000000 (usable)
[    0.000000] Initrd not found or empty - disabling initrd
[    0.000000] Zone PFN ranges:
[    0.000000]   Normal   0x00000000 -> 0x00008000
[    0.000000] Movable zone start PFN for each node
[    0.000000] Early memory PFN ranges
[    0.000000]     0: 0x00000000 -> 0x00008000
[    0.000000] On node 0 totalpages: 32768
[    0.000000] free_area_init_node: node 0, pgdat 8034d4c0, node_mem_map 81000000
[    0.000000]   Normal zone: 256 pages used for memmap
[    0.000000]   Normal zone: 0 pages reserved
[    0.000000]   Normal zone: 32512 pages, LIFO batch:7
[    0.000000] pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
[    0.000000] pcpu-alloc: [0] 0 
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 32512
[    0.000000] Kernel command line:  board=AP147 console=ttyS0,115200 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),1024k(oem),13504k(rootfs),1472k(kernel),64k(art),14976k@0x150000(firmware) rootfstype=squashfs,jffs2 noinitrd crashkernel=10M@20M oops=panic
[    0.000000] PID hash table entries: 512 (order: -1, 2048 bytes)
[    0.000000] Dentry cache hash table entries: 16384 (order: 4, 65536 bytes)
[    0.000000] Inode-cache hash table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 4-way, VIPT, cache aliases, linesize 32 bytes
[    0.000000] Writing ErrCtl register=00000000
[    0.000000] Readback ErrCtl register=00000000
[    0.000000] Memory: 126084k/131072k available (2356k kernel code, 4988k reserved, 642k data, 224k init, 0k highmem)
[    0.000000] SLUB: Genslabs=9, HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS:83
[    0.000000] Calibrating delay loop... 432.53 BogoMIPS (lpj=2162688)
[    0.060000] pid_max: default: 32768 minimum: 301
[    0.060000] Mount-cache hash table entries: 512
[    0.070000] Performance counters: mips/24K PMU enabled, 2 32-bit counters available to each CPU, irq 13
[    0.080000] NET: Registered protocol family 16
[    0.080000] gpiochip_add: registered GPIOs 0 to 17 on device: ath79
[    0.090000] MIPS: machine is Qualcomm Atheros AP147 reference board
[    0.090000] AP147 Reference Board Id is 255
[    0.100000] ar724x-pci ar724x-pci.0: PCIe link is down
[    0.100000] registering PCI controller with io_map_base unset
[    0.110000] 
[    0.110000] WLAN firmware dump buffer allocation of 2097152 bytes @ address 0x87a00000- SUCCESS !!!
[    0.120000] ar71xx: invalid MDIO id 1
[    0.520000] bio: create slab <bio-0> at 0
[    0.530000] PCI host bridge to bus 0000:00
[    0.530000] pci_bus 0000:00: root bus resource [mem 0x10000000-0x11ffffff]
[    0.540000] pci_bus 0000:00: root bus resource [io  0x0000]
[    0.540000] Switching to clocksource MIPS
[    0.550000] NET: Registered protocol family 2
[    0.550000] IP route cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.550000] TCP established hash table entries: 4096 (order: 3, 32768 bytes)
[    0.560000] TCP bind hash table entries: 4096 (order: 2, 16384 bytes)
[    0.560000] TCP: Hash tables configured (established 4096 bind 4096)
[    0.570000] TCP reno registered
[    0.570000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.580000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.580000] NET: Registered protocol family 1
[    0.590000] PCI: CLS 0 bytes, default 32
[    0.600000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.610000] JFFS2 version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.620000] msgmni has been set to 246
[    0.620000] io scheduler noop registered
[    0.620000] io scheduler deadline registered (default)
[    0.630000] Serial: 8250/16550 driver, 1 ports, IRQ sharing disabled
[    0.650000] serial8250.0: ttyS0 at MMIO 0x18020000 (irq = 11) is a 16550A
[    0.660000] console [ttyS0] enabled, bootconsole disabled
[    0.680000] m25p80 spi0.0: found w25q256, expected m25p80
[    0.680000] m25p80 spi0.0: w25q256 (32768 Kbytes)
[    0.690000] 7 cmdlinepart partitions found on MTD device spi0.0
[    0.690000] Creating 7 MTD partitions on "spi0.0":
[    0.700000] 0x000000000000-0x000000040000 : "u-boot"
[    0.700000] 0x000000040000-0x000000050000 : "u-boot-env"
[    0.710000] 0x000000050000-0x000000150000 : "oem"
[    0.720000] 0x000000150000-0x000000e80000 : "rootfs"
[    0.720000] mtd: partition "rootfs" set to be root filesystem
[    0.730000] mtd: partition "rootfs_data" created automatically, ofs=B90000, len=2F0000 
[    0.740000] 0x000000b90000-0x000000e80000 : "rootfs_data"
[    0.740000] 0x000000e80000-0x000000ff0000 : "kernel"
[    0.750000] 0x000000ff0000-0x000001000000 : "art"
[    0.760000] 0x000000150000-0x000000ff0000 : "firmware"
[    0.770000] ag71xx_module_init start
[    0.770000] ag71xx_sgmii_procfs_init start
[    0.790000] ag71xx_mdio: probed
[    0.820000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
[    0.850000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
[    0.870000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
[    0.890000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
[    0.920000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
[    0.930000] ag71xx_mdio: probed
[    0.930000] ag71xx_probe start
[    0.940000] eth0: Atheros AG71xx at 0xb9000000, irq 4
[    0.940000] ag71xx_hw_init start
[    0.940000] ag71xx_hw_stop start
[    1.500000] ag71xx_hw_setup start
[    1.500000] ag71xx_dma_reset start
[    1.510000] ag71xx_phy_connect start
[    1.510000] dev_to_mii_bus start
[    1.510000] dev_find_class start
[    1.520000] ag71xx_phy_connect_multi start
[    1.520000] ag71xx ag71xx.0: eth0: connected to PHY at ag71xx-mdio.1:04 [uid=004dd042, driver=Generic PHY]
[    1.530000] ag71xx_probe start
[    1.540000] eth1: Atheros AG71xx at 0xba000000, irq 5
[    1.540000] ag71xx_hw_init start
[    1.540000] ag71xx_hw_stop start
[    2.100000] ag71xx_hw_setup start
[    2.100000] ag71xx_dma_reset start
[    2.100000] ag71xx_phy_connect start
[    2.110000] dev_to_mii_bus start
[    2.110000] dev_find_class start
[    2.120000] eth1: Found an AR934X built-in switch
[    3.150000] TCP cubic registered
[    3.150000] NET: Registered protocol family 17
[    3.160000] Bridge firewalling registered
[    3.160000] 8021q: 802.1Q VLAN Support v1.8
[    3.170000] ### of_selftest(): No testcase data in device tree; not running tests
[    3.180000] VFS: Mounted root (squashfs filesystem) readonly on device 31:3.
[    3.190000] Freeing unused kernel memory: 224k freed
[    5.030000] ag71xx_open start 1
[    5.040000] ag71xx_rings_init start
[    5.040000] ag71xx_ring_alloc start
[    5.040000] ag71xx_ring_tx_init start
[    5.050000] ag71xx_ring_alloc start
[    5.050000] ag71xx_ring_rx_init start
[    5.050000] ag71xx_phy_start start
[    5.060000] ag71xx_hw_set_macaddr start
[    5.160000] Registered led device: led_wifi
[    5.160000] Registered led device: led_wps
[    5.160000] Registered led device: led_lan1
[    5.160000] Registered led device: led_lan2
[    5.160000] Registered led device: led_wan1
[    5.160000] Registered led device: led_wan2
[    8.450000] JFFS2 notice: (647) jffs2_build_xattr_subsystem: complete building xattr subsystem, 1 of xdatum (1 unchecked, 0 orphan) and 12 of xref (0 dead, 0 orphan) found.
[    8.810000] ag71xx_stop start
[    8.810000] ag71xx_phy_stop start
[    8.820000] ag71xx_stop xx stop
[    8.820000] ag71xx_hw_stop start
[    8.820000] ag71xx_dma_reset start
[    8.830000] ag71xx_rings_cleanup start
[    8.830000] ag71xx_ring_rx_clean start
[    8.830000] ag71xx_ring_free start
[    8.840000] ag71xx_ring_tx_clean start
[    8.840000] ag71xx_ring_free start
[    9.940000] ssdk_plat_init start
[    9.940000] chip_version:0x0
[    9.950000] chip_version:0x2
[    9.950000] Register QCA PHY driver
[    9.950000] PHY ID is 0x4dd042
[   10.000000] qca probe f2 phy driver succeeded!
[   10.010000] qca-ssdk module init succeeded!
[   10.190000] NET: Registered protocol family 10
[   10.560000] SCSI subsystem initialized
[   10.750000] usbcore: registered new interface driver usbfs
[   10.760000] usbcore: registered new interface driver hub
[   10.760000] usbcore: registered new device driver usb
[   10.920000] Button Hotplug driver version 0.4.1
[   11.200000] NTFS driver 2.1.30 [Flags: R/O MODULE].
[   11.510000] PPP generic driver version 2.4.2
[   11.540000] NET: Registered protocol family 24
[   11.720000] bonding: Ethernet Channel Bonding Driver: v3.7.1 (April 27, 2011)
[   11.930000] ip_tables: (C) 2000-2006 Netfilter Core Team
[   12.200000] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[   12.200000] ehci-platform ehci-platform.0: Generic Platform EHCI Controller
[   12.210000] ehci-platform ehci-platform.0: new USB bus registered, assigned bus number 1
[   12.250000] ehci-platform ehci-platform.0: irq 3, io mem 0x1b000000
[   12.270000] ehci-platform ehci-platform.0: USB 2.0 started, EHCI 1.00
[   12.270000] hub 1-0:1.0: USB hub found
[   12.280000] hub 1-0:1.0: 1 port detected
[   12.390000] nf_conntrack version 0.5.0 (1973 buckets, 7892 max)
[   12.610000] usb 1-1: new high-speed USB device number 2 using ehci-platform
[   13.030000] xt_time: kernel timezone is +0100
[   13.700000] xt_IPMARK: Unknown symbol xtnu_unregister_targets (err 0)
[   13.710000] xt_IPMARK: Unknown symbol xtnu_register_targets (err 0)
[   13.780000] nf_conntrack_rtsp v0.6.21 loading
[   13.800000] nf_nat_rtsp v0.6.21 loading
[   13.870000] Ebtables v2.0 registered
[   14.180000] ip6_tables: (C) 2000-2006 Netfilter Core Team
[   14.570000] AR71XX_RESET_REG_WDOG_CTRL: 0x0
[   14.570000]  
[   14.730000] Initializing USB Mass Storage driver...
[   14.740000] scsi0 : usb-storage 1-1:1.5
[   14.750000] usbcore: registered new interface driver usb-storage
[   14.750000] USB Mass Storage support registered.
[   14.830000] usbcore: registered new interface driver cdc_ether
[   14.930000] rndis_host 1-1:1.0: usb0: register 'rndis_host' at usb-ehci-platform.0-1, RNDIS device, ba:d4:cb:55:0d:b6
[   14.940000] usbcore: registered new interface driver rndis_host
[   15.040000] fuse init (API version 7.18)
[   15.740000] scsi 0:0:0:0: Direct-Access     ONETOUCH MobileBroadBand  2.31 PQ: 0 ANSI: 2
[   15.760000] sd 0:0:0:0: [sda] 30720 2048-byte logical blocks: (62.9 MB/60.0 MiB)
[   15.760000] sd 0:0:0:0: [sda] Write Protect is off
[   15.770000] sd 0:0:0:0: [sda] Mode Sense: 0f 00 00 00
[   15.770000] sd 0:0:0:0: [sda] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
[   15.780000] sd 0:0:0:0: [sda] 30720 2048-byte logical blocks: (62.9 MB/60.0 MiB)
[   15.800000]  sda:
[   15.800000] sd 0:0:0:0: [sda] 30720 2048-byte logical blocks: (62.9 MB/60.0 MiB)
[   15.810000] sd 0:0:0:0: [sda] Attached SCSI removable disk
[   16.460000] mem_manager: module license 'unspecified' taints kernel.
[   16.460000] Disabling lock debugging due to kernel taint
[   16.470000] __mm_init_module 
[   16.700000] ath_dfs: Version 2.0.0
[   16.700000] Copyright (c) 2005-2006 Atheros Communications, Inc. All Rights Reserved
[   16.730000] ath_spectral: Version 2.0.0
[   16.730000] Copyright (c) 2005-2009 Atheros Communications, Inc. All Rights Reserved
[   17.920000] ath_hal: 0.9.17.1 (AR5416, AR9380, REGOPS_FUNC, PRIVATE_DIAG, WRITE_EEPROM, 11D)
[   17.950000] ath_rate_atheros: Copyright (c) 2001-2005 Atheros Communications, Inc, All Rights Reserved
[   18.040000] ath_tx99: Version 2.0
[   18.040000] Copyright (c) 2010 Atheros Communications, Inc, All Rights Reserved
[   18.250000] ath_dev: Copyright (c) 2001-2007 Atheros Communications, Inc, All Rights Reserved
[   18.280000] __ath_attach: Set global_scn[0]
[   18.290000] *** All the minfree values should be <= ATH_TXBUF-32, otherwise default value will be used instead ***
[   18.300000] ACBKMinfree = 48
[   18.300000] ACBEMinfree = 32
[   18.300000] ACVIMinfree = 16
[   18.310000] ACVOMinfree = 0
[   18.310000] CABMinfree = 48
[   18.310000] UAPSDMinfree = 0
[   18.320000] ATH_TXBUF=2700
[   18.330000] Enterprise mode: 0x03fc0000
[   18.330000] Restoring Cal data from FS
[   18.340000] qdf_fs_read[59], Open File /tmp/wifi0.caldata SUCCESS!!file system magic:16914836super blocksize:4096inode 194file size:12064qdf_fs_read[79]: caldata data size mismatch, fsize=12064, cal_size=1088
[   18.350000] ART Version : -48.0.0
[   18.360000] SW Image Version : -48.0.0.0.0
[   18.360000] Board Revision :  
[   18.370000] ar9300_attach: nf_2_nom -110 nf_2_max -60 nf_2_min -125 
[   18.380000] SPECTRAL : get_capability not registered
[   18.380000] HAL_CAP_PHYDIAG : Capable
[   18.380000] SPECTRAL : Need to fix the capablity check for RADAR (spectral_attach : 237)
[   18.390000] SPECTRAL : get_capability not registered
[   18.400000] HAL_CAP_RADAR   : Capable
[   18.400000] SPECTRAL : Need to fix the capablity check for SPECTRAL
[   18.400000]  (spectral_attach : 242)
[   18.410000] SPECTRAL : get_capability not registered
[   18.420000] HAL_CAP_SPECTRAL_SCAN : Capable
[   18.420000] SPECTRAL : get_tsf64 not registered
[   18.430000] spectral_init_netlink 78 NULL SKB
[   18.430000] SPECTRAL : No ADVANCED SPECTRAL SUPPORT
[   18.440000] SPECTRAL :----- module attached
[   18.440000] Green-AP : Green-AP : Attached
[   18.440000] 
[   18.450000] ath_get_caps[6156] rx chainmask mismatch actual 3 sc_chainmak 0
[   18.460000] ath_get_caps[6131] tx chainmask mismatch actual 3 sc_chainmak 0
[   18.470000] band steering initialized for direct attach hardware 
[   18.480000] ieee80211_bsteering_attach: Band steering initialized
[   18.490000] acfg_attach: 2884: Netlink socket created:86f3ba00
[   18.490000] ath_attach_dfs[12577] dfsdomain 1
[   18.500000] dfs_attach: event log enabled by default
[   18.510000] SPECTRAL : module already attached
[   18.520000] ath_attach: Set global_ic[1]..gloabl_ic ptr:8632ae80
[   18.520000] osif_wrap_attach:441 osif wrap attached
[   18.530000] osif_wrap_devt_init:402 osif wrap dev table init done
[   18.530000]  Wrap Attached: Wrap_com =86f3b200 ic->ic_wrap_com=86f3b200 &wrap_com->wc_devt=86f3b200 
[   18.550000] ath_tx_paprd_init sc 86368000 PAPRD disabled in HAL
[   18.560000] wifi0: Atheros ???: mem=0xb8100000, irq=47
[   18.570000] ath_da_pci:  (Atheros/multi-bss)
[   19.080000] ath_ol_pci:  (Atheros/multi-bss)
[   19.170000] __sa_init_module 
[   22.230000] ag71xx_open start 1
[   22.230000] ag71xx_rings_init start
[   22.240000] ag71xx_ring_alloc start
[   22.240000] ag71xx_ring_tx_init start
[   22.240000] ag71xx_ring_alloc start
[   22.250000] ag71xx_ring_rx_init start
[   22.250000] ag71xx_phy_start start
[   23.340000] ag71xx_hw_set_macaddr start
[   23.350000] ADDRCONF(NETDEV_UP): eth1: link is not ready
[   23.410000] ag71xx_stop start
[   23.410000] ag71xx_phy_stop start
[   23.420000] ag71xx_stop xx stop
[   23.420000] ag71xx_hw_stop start
[   23.420000] ag71xx_dma_reset start
[   23.430000] ag71xx_rings_cleanup start
[   23.430000] ag71xx_ring_rx_clean start
[   23.440000] ag71xx_ring_free start
[   23.440000] ag71xx_ring_tx_clean start
[   23.440000] ag71xx_ring_free start
[   23.450000] ag71xx_open start 1
[   23.460000] ag71xx_rings_init start
[   23.460000] ag71xx_ring_alloc start
[   23.460000] ag71xx_ring_tx_init start
[   23.470000] ag71xx_ring_alloc start
[   23.470000] ag71xx_ring_rx_init start
[   23.480000] ag71xx_phy_start start
[   23.980000] try to mount /dev/sda 1
[   23.980000] mount -t vfat -o rw,sync /dev/sda /cache
[   24.000000] mount /dev/sda on /cache successfully
[   24.530000] ag71xx_hw_set_macaddr start
[   24.530000] ADDRCONF(NETDEV_UP): eth1: link is not ready
[   24.550000] device eth1 entered promiscuous mode
[   24.550000] ADDRCONF(NETDEV_UP): br-lan: link is not ready
[   24.870000] ag71xx_open start 1
[   24.870000] ag71xx_rings_init start
[   24.880000] ag71xx_ring_alloc start
[   24.880000] ag71xx_ring_tx_init start
[   24.880000] ag71xx_ring_alloc start
[   24.890000] ag71xx_ring_rx_init start
[   24.890000] ag71xx_phy_start start
[   24.900000] ag71xx_hw_set_macaddr start
[   24.910000] ADDRCONF(NETDEV_UP): eth0: link is not ready
[   25.170000] ag71xx_link_adjust adjust ... open:1, stop:1
[   25.170000] ag71xx_fast_reset start
[   25.170000] ag71xx_dma_reset start
[   25.170000] ag71xx_hw_setup start
[   25.170000] ag71xx_hw_set_macaddr start
[   25.170000] ag71xx_hw_start start
[   25.170000] ag71xx_speed_str start
[   25.170000] eth1: link up (1000Mbps/Full duplex).
[   25.170000] eth1: link up kobject_uevent.
[   25.200000] br-lan: port 1(eth1) entered forwarding state
[   25.210000] br-lan: port 1(eth1) entered forwarding state
[   25.220000] ADDRCONF(NETDEV_CHANGE): eth1: link becomes ready
[   25.280000] ADDRCONF(NETDEV_CHANGE): br-lan: link becomes ready
[   27.210000] br-lan: port 1(eth1) entered forwarding state
[   35.940000] fast-classifier: starting up
[   35.940000] fast-classifier: registered
[   36.160000] JFFS2 notice: (1691) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[   40.040000] -----------------webs server start--------------
[   40.710000] -----------------webs server initdata end--------------
[   41.030000] core_app start ... 
[   41.030000] 
[   41.220000] custom_info5
[   41.220000] 
[   41.460000] jrd_led_thread_init
[   41.460000] jrd_router init
[   41.460000] jrd_oem_router_get_info
[   41.470000] jrd_led_thread_func
[   41.550000] jrd_oem_router_get_info end
[   41.940000] Get wan mac addr:
[   41.940000] 9c:4f:cf:55:de:55
[   47.560000] jrd_router init thread start
[   47.640000] jrd_wifi_dec_valid_wifiparam ok
[   47.810000] Get wan mac addr:
[   47.810000] 9c:4f:cf:55:de:55
[   47.870000] jrd_netlink_set_routermacclone_init
[   48.310000] router get links 
[   48.310000] 
[   48.530000] wifi start ...
[   48.630000] router cfg init end ... 
[   48.630000] 
[   48.650000] jrd_netlink_judgement start ... 
[   48.650000] 
[   49.130000] jrd_netlink_judgement timer:89
[   49.390000] get nothing:
[   49.820000] jrd_sys_thread start
[   50.220000] jrd_oem_socket_monitor_thread start
[   50.380000] /cache is ok
[   50.380000] 
[   50.710000] do nothing to eth0 ... 
[   50.710000] 
[   50.800000] jrd del_connect_redirect_rules lan:0 dial:1 config:1 0
[   51.290000] start check 
[   51.290000] 
[   51.360000] jrd_netlink_judgement end 
[   51.360000] 
[   51.400000] start check 
[   51.400000] 
[   51.650000] ath_net80211_dfs_clist_update: called, cmd=1, nollist=  (null), nentries=0
[   51.660000] ath_attach_dfs[12577] dfsdomain 1
[   51.660000] dfs_attach: event log enabled by default
[   51.960000]  Disconnect_timeout value entered:10 
[   52.000000]  reconfiguration_timeout value entered:60 
[   52.690000] wlan_vap_create : enter. devhandle=0x86370380, opmode=IEEE80211_M_HOSTAP, flags=0x1
[   52.700000] ieee80211_mbo_vattach:MBO Initialized 
[   52.710000] ieee80211_oce_vattach: OCE Initialized 
[   52.710000] wlan_vap_create : exit. devhandle=0x86370380, vap=0x861c8000, opmode=IEEE80211_M_HOSTAP, flags=0x1.
[   52.720000] __ieee80211_smart_ant_init: Smart Antenna is not supported 
[   52.730000] VAP device ath0 created osifp: (8552ab80) os_if: (861c8000)
[   52.800000] siwfreq
[   52.800000] Set freq vap 0 stop send + 861c8000
[   52.810000] Set freq vap 0 stop send -861c8000
[   52.860000] Set wait done --861c8000
[   53.070000] Setting Max Stations:32
[   53.110000]  
[   53.110000]  DES SSID SET= 
[   53.120000] vap-0(ath0):set SIOC80211NWID, 10 characters
[   53.130000]  
[   53.130000]  DES SSID SET=HH40V_E8F4 
[   56.290000]  ieee80211_ioctl_siwmode: imr.ifm_active=131712, new mode=3, valid=1 
[   56.290000]  DEVICE IS DOWN ifname=ath0
[   56.320000]  DEVICE IS DOWN ifname=ath0
[   56.860000] Warning: node not in table 0x855be000
[   57.050000] 8021q: adding VLAN 0 to HW filter on device ath0
[   57.220000] device ath0 entered promiscuous mode
[   57.230000] br-lan: port 2(ath0) entered forwarding state
[   57.230000] br-lan: port 2(ath0) entered forwarding state
[   59.230000] br-lan: port 2(ath0) entered forwarding state
[   59.820000] mlme_create_infra_bss : Overriding HT40 channel with HT20 channel
[   59.890000] __ieee80211_smart_ant_init: Smart Antenna is not supported 
[   80.500000] conn status indication received
[   80.520000] start check 
[   80.520000] 
[  140.520000] conn status indication received
[  140.530000] start check 
[  140.530000] 
```