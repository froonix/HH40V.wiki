```
Jan  1 01:00:09 hh40 syslog.info syslogd started: BusyBox v1.19.4
Jan  1 01:00:09 hh40 kern.notice kernel: klogd started: BusyBox v1.19.4 (2017-11-01 21:21:14 CST)
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.000000] Linux version 3.3.8 (yanping.an@TctSwd) (gcc version 4.6.3 20120201 (prerelease) (Linaro GCC 4.6-2012.02) ) #1 Wed Nov 1 21:38:55 CST 2017
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000] MyLoader: sysp=20090600, boardp=04012428, parts=20010201
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] bootconsole [early0] enabled
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] CPU revision is: 00019374 (MIPS 24Kc)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] SoC: Qualcomm Atheros QCA9531 rev 2
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Clocks: CPU:650.000MHz, DDR:597.143MHz, AHB:216.666MHz, Ref:25.000MHz
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Determined physical RAM map:
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000]  memory: 08000000 @ 00000000 (usable)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Initrd not found or empty - disabling initrd
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000] Zone PFN ranges:
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000]   Normal   0x00000000 -> 0x00008000
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000] Movable zone start PFN for each node
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000] Early memory PFN ranges
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000]     0: 0x00000000 -> 0x00008000
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000] On node 0 totalpages: 32768
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000] free_area_init_node: node 0, pgdat 8034d4c0, node_mem_map 81000000
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000]   Normal zone: 256 pages used for memmap
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000]   Normal zone: 0 pages reserved
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000]   Normal zone: 32512 pages, LIFO batch:7
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000] pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.000000] pcpu-alloc: [0] 0 
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 32512
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.000000] Kernel command line:  board=AP147 console=ttyS0,115200 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),1024k(oem),13504k(rootfs),1472k(kernel),64k(art),14976k@0x150000(firmware) rootfstype=squashfs,jffs2 noinitrd cra
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] PID hash table entries: 512 (order: -1, 2048 bytes)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Dentry cache hash table entries: 16384 (order: 4, 65536 bytes)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Inode-cache hash table entries: 8192 (order: 3, 32768 bytes)
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.000000] Primary data cache 32kB, 4-way, VIPT, cache aliases, linesize 32 bytes
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Writing ErrCtl register=00000000
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Readback ErrCtl register=00000000
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Memory: 126084k/131072k available (2356k kernel code, 4988k reserved, 642k data, 224k init, 0k highmem)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] SLUB: Genslabs=9, HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] NR_IRQS:83
Jan  1 01:00:09 hh40 kern.info kernel: [    0.000000] Calibrating delay loop... 432.53 BogoMIPS (lpj=2162688)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.060000] pid_max: default: 32768 minimum: 301
Jan  1 01:00:09 hh40 kern.info kernel: [    0.060000] Mount-cache hash table entries: 512
Jan  1 01:00:09 hh40 kern.info kernel: [    0.070000] Performance counters: mips/24K PMU enabled, 2 32-bit counters available to each CPU, irq 13
Jan  1 01:00:09 hh40 kern.info kernel: [    0.080000] NET: Registered protocol family 16
Jan  1 01:00:09 hh40 kern.info kernel: [    0.080000] gpiochip_add: registered GPIOs 0 to 17 on device: ath79
Jan  1 01:00:09 hh40 kern.info kernel: [    0.090000] MIPS: machine is Qualcomm Atheros AP147 reference board
Jan  1 01:00:09 hh40 kern.info kernel: [    0.090000] AP147 Reference Board Id is 255
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.100000] ar724x-pci ar724x-pci.0: PCIe link is down
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.100000] registering PCI controller with io_map_base unset
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.110000] 
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.110000] WLAN firmware dump buffer allocation of 2097152 bytes @ address 0x87a00000- SUCCESS !!!
Jan  1 01:00:09 hh40 kern.err kernel: [    0.120000] ar71xx: invalid MDIO id 1
Jan  1 01:00:09 hh40 kern.info kernel: [    0.520000] bio: create slab <bio-0> at 0
Jan  1 01:00:09 hh40 kern.info kernel: [    0.530000] PCI host bridge to bus 0000:00
Jan  1 01:00:09 hh40 kern.info kernel: [    0.530000] pci_bus 0000:00: root bus resource [mem 0x10000000-0x11ffffff]
Jan  1 01:00:09 hh40 kern.info kernel: [    0.540000] pci_bus 0000:00: root bus resource [io  0x0000]
Jan  1 01:00:09 hh40 kern.info kernel: [    0.540000] Switching to clocksource MIPS
Jan  1 01:00:09 hh40 kern.info kernel: [    0.550000] NET: Registered protocol family 2
Jan  1 01:00:09 hh40 kern.info kernel: [    0.550000] IP route cache hash table entries: 1024 (order: 0, 4096 bytes)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.550000] TCP established hash table entries: 4096 (order: 3, 32768 bytes)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.560000] TCP bind hash table entries: 4096 (order: 2, 16384 bytes)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.560000] TCP: Hash tables configured (established 4096 bind 4096)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.570000] TCP reno registered
Jan  1 01:00:09 hh40 kern.info kernel: [    0.570000] UDP hash table entries: 256 (order: 0, 4096 bytes)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.580000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
Jan  1 01:00:09 hh40 user.info sysinit: /etc/rc.common: line 1: can't create /proc/1
Jan  1 01:00:09 hh40 user.info sysinit: 677/oom_score_adj: nonexistent directory
Jan  1 01:00:09 hh40 kern.info kernel: [    0.580000] NET: Registered protocol family 1
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.590000] PCI: CLS 0 bytes, default 32
Jan  1 01:00:09 hh40 kern.info kernel: [    0.600000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
Jan  1 01:00:09 hh40 kern.info kernel: [    0.610000] JFFS2 version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
Jan  1 01:00:09 hh40 kern.info kernel: [    0.620000] msgmni has been set to 246
Jan  1 01:00:09 hh40 kern.info kernel: [    0.620000] io scheduler noop registered
Jan  1 01:00:09 hh40 kern.info kernel: [    0.620000] io scheduler deadline registered (default)
Jan  1 01:00:09 hh40 kern.info kernel: [    0.630000] Serial: 8250/16550 driver, 1 ports, IRQ sharing disabled
Jan  1 01:00:09 hh40 kern.info kernel: [    0.650000] serial8250.0: ttyS0 at MMIO 0x18020000 (irq = 11) is a 16550A
Jan  1 01:00:09 hh40 kern.info kernel: [    0.660000] console [ttyS0] enabled, bootconsole disabled
Jan  1 01:00:09 hh40 kern.warn kernel: [    0.680000] m25p80 spi0.0: found w25q256, expected m25p80
Jan  1 01:00:09 hh40 kern.info kernel: [    0.680000] m25p80 spi0.0: w25q256 (32768 Kbytes)
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.690000] 7 cmdlinepart partitions found on MTD device spi0.0
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.690000] Creating 7 MTD partitions on "spi0.0":
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.700000] 0x000000000000-0x000000040000 : "u-boot"
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.700000] 0x000000040000-0x000000050000 : "u-boot-env"
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.710000] 0x000000050000-0x000000150000 : "oem"
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.720000] 0x000000150000-0x000000e80000 : "rootfs"
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.720000] mtd: partition "rootfs" set to be root filesystem
Jan  1 01:00:09 hh40 kern.info kernel: [    0.730000] mtd: partition "rootfs_data" created automatically, ofs=B90000, len=2F0000 
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.740000] 0x000000b90000-0x000000e80000 : "rootfs_data"
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.740000] 0x000000e80000-0x000000ff0000 : "kernel"
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.750000] 0x000000ff0000-0x000001000000 : "art"
Jan  1 01:00:09 hh40 kern.notice kernel: [    0.760000] 0x000000150000-0x000000ff0000 : "firmware"
Jan  1 01:00:09 hh40 kern.info kernel: [    0.770000] ag71xx_module_init start
Jan  1 01:00:09 hh40 kern.info kernel: [    0.770000] ag71xx_sgmii_procfs_init start
Jan  1 01:00:09 hh40 kern.info kernel: [    0.790000] ag71xx_mdio: probed
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.820000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.850000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.870000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.890000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
Jan  1 01:00:09 hh40 kern.debug kernel: [    0.920000] ar8216: Unknown Atheros device [ver=2, rev=1, phy_id=004dd042]
Jan  1 01:00:09 hh40 kern.info kernel: [    0.930000] ag71xx_mdio: probed
Jan  1 01:00:09 hh40 kern.info kernel: [    0.930000] ag71xx_probe start
Jan  1 01:00:09 hh40 kern.info kernel: [    0.940000] eth0: Atheros AG71xx at 0xb9000000, irq 4
Jan  1 01:00:09 hh40 kern.info kernel: [    0.940000] ag71xx_hw_init start
Jan  1 01:00:09 hh40 kern.info kernel: [    0.940000] ag71xx_hw_stop start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.500000] ag71xx_hw_setup start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.500000] ag71xx_dma_reset start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.510000] ag71xx_phy_connect start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.510000] dev_to_mii_bus start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.510000] dev_find_class start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.520000] ag71xx_phy_connect_multi start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.520000] ag71xx ag71xx.0: eth0: connected to PHY at ag71xx-mdio.1:04 [uid=004dd042, driver=Generic PHY]
Jan  1 01:00:09 hh40 kern.info kernel: [    1.530000] ag71xx_probe start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.540000] eth1: Atheros AG71xx at 0xba000000, irq 5
Jan  1 01:00:09 hh40 kern.info kernel: [    1.540000] ag71xx_hw_init start
Jan  1 01:00:09 hh40 kern.info kernel: [    1.540000] ag71xx_hw_stop start
Jan  1 01:00:09 hh40 kern.info kernel: [    2.100000] ag71xx_hw_setup start
Jan  1 01:00:09 hh40 kern.info kernel: [    2.100000] ag71xx_dma_reset start
Jan  1 01:00:09 hh40 kern.info kernel: [    2.100000] ag71xx_phy_connect start
Jan  1 01:00:09 hh40 kern.info kernel: [    2.110000] dev_to_mii_bus start
Jan  1 01:00:09 hh40 kern.info kernel: [    2.110000] dev_find_class start
Jan  1 01:00:09 hh40 kern.info kernel: [    2.120000] eth1: Found an AR934X built-in switch
Jan  1 01:00:09 hh40 kern.info kernel: [    3.150000] TCP cubic registered
Jan  1 01:00:09 hh40 kern.info kernel: [    3.150000] NET: Registered protocol family 17
Jan  1 01:00:09 hh40 kern.notice kernel: [    3.160000] Bridge firewalling registered
Jan  1 01:00:09 hh40 kern.info kernel: [    3.160000] 8021q: 802.1Q VLAN Support v1.8
Jan  1 01:00:09 hh40 kern.info kernel: [    3.170000] ### of_selftest(): No testcase data in device tree; not running tests
Jan  1 01:00:09 hh40 kern.info kernel: [    3.180000] VFS: Mounted root (squashfs filesystem) readonly on device 31:3.
Jan  1 01:00:09 hh40 kern.info kernel: [    3.190000] Freeing unused kernel memory: 224k freed
Jan  1 01:00:09 hh40 kern.info kernel: [    5.030000] ag71xx_open start 1
Jan  1 01:00:09 hh40 kern.info kernel: [    5.040000] ag71xx_rings_init start
Jan  1 01:00:09 hh40 kern.info kernel: [    5.040000] ag71xx_ring_alloc start
Jan  1 01:00:09 hh40 kern.info kernel: [    5.040000] ag71xx_ring_tx_init start
Jan  1 01:00:09 hh40 kern.info kernel: [    5.050000] ag71xx_ring_alloc start
Jan  1 01:00:09 hh40 kern.info kernel: [    5.050000] ag71xx_ring_rx_init start
Jan  1 01:00:09 hh40 kern.info kernel: [    5.050000] ag71xx_phy_start start
Jan  1 01:00:09 hh40 kern.info kernel: [    5.060000] ag71xx_hw_set_macaddr start
Jan  1 01:00:09 hh40 kern.debug kernel: [    5.160000] Registered led device: led_wifi
Jan  1 01:00:09 hh40 kern.debug kernel: [    5.160000] Registered led device: led_wps
Jan  1 01:00:09 hh40 kern.debug kernel: [    5.160000] Registered led device: led_lan1
Jan  1 01:00:09 hh40 kern.debug kernel: [    5.160000] Registered led device: led_lan2
Jan  1 01:00:09 hh40 kern.debug kernel: [    5.160000] Registered led device: led_wan1
Jan  1 01:00:09 hh40 kern.debug kernel: [    5.160000] Registered led device: led_wan2
Jan  1 01:00:09 hh40 kern.notice kernel: [    8.450000] JFFS2 notice: (647) jffs2_build_xattr_subsystem: complete building xattr subsystem, 1 of xdatum (1 unchecked, 0 orphan) and 12 of xref (0 dead, 0 orphan) found.
Jan  1 01:00:09 hh40 kern.info kernel: [    8.810000] ag71xx_stop start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.810000] ag71xx_phy_stop start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.820000] ag71xx_stop xx stop
Jan  1 01:00:09 hh40 kern.info kernel: [    8.820000] ag71xx_hw_stop start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.820000] ag71xx_dma_reset start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.830000] ag71xx_rings_cleanup start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.830000] ag71xx_ring_rx_clean start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.830000] ag71xx_ring_free start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.840000] ag71xx_ring_tx_clean start
Jan  1 01:00:09 hh40 kern.info kernel: [    8.840000] ag71xx_ring_free start
Jan  1 01:00:10 hh40 kern.warn kernel: [    9.940000] ssdk_plat_init start
Jan  1 01:00:10 hh40 kern.warn kernel: [    9.940000] chip_version:0x0
Jan  1 01:00:10 hh40 kern.warn kernel: [    9.950000] chip_version:0x2
Jan  1 01:00:10 hh40 kern.warn kernel: [    9.950000] Register QCA PHY driver
Jan  1 01:00:10 hh40 kern.warn kernel: [    9.950000] PHY ID is 0x4dd042
Jan  1 01:00:10 hh40 kern.warn kernel: [   10.000000] qca probe f2 phy driver succeeded!
Jan  1 01:00:10 hh40 kern.warn kernel: [   10.010000] qca-ssdk module init succeeded!
Jan  1 01:00:10 hh40 kern.info kernel: [   10.190000] NET: Registered protocol family 10
Jan  1 01:00:10 hh40 kern.notice kernel: [   10.560000] SCSI subsystem initialized
Jan  1 01:00:10 hh40 kern.info kernel: [   10.750000] usbcore: registered new interface driver usbfs
Jan  1 01:00:10 hh40 kern.info kernel: [   10.760000] usbcore: registered new interface driver hub
Jan  1 01:00:10 hh40 kern.info kernel: [   10.760000] usbcore: registered new device driver usb
Jan  1 01:00:10 hh40 kern.info kernel: [   10.920000] Button Hotplug driver version 0.4.1
Jan  1 01:00:11 hh40 kern.info kernel: [   11.200000] NTFS driver 2.1.30 [Flags: R/O MODULE].
Jan  1 01:00:11 hh40 kern.info kernel: [   11.510000] PPP generic driver version 2.4.2
Jan  1 01:00:11 hh40 kern.info kernel: [   11.540000] NET: Registered protocol family 24
Jan  1 01:00:11 hh40 kern.info kernel: [   11.720000] bonding: Ethernet Channel Bonding Driver: v3.7.1 (April 27, 2011)
Jan  1 01:00:11 hh40 kern.info kernel: [   11.930000] ip_tables: (C) 2000-2006 Netfilter Core Team
Jan  1 01:00:12 hh40 kern.info kernel: [   12.200000] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
Jan  1 01:00:12 hh40 kern.info kernel: [   12.200000] ehci-platform ehci-platform.0: Generic Platform EHCI Controller
Jan  1 01:00:12 hh40 kern.info kernel: [   12.210000] ehci-platform ehci-platform.0: new USB bus registered, assigned bus number 1
Jan  1 01:00:12 hh40 kern.info kernel: [   12.250000] ehci-platform ehci-platform.0: irq 3, io mem 0x1b000000
Jan  1 01:00:12 hh40 kern.info kernel: [   12.270000] ehci-platform ehci-platform.0: USB 2.0 started, EHCI 1.00
Jan  1 01:00:12 hh40 kern.info kernel: [   12.270000] hub 1-0:1.0: USB hub found
Jan  1 01:00:12 hh40 kern.info kernel: [   12.280000] hub 1-0:1.0: 1 port detected
Jan  1 01:00:12 hh40 kern.info kernel: [   12.390000] nf_conntrack version 0.5.0 (1973 buckets, 7892 max)
Jan  1 01:00:12 hh40 kern.info kernel: [   12.610000] usb 1-1: new high-speed USB device number 2 using ehci-platform
Jan  1 01:00:13 hh40 kern.info kernel: [   13.030000] xt_time: kernel timezone is +0100
Jan  1 01:00:13 hh40 kern.warn kernel: [   13.700000] xt_IPMARK: Unknown symbol xtnu_unregister_targets (err 0)
Jan  1 01:00:13 hh40 kern.warn kernel: [   13.710000] xt_IPMARK: Unknown symbol xtnu_register_targets (err 0)
Jan  1 01:00:13 hh40 kern.warn kernel: [   13.780000] nf_conntrack_rtsp v0.6.21 loading
Jan  1 01:00:13 hh40 kern.warn kernel: [   13.800000] nf_nat_rtsp v0.6.21 loading
Jan  1 01:00:13 hh40 kern.info kernel: [   13.870000] Ebtables v2.0 registered
Jan  1 01:00:14 hh40 kern.info kernel: [   14.180000] ip6_tables: (C) 2000-2006 Netfilter Core Team
Jan  1 01:00:14 hh40 kern.info kernel: [   14.570000] AR71XX_RESET_REG_WDOG_CTRL: 0x0
Jan  1 01:00:14 hh40 kern.info kernel: [   14.570000]  
Jan  1 01:00:14 hh40 kern.info kernel: [   14.730000] Initializing USB Mass Storage driver...
Jan  1 01:00:14 hh40 kern.info kernel: [   14.740000] scsi0 : usb-storage 1-1:1.5
Jan  1 01:00:14 hh40 kern.info kernel: [   14.750000] usbcore: registered new interface driver usb-storage
Jan  1 01:00:14 hh40 kern.info kernel: [   14.750000] USB Mass Storage support registered.
Jan  1 01:00:14 hh40 kern.info kernel: [   14.830000] usbcore: registered new interface driver cdc_ether
Jan  1 01:00:14 hh40 kern.info kernel: [   14.930000] rndis_host 1-1:1.0: usb0: register 'rndis_host' at usb-ehci-platform.0-1, RNDIS device, ba:d4:cb:55:0d:b6
Jan  1 01:00:14 hh40 kern.info kernel: [   14.940000] usbcore: registered new interface driver rndis_host
Jan  1 01:00:15 hh40 kern.info kernel: [   15.040000] fuse init (API version 7.18)
Jan  1 01:00:15 hh40 kern.notice kernel: [   15.740000] scsi 0:0:0:0: Direct-Access     ONETOUCH MobileBroadBand  2.31 PQ: 0 ANSI: 2
Jan  1 01:00:15 hh40 kern.notice kernel: [   15.760000] sd 0:0:0:0: [sda] 30720 2048-byte logical blocks: (62.9 MB/60.0 MiB)
Jan  1 01:00:15 hh40 kern.notice kernel: [   15.760000] sd 0:0:0:0: [sda] Write Protect is off
Jan  1 01:00:15 hh40 kern.debug kernel: [   15.770000] sd 0:0:0:0: [sda] Mode Sense: 0f 00 00 00
Jan  1 01:00:15 hh40 kern.notice kernel: [   15.770000] sd 0:0:0:0: [sda] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
Jan  1 01:00:15 hh40 kern.notice kernel: [   15.780000] sd 0:0:0:0: [sda] 30720 2048-byte logical blocks: (62.9 MB/60.0 MiB)
Jan  1 01:00:15 hh40 kern.info kernel: [   15.800000]  sda:
Jan  1 01:00:15 hh40 kern.notice kernel: [   15.800000] sd 0:0:0:0: [sda] 30720 2048-byte logical blocks: (62.9 MB/60.0 MiB)
Jan  1 01:00:15 hh40 kern.notice kernel: [   15.810000] sd 0:0:0:0: [sda] Attached SCSI removable disk
Jan  1 01:00:16 hh40 kern.warn kernel: [   16.460000] mem_manager: module license 'unspecified' taints kernel.
Jan  1 01:00:16 hh40 kern.warn kernel: [   16.460000] Disabling lock debugging due to kernel taint
Jan  1 01:00:16 hh40 kern.warn kernel: [   16.470000] __mm_init_module 
Jan  1 01:00:16 hh40 kern.info kernel: [   16.700000] ath_dfs: Version 2.0.0
Jan  1 01:00:16 hh40 kern.info kernel: [   16.700000] Copyright (c) 2005-2006 Atheros Communications, Inc. All Rights Reserved
Jan  1 01:00:16 hh40 kern.info kernel: [   16.730000] ath_spectral: Version 2.0.0
Jan  1 01:00:16 hh40 kern.info kernel: [   16.730000] Copyright (c) 2005-2009 Atheros Communications, Inc. All Rights Reserved
Jan  1 01:00:17 hh40 kern.info kernel: [   17.920000] ath_hal: 0.9.17.1 (AR5416, AR9380, REGOPS_FUNC, PRIVATE_DIAG, WRITE_EEPROM, 11D)
Jan  1 01:00:17 hh40 kern.info kernel: [   17.950000] ath_rate_atheros: Copyright (c) 2001-2005 Atheros Communications, Inc, All Rights Reserved
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.040000] ath_tx99: Version 2.0
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.040000] Copyright (c) 2010 Atheros Communications, Inc, All Rights Reserved
Jan  1 01:00:18 hh40 kern.info kernel: [   18.250000] ath_dev: Copyright (c) 2001-2007 Atheros Communications, Inc, All Rights Reserved
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.280000] __ath_attach: Set global_scn[0]
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.290000] *** All the minfree values should be <= ATH_TXBUF-32, otherwise default value will be used instead ***
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.300000] ACBKMinfree = 48
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.300000] ACBEMinfree = 32
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.300000] ACVIMinfree = 16
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.310000] ACVOMinfree = 0
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.310000] CABMinfree = 48
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.310000] UAPSDMinfree = 0
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.320000] ATH_TXBUF=2700
Jan  1 01:00:18 hh40 kern.info kernel: [   18.330000] Enterprise mode: 0x03fc0000
Jan  1 01:00:18 hh40 kern.info kernel: [   18.330000] Restoring Cal data from FS
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.340000] qdf_fs_read[59], Open File /tmp/wifi0.caldata SUCCESS!!file system magic:16914836super blocksize:4096inode 194file size:12064qdf_fs_read[79]: caldata data size mismatch, fsize=12064, cal_size=1088
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.350000] ART Version : -48.0.0
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.360000] SW Image Version : -48.0.0.0.0
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.360000] Board Revision :  
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.370000] ar9300_attach: nf_2_nom -110 nf_2_max -60 nf_2_min -125 
Jan  1 01:00:18 hh40 kern.info kernel: [   18.380000] SPECTRAL : get_capability not registered
Jan  1 01:00:18 hh40 kern.info kernel: [   18.380000] HAL_CAP_PHYDIAG : Capable
Jan  1 01:00:18 hh40 kern.info kernel: [   18.380000] SPECTRAL : Need to fix the capablity check for RADAR (spectral_attach : 237)
Jan  1 01:00:18 hh40 kern.info kernel: [   18.390000] SPECTRAL : get_capability not registered
Jan  1 01:00:18 hh40 kern.info kernel: [   18.400000] HAL_CAP_RADAR   : Capable
Jan  1 01:00:18 hh40 kern.info kernel: [   18.400000] SPECTRAL : Need to fix the capablity check for SPECTRAL
Jan  1 01:00:18 hh40 kern.info kernel: [   18.400000]  (spectral_attach : 242)
Jan  1 01:00:18 hh40 kern.info kernel: [   18.410000] SPECTRAL : get_capability not registered
Jan  1 01:00:18 hh40 kern.info kernel: [   18.420000] HAL_CAP_SPECTRAL_SCAN : Capable
Jan  1 01:00:18 hh40 kern.info kernel: [   18.420000] SPECTRAL : get_tsf64 not registered
Jan  1 01:00:18 hh40 kern.err kernel: [   18.430000] spectral_init_netlink 78 NULL SKB
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.430000] SPECTRAL : No ADVANCED SPECTRAL SUPPORT
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.440000] SPECTRAL :----- module attached
Jan  1 01:00:18 hh40 kern.info kernel: [   18.440000] Green-AP : Green-AP : Attached
Jan  1 01:00:18 hh40 kern.info kernel: [   18.440000] 
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.450000] ath_get_caps[6156] rx chainmask mismatch actual 3 sc_chainmak 0
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.460000] ath_get_caps[6131] tx chainmask mismatch actual 3 sc_chainmak 0
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.470000] band steering initialized for direct attach hardware 
Jan  1 01:00:18 hh40 kern.info kernel: [   18.480000] ieee80211_bsteering_attach: Band steering initialized
Jan  1 01:00:18 hh40 kern.info kernel: [   18.490000] acfg_attach: 2884: Netlink socket created:86f3ba00
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.490000] ath_attach_dfs[12577] dfsdomain 1
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.500000] dfs_attach: event log enabled by default
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.510000] SPECTRAL : module already attached
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.520000] ath_attach: Set global_ic[1]..gloabl_ic ptr:8632ae80
Jan  1 01:00:18 hh40 kern.info kernel: [   18.520000] osif_wrap_attach:441 osif wrap attached
Jan  1 01:00:18 hh40 kern.info kernel: [   18.530000] osif_wrap_devt_init:402 osif wrap dev table init done
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.530000]  Wrap Attached: Wrap_com =86f3b200 ic->ic_wrap_com=86f3b200 &wrap_com->wc_devt=86f3b200 
Jan  1 01:00:18 hh40 kern.warn kernel: [   18.550000] ath_tx_paprd_init sc 86368000 PAPRD disabled in HAL
Jan  1 01:00:18 hh40 kern.info kernel: [   18.560000] wifi0: Atheros ???: mem=0xb8100000, irq=47
Jan  1 01:00:18 hh40 kern.info kernel: [   18.570000] ath_da_pci:  (Atheros/multi-bss)
Jan  1 01:00:19 hh40 kern.info kernel: [   19.080000] ath_ol_pci:  (Atheros/multi-bss)
Jan  1 01:00:19 hh40 kern.warn kernel: [   19.170000] __sa_init_module 
Jan  1 01:00:19 hh40 user.info sysinit: cat: can't open '1': No such file or directory
Jan  1 01:00:21 hh40 user.info sysinit: Successfully initialized wpa_supplicant
Jan  1 01:00:21 hh40 user.info sysinit: killall: iface-mgr: no process killed
Jan  1 01:00:22 hh40 kern.info kernel: [   22.230000] ag71xx_open start 1
Jan  1 01:00:22 hh40 kern.info kernel: [   22.230000] ag71xx_rings_init start
Jan  1 01:00:22 hh40 kern.info kernel: [   22.240000] ag71xx_ring_alloc start
Jan  1 01:00:22 hh40 kern.info kernel: [   22.240000] ag71xx_ring_tx_init start
Jan  1 01:00:22 hh40 kern.info kernel: [   22.240000] ag71xx_ring_alloc start
Jan  1 01:00:22 hh40 kern.info kernel: [   22.250000] ag71xx_ring_rx_init start
Jan  1 01:00:22 hh40 kern.info kernel: [   22.250000] ag71xx_phy_start start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.340000] ag71xx_hw_set_macaddr start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.350000] ADDRCONF(NETDEV_UP): eth1: link is not ready
Jan  1 01:00:23 hh40 kern.info kernel: [   23.410000] ag71xx_stop start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.410000] ag71xx_phy_stop start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.420000] ag71xx_stop xx stop
Jan  1 01:00:23 hh40 kern.info kernel: [   23.420000] ag71xx_hw_stop start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.420000] ag71xx_dma_reset start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.430000] ag71xx_rings_cleanup start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.430000] ag71xx_ring_rx_clean start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.440000] ag71xx_ring_free start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.440000] ag71xx_ring_tx_clean start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.440000] ag71xx_ring_free start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.450000] ag71xx_open start 1
Jan  1 01:00:23 hh40 kern.info kernel: [   23.460000] ag71xx_rings_init start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.460000] ag71xx_ring_alloc start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.460000] ag71xx_ring_tx_init start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.470000] ag71xx_ring_alloc start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.470000] ag71xx_ring_rx_init start
Jan  1 01:00:23 hh40 kern.info kernel: [   23.480000] ag71xx_phy_start start
Jan  1 01:00:23 hh40 kern.warn kernel: [   23.980000] try to mount /dev/sda 1
Jan  1 01:00:23 hh40 kern.warn kernel: [   23.980000] mount -t vfat -o rw,sync /dev/sda /cache
Jan  1 01:00:24 hh40 kern.warn kernel: [   24.000000] mount /dev/sda on /cache successfully
Jan  1 01:00:24 hh40 kern.info kernel: [   24.530000] ag71xx_hw_set_macaddr start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.530000] ADDRCONF(NETDEV_UP): eth1: link is not ready
Jan  1 01:00:24 hh40 kern.info kernel: [   24.550000] device eth1 entered promiscuous mode
Jan  1 01:00:24 hh40 kern.info kernel: [   24.550000] ADDRCONF(NETDEV_UP): br-lan: link is not ready
Jan  1 01:00:24 hh40 daemon.notice netifd: Interface 'lan' is now up
Jan  1 01:00:24 hh40 daemon.notice netifd: Interface 'loopback' is now up
Jan  1 01:00:24 hh40 daemon.notice netifd: Interface 'wan6' is now up
Jan  1 01:00:24 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:24 hh40 daemon.notice netifd: Interface 'wan' is now up
Jan  1 01:00:24 hh40 daemon.notice netifd: Interface 'wan' is set ipv6 route
Jan  1 01:00:24 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:24 hh40 kern.info kernel: [   24.870000] ag71xx_open start 1
Jan  1 01:00:24 hh40 kern.info kernel: [   24.870000] ag71xx_rings_init start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.880000] ag71xx_ring_alloc start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.880000] ag71xx_ring_tx_init start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.880000] ag71xx_ring_alloc start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.890000] ag71xx_ring_rx_init start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.890000] ag71xx_phy_start start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.900000] ag71xx_hw_set_macaddr start
Jan  1 01:00:24 hh40 kern.info kernel: [   24.910000] ADDRCONF(NETDEV_UP): eth0: link is not ready
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] ag71xx_link_adjust adjust ... open:1, stop:1
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] ag71xx_fast_reset start
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] ag71xx_dma_reset start
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] ag71xx_hw_setup start
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] ag71xx_hw_set_macaddr start
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] ag71xx_hw_start start
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] ag71xx_speed_str start
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] eth1: link up (1000Mbps/Full duplex).
Jan  1 01:00:25 hh40 kern.info kernel: [   25.170000] eth1: link up kobject_uevent.
Jan  1 01:00:25 hh40 kern.info kernel: [   25.200000] br-lan: port 1(eth1) entered forwarding state
Jan  1 01:00:25 hh40 kern.info kernel: [   25.210000] br-lan: port 1(eth1) entered forwarding state
Jan  1 01:00:25 hh40 kern.info kernel: [   25.220000] ADDRCONF(NETDEV_CHANGE): eth1: link becomes ready
Jan  1 01:00:25 hh40 kern.info kernel: [   25.280000] ADDRCONF(NETDEV_CHANGE): br-lan: link becomes ready
Jan  1 01:00:25 hh40 daemon.notice netifd: wan2 (1186): udhcpc (v1.19.4) started
Jan  1 01:00:25 hh40 daemon.notice netifd: wan2 (1186): Sending discover...
Jan  1 01:00:27 hh40 user.notice ifup: Enabling Router Solicitations on lan (br-lan)
Jan  1 01:00:27 hh40 kern.info kernel: [   27.210000] br-lan: port 1(eth1) entered forwarding state
Jan  1 01:00:27 hh40 user.info sysinit: Loading defaults
Jan  1 01:00:27 hh40 user.info sysinit: Loading synflood protection
Jan  1 01:00:28 hh40 user.info sysinit: Adding custom chains
Jan  1 01:00:28 hh40 user.info sysinit: Loading zones
Jan  1 01:00:28 hh40 daemon.notice netifd: wan2 (1186): Sending discover...
Jan  1 01:00:29 hh40 user.info sysinit: Loading forwardings
Jan  1 01:00:30 hh40 user.info sysinit: Loading rules
Jan  1 01:00:30 hh40 user.info sysinit: Loading redirects
Jan  1 01:00:30 hh40 user.info sysinit: Loading includes
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: Sending RS to usb0
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: Relayed 8 bytes to ff02::2%usb0
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: Received 192 Bytes from kernel%netlink
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: Received 48 Bytes from kernel%netlink
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:30 hh40 daemon.err 6relayd[1385]: Received 20 Bytes from kernel%netlink
Jan  1 01:00:30 hh40 user.info sysinit: /etc/rc.common: /usr/share/miniupnpd/firewall.include: line 14: fw3: not found
Jan  1 01:00:30 hh40 user.info sysinit: Optimizing conntrack
Jan  1 01:00:30 hh40 user.info sysinit: Loading interfaces
Jan  1 01:00:30 hh40 user.info firewall: adding lan (br-lan) to zone lan
Jan  1 01:00:31 hh40 daemon.notice netifd: wan2 (1186): Sending discover...
Jan  1 01:00:32 hh40 daemon.notice watchquagga[1505]: watchquagga 0.99.21 watching [zebra], mode [individual daemon restart]
Jan  1 01:00:33 hh40 daemon.err watchquagga[1505]: zebra state -> down : initial connection attempt failed
Jan  1 01:00:34 hh40 authpriv.info dropbear[1546]: Running in background
Jan  1 01:00:34 hh40 user.notice ifup: Enabling Router Solicitations on wan6 (usb0)
Jan  1 01:00:34 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:34 hh40 daemon.err 6relayd[1385]: Received 128 Bytes from kernel%netlink
Jan  1 01:00:35 hh40 user.info sysinit: quagga.init: Starting zebra ... found old pid file entry 1501 ... found zebra running (1501) - skipping zebra.
Jan  1 01:00:35 hh40 user.info sysinit: quagga.init: Starting watchquagga ... found old pid file entry 1505 ... found watchquagga running (1505) - skipping watchquagga.
Jan  1 01:00:35 hh40 kern.alert kernel: [   35.940000] fast-classifier: starting up
Jan  1 01:00:35 hh40 kern.alert kernel: [   35.940000] fast-classifier: registered
Jan  1 01:00:36 hh40 user.info sysinit: jrd_oem_mount start
Jan  1 01:00:36 hh40 user.notice partition:  is for data partition!
Jan  1 01:00:36 hh40 user.notice partition: mount /dev/mtdblock2 as /oem ...
Jan  1 01:00:36 hh40 kern.notice kernel: [   36.160000] JFFS2 notice: (1691) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
Jan  1 01:00:36 hh40 user.notice partition: jrd_partition_init finish!
Jan  1 01:00:37 hh40 user.info firewall: adding wan6 (usb0) to zone wan
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan6' is now down
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' is now down
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 76 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 88 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 88 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 88 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 108 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 88 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 140 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 108 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 64 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 128 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 128 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 108 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan6' is now up
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 108 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' is now up
Jan  1 01:00:38 hh40 user.info sysinit: setting up led LAN1
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 88 Bytes from kernel%netlink
Jan  1 01:00:38 hh40 user.info sysinit: setting up led WAN1
Jan  1 01:00:38 hh40 user.info sysinit: setting up led LAN2
Jan  1 01:00:38 hh40 user.info sysinit: setting up led WAN2
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' is set ipv6 route
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.notice netifd: Interface 'wan' write resolv
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:38 hh40 daemon.err 6relayd[1385]: Received 64 Bytes from ::%usb0
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: Received 76 Bytes from kernel%netlink
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: Received 64 Bytes from kernel%netlink
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: Received 128 Bytes from kernel%netlink
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: --
Jan  1 01:00:39 hh40 daemon.err 6relayd[1385]: Received 128 Bytes from kernel%netlink
Jan  1 01:00:40 hh40 kern.warn kernel: [   40.040000] -----------------webs server start--------------
Jan  1 01:00:40 hh40 kern.warn kernel: [   40.710000] -----------------webs server initdata end--------------
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.030000] core_app start ... 
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.030000] 
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.220000] custom_info5
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.220000] 
Jan  1 01:00:41 hh40 user.notice ifup: Enabling Router Solicitations on wan (usb0)
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.460000] jrd_led_thread_init
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.460000] jrd_router init
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.460000] jrd_oem_router_get_info
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.470000] jrd_led_thread_func
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.550000] jrd_oem_router_get_info end
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.940000] Get wan mac addr:
Jan  1 01:00:41 hh40 kern.warn kernel: [   41.940000] 9c:4f:cf:55:de:55
Jan  1 01:00:43 hh40 user.info firewall: adding wan (usb0) to zone wan
Jan  1 01:00:43 hh40 daemon.warn 6relayd[1385]: Termination requested by signal.
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: Sending RS to usb0
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: Relayed 8 bytes to ff02::2%usb0
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: --
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: Received 192 Bytes from kernel%netlink
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: --
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: Received 48 Bytes from kernel%netlink
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: --
Jan  1 01:00:45 hh40 daemon.err 6relayd[2224]: Received 20 Bytes from kernel%netlink
Apr  3 00:51:56 hh40 daemon.notice watchquagga[1505]: Terminating on signal
Apr  3 00:51:57 hh40 daemon.info dnsmasq[2295]: started, version 2.73 cachesize 150
Apr  3 00:51:57 hh40 daemon.info dnsmasq[2295]: compile time options: IPv6 GNU-getopt no-DBus no-i18n no-IDN DHCP DHCPv6 no-Lua TFTP no-conntrack no-ipset no-auth no-DNSSEC loop-detect inotify
Apr  3 00:51:57 hh40 daemon.info dnsmasq-dhcp[2295]: DHCP, IP range 192.168.1.100 -- 192.168.1.249, lease time 12h
Apr  3 00:51:57 hh40 daemon.info dnsmasq[2295]: using local addresses only for domain lan
Apr  3 00:51:57 hh40 daemon.info dnsmasq[2295]: reading /tmp/resolv.conf.auto
Apr  3 00:51:57 hh40 daemon.info dnsmasq[2295]: using local addresses only for domain lan
Apr  3 00:51:57 hh40 daemon.info dnsmasq[2295]: using nameserver 192.168.225.1#53
Apr  3 00:51:57 hh40 daemon.info dnsmasq[2295]: read /etc/hosts - 1 addresses
Apr  3 00:51:57 hh40 daemon.info dnsmasq-dhcp[2295]: read /etc/ethers - 0 addresses
Apr  3 00:51:57 hh40 kern.warn kernel: [   47.560000] jrd_router init thread start
Apr  3 00:51:57 hh40 kern.warn kernel: [   47.640000] jrd_wifi_dec_valid_wifiparam ok
Apr  3 00:51:57 hh40 kern.warn kernel: [   47.810000] Get wan mac addr:
Apr  3 00:51:57 hh40 kern.warn kernel: [   47.810000] 9c:4f:cf:55:de:55
Apr  3 00:51:57 hh40 kern.warn kernel: [   47.870000] jrd_netlink_set_routermacclone_init
Apr  3 00:51:57 hh40 kern.warn kernel: [   48.310000] router get links 
Apr  3 00:51:57 hh40 kern.warn kernel: [   48.310000] 
Apr  3 00:51:58 hh40 kern.warn kernel: [   48.530000] wifi start ...
Apr  3 00:51:58 hh40 kern.warn kernel: [   48.630000] router cfg init end ... 
Apr  3 00:51:58 hh40 kern.warn kernel: [   48.630000] 
Apr  3 00:51:58 hh40 kern.warn kernel: [   48.650000] jrd_netlink_judgement start ... 
Apr  3 00:51:58 hh40 kern.warn kernel: [   48.650000] 
Apr  3 00:51:58 hh40 kern.warn kernel: [   49.130000] jrd_netlink_judgement timer:89
Apr  3 00:51:58 hh40 kern.warn kernel: [   49.390000] get nothing:
Apr  3 00:51:59 hh40 kern.warn kernel: [   49.820000] jrd_sys_thread start
Apr  3 00:51:59 hh40 kern.warn kernel: [   50.220000] jrd_oem_socket_monitor_thread start
Apr  3 00:51:59 hh40 daemon.notice easycwmpd: add event '0 BOOTSTRAP'
Apr  3 00:51:59 hh40 daemon.notice easycwmpd: add event '1 BOOT'
Apr  3 00:51:59 hh40 kern.warn kernel: [   50.380000] /cache is ok
Apr  3 00:51:59 hh40 kern.warn kernel: [   50.380000] 
Apr  3 00:52:00 hh40 daemon.notice easycwmpd: external script init
Apr  3 00:52:00 hh40 kern.warn kernel: [   50.710000] do nothing to eth0 ... 
Apr  3 00:52:00 hh40 kern.warn kernel: [   50.710000] 
Apr  3 00:52:00 hh40 kern.warn kernel: [   50.800000] jrd del_connect_redirect_rules lan:0 dial:1 config:1 0
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan6' is now down
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' is now down
Apr  3 00:52:00 hh40 daemon.warn dnsmasq[2295]: no servers found in /tmp/resolv.conf.auto, will retry
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 64 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan6' is now up
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' is now up
Apr  3 00:52:00 hh40 daemon.info dnsmasq[2295]: reading /tmp/resolv.conf.auto
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.info dnsmasq[2295]: using local addresses only for domain lan
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.info dnsmasq[2295]: using nameserver 192.168.225.1#53
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' is set ipv6 route
Apr  3 00:52:00 hh40 daemon.notice netifd: Interface 'wan' write resolv
Apr  3 00:52:00 hh40 kern.warn kernel: [   51.290000] start check 
Apr  3 00:52:00 hh40 kern.warn kernel: [   51.290000] 
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:00 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:52:00 hh40 kern.warn kernel: [   51.360000] jrd_netlink_judgement end 
Apr  3 00:52:00 hh40 kern.warn kernel: [   51.360000] 
Apr  3 00:52:00 hh40 kern.warn kernel: [   51.400000] start check 
Apr  3 00:52:00 hh40 kern.warn kernel: [   51.400000] 
Apr  3 00:52:01 hh40 daemon.notice watchquagga[2674]: watchquagga 0.99.21 watching [zebra], mode [individual daemon restart]
Apr  3 00:52:01 hh40 kern.warn kernel: [   51.650000] ath_net80211_dfs_clist_update: called, cmd=1, nollist=  (null), nentries=0
Apr  3 00:52:01 hh40 kern.warn kernel: [   51.660000] ath_attach_dfs[12577] dfsdomain 1
Apr  3 00:52:01 hh40 kern.warn kernel: [   51.660000] dfs_attach: event log enabled by default
Apr  3 00:52:01 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:01 hh40 daemon.err 6relayd[2224]: Received 64 Bytes from ::%usb0
Apr  3 00:52:01 hh40 kern.warn kernel: [   51.960000]  Disconnect_timeout value entered:10 
Apr  3 00:52:01 hh40 kern.warn kernel: [   52.000000]  reconfiguration_timeout value entered:60 
Apr  3 00:52:02 hh40 daemon.err watchquagga[2674]: zebra state -> down : initial connection attempt failed
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.690000] wlan_vap_create : enter. devhandle=0x86370380, opmode=IEEE80211_M_HOSTAP, flags=0x1
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.700000] ieee80211_mbo_vattach:MBO Initialized 
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.710000] ieee80211_oce_vattach: OCE Initialized 
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.710000] wlan_vap_create : exit. devhandle=0x86370380, vap=0x861c8000, opmode=IEEE80211_M_HOSTAP, flags=0x1.
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.720000] __ieee80211_smart_ant_init: Smart Antenna is not supported 
Apr  3 00:52:02 hh40 kern.err kernel: [   52.730000] VAP device ath0 created osifp: (8552ab80) os_if: (861c8000)
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.800000] siwfreq
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.800000] Set freq vap 0 stop send + 861c8000
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.810000] Set freq vap 0 stop send -861c8000
Apr  3 00:52:02 hh40 kern.warn kernel: [   52.860000] Set wait done --861c8000
Apr  3 00:52:02 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:02 hh40 daemon.err 6relayd[2224]: Received 64 Bytes from kernel%netlink
Apr  3 00:52:02 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:02 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:02 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:02 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:02 hh40 kern.warn kernel: [   53.070000] Setting Max Stations:32
Apr  3 00:52:02 hh40 kern.warn kernel: [   53.110000]  
Apr  3 00:52:02 hh40 kern.warn kernel: [   53.110000]  DES SSID SET= 
Apr  3 00:52:02 hh40 kern.warn kernel: [   53.120000] vap-0(ath0):set SIOC80211NWID, 10 characters
Apr  3 00:52:02 hh40 kern.warn kernel: [   53.130000]  
Apr  3 00:52:02 hh40 kern.warn kernel: [   53.130000]  DES SSID SET=HH40V_E8F4 
Apr  3 00:52:03 hh40 daemon.notice easycwmpd: init periodic inform: reference time = n/a, interval = 86400
Apr  3 00:52:03 hh40 daemon.notice easycwmpd: external: execute update_value_change  
Apr  3 00:52:04 hh40 daemon.notice easycwmpd: daemon started
Apr  3 00:52:04 hh40 daemon.notice easycwmpd: external: execute inform device_id 
Apr  3 00:52:04 hh40 daemon.notice easycwmpd: external script exit
Apr  3 00:52:04 hh40 daemon.notice easycwmpd: add event '1 BOOT'
Apr  3 00:52:04 hh40 daemon.notice easycwmpd: interface usb0 has ip 192.168.225.111
Apr  3 00:52:04 hh40 daemon.notice easycwmpd: start session
Apr  3 00:52:04 hh40 user.notice ifup: Enabling Router Solicitations on wan6 (usb0)
Apr  3 00:52:05 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 00:52:05 hh40 daemon.notice easycwmpd: external script init
Apr  3 00:52:05 hh40 kern.warn kernel: [   56.290000]  ieee80211_ioctl_siwmode: imr.ifm_active=131712, new mode=3, valid=1 
Apr  3 00:52:05 hh40 kern.warn kernel: [   56.290000]  DEVICE IS DOWN ifname=ath0
Apr  3 00:52:05 hh40 kern.warn kernel: [   56.320000]  DEVICE IS DOWN ifname=ath0
Apr  3 00:52:06 hh40 kern.warn kernel: [   56.860000] Warning: node not in table 0x855be000
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:06 hh40 kern.info kernel: [   57.050000] 8021q: adding VLAN 0 to HW filter on device ath0
Apr  3 00:52:06 hh40 kern.info kernel: [   57.220000] device ath0 entered promiscuous mode
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: Received 108 Bytes from kernel%netlink
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: Received 64 Bytes from kernel%netlink
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:06 hh40 daemon.err 6relayd[2224]: Received 60 Bytes from kernel%netlink
Apr  3 00:52:06 hh40 kern.info kernel: [   57.230000] br-lan: port 2(ath0) entered forwarding state
Apr  3 00:52:06 hh40 kern.info kernel: [   57.230000] br-lan: port 2(ath0) entered forwarding state
Apr  3 00:52:07 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 00:52:07 hh40 daemon.err watchquagga[2674]: Forked background command [pid 3048]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 00:52:07 hh40 daemon.warn watchquagga[2674]: restart zebra process 3048 exited with non-zero status 2
Apr  3 00:52:07 hh40 user.info firewall: removing wan6 (usb0) from zone wan
Apr  3 00:52:08 hh40 daemon.notice easycwmpd: send Inform
Apr  3 00:52:08 hh40 user.info firewall: adding wan6 (usb0) to zone wan
Apr  3 00:52:08 hh40 kern.info kernel: [   59.230000] br-lan: port 2(ath0) entered forwarding state
Apr  3 00:52:09 hh40 kern.warn kernel: [   59.820000] mlme_create_infra_bss : Overriding HT40 channel with HT20 channel
Apr  3 00:52:09 hh40 kern.warn kernel: [   59.890000] __ieee80211_smart_ant_init: Smart Antenna is not supported 
Apr  3 00:52:10 hh40 user.notice ifup: Enabling Router Solicitations on loopback (lo)
Apr  3 00:52:30 hh40 kern.warn kernel: [   80.500000] conn status indication received
Apr  3 00:52:30 hh40 kern.warn kernel: [   80.520000] start check 
Apr  3 00:52:30 hh40 kern.warn kernel: [   80.520000] 
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30145 milliseconds
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: external script exit
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: end session failed
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: retry session in 7 sec, RetryCount = 1
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: http server initialized
Apr  3 00:52:38 hh40 daemon.notice easycwmpd: entering main loop
Apr  3 00:52:42 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:42 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:52:42 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:42 hh40 daemon.err 6relayd[2224]: Received 60 Bytes from kernel%netlink
Apr  3 00:52:42 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:42 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:43 hh40 daemon.err 6relayd[2224]: Received 64 Bytes from ::%br-lan
Apr  3 00:52:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:43 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:44 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:44 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: Received 8 Bytes from fe80::1c16:2c8f:1478:1c73%br-lan
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: Sending RS to usb0
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: Relayed 8 bytes to ff02::2%usb0
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:52:45 hh40 daemon.info dnsmasq-dhcp[2295]: DHCPDISCOVER(br-lan) 10.0.0.1 00:13:3b:5f:05:9a 
Apr  3 00:52:45 hh40 daemon.info dnsmasq-dhcp[2295]: DHCPOFFER(br-lan) 192.168.1.190 00:13:3b:5f:05:9a 
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:45 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:52:45 hh40 daemon.info dnsmasq-dhcp[2295]: DHCPREQUEST(br-lan) 192.168.1.190 00:13:3b:5f:05:9a 
Apr  3 00:52:45 hh40 daemon.info dnsmasq-dhcp[2295]: DHCPACK(br-lan) 192.168.1.190 00:13:3b:5f:05:9a cube
Apr  3 00:52:45 hh40 daemon.notice easycwmpd: start session
Apr  3 00:52:45 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 00:52:45 hh40 daemon.notice easycwmpd: external script init
Apr  3 00:52:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:46 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:52:47 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 00:52:48 hh40 daemon.notice easycwmpd: send Inform
Apr  3 00:52:49 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:49 hh40 daemon.err 6relayd[2224]: Received 8 Bytes from fe80::1c16:2c8f:1478:1c73%br-lan
Apr  3 00:52:49 hh40 daemon.err 6relayd[2224]: Sending RS to usb0
Apr  3 00:52:49 hh40 daemon.err 6relayd[2224]: Relayed 8 bytes to ff02::2%usb0
Apr  3 00:52:53 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:53 hh40 daemon.err 6relayd[2224]: Received 8 Bytes from fe80::1c16:2c8f:1478:1c73%br-lan
Apr  3 00:52:53 hh40 daemon.err 6relayd[2224]: Sending RS to usb0
Apr  3 00:52:53 hh40 daemon.err 6relayd[2224]: Relayed 8 bytes to ff02::2%usb0
Apr  3 00:52:57 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:52:57 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:01 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:05 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:05 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:53:07 hh40 daemon.err watchquagga[2674]: Forked background command [pid 3644]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 00:53:07 hh40 daemon.warn watchquagga[2674]: restart zebra process 3644 exited with non-zero status 2
Apr  3 00:53:16 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:16 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:18 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30034 milliseconds
Apr  3 00:53:18 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 00:53:18 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 00:53:18 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 00:53:18 hh40 daemon.notice easycwmpd: external script exit
Apr  3 00:53:18 hh40 daemon.notice easycwmpd: end session failed
Apr  3 00:53:18 hh40 daemon.notice easycwmpd: retry session in 15 sec, RetryCount = 2
Apr  3 00:53:25 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:25 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:53:30 hh40 kern.warn kernel: [  140.520000] conn status indication received
Apr  3 00:53:30 hh40 kern.warn kernel: [  140.530000] start check 
Apr  3 00:53:30 hh40 kern.warn kernel: [  140.530000] 
Apr  3 00:53:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:53:42 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:42 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:43 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:53:46 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:54:05 hh40 daemon.notice easycwmpd: start session
Apr  3 00:54:05 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 00:54:05 hh40 daemon.notice easycwmpd: external script init
Apr  3 00:54:07 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 00:54:08 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:54:08 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:54:08 hh40 daemon.notice easycwmpd: send Inform
Apr  3 00:54:13 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:54:13 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:54:18 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:54:18 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:54:38 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30035 milliseconds
Apr  3 00:54:38 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 00:54:38 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 00:54:38 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 00:54:38 hh40 daemon.notice easycwmpd: external script exit
Apr  3 00:54:38 hh40 daemon.notice easycwmpd: end session failed
Apr  3 00:54:38 hh40 daemon.notice easycwmpd: retry session in 30 sec, RetryCount = 3
Apr  3 00:54:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:54:43 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:54:45 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:54:45 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:54:47 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:54:47 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:54:52 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:54:52 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:55:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:55:00 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:55:07 hh40 daemon.err watchquagga[2674]: Forked background command [pid 4252]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 00:55:07 hh40 daemon.warn watchquagga[2674]: restart zebra process 4252 exited with non-zero status 2
Apr  3 00:55:22 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:55:22 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:55:41 hh40 daemon.notice easycwmpd: start session
Apr  3 00:55:41 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 00:55:41 hh40 daemon.notice easycwmpd: external script init
Apr  3 00:55:43 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 00:55:44 hh40 daemon.notice easycwmpd: send Inform
Apr  3 00:56:02 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:56:02 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:56:14 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30055 milliseconds
Apr  3 00:56:14 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 00:56:14 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 00:56:14 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 00:56:14 hh40 daemon.notice easycwmpd: external script exit
Apr  3 00:56:14 hh40 daemon.notice easycwmpd: end session failed
Apr  3 00:56:14 hh40 daemon.notice easycwmpd: retry session in 60 sec, RetryCount = 4
Apr  3 00:56:21 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:56:21 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:56:27 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:56:27 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:56:27 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:56:27 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:56:37 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:56:37 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:56:52 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:56:52 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:57:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:57:00 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:57:30 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:57:30 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 00:57:47 hh40 daemon.notice easycwmpd: start session
Apr  3 00:57:47 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 00:57:47 hh40 daemon.notice easycwmpd: external script init
Apr  3 00:57:49 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 00:57:49 hh40 daemon.notice easycwmpd: send Inform
Apr  3 00:58:02 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:58:02 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 00:58:19 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30032 milliseconds
Apr  3 00:58:19 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 00:58:19 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 00:58:19 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 00:58:19 hh40 daemon.notice easycwmpd: external script exit
Apr  3 00:58:19 hh40 daemon.notice easycwmpd: end session failed
Apr  3 00:58:19 hh40 daemon.notice easycwmpd: retry session in 120 sec, RetryCount = 5
Apr  3 00:58:26 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:58:26 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:59:11 hh40 daemon.err 6relayd[2224]: --
Apr  3 00:59:11 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 00:59:12 hh40 daemon.err watchquagga[2674]: Forked background command [pid 5320]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 00:59:12 hh40 daemon.warn watchquagga[2674]: restart zebra process 5320 exited with non-zero status 2
Apr  3 01:00:10 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:00:10 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:00:15 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:00:15 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:00:38 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:00:38 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:00:41 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:00:41 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:00:52 hh40 daemon.notice easycwmpd: start session
Apr  3 01:00:52 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 01:00:52 hh40 daemon.notice easycwmpd: external script init
Apr  3 01:00:54 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 01:00:55 hh40 daemon.notice easycwmpd: send Inform
Apr  3 01:01:15 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:01:15 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:01:16 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:01:16 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:01:25 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30064 milliseconds
Apr  3 01:01:25 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 01:01:25 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 01:01:25 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 01:01:25 hh40 daemon.notice easycwmpd: external script exit
Apr  3 01:01:25 hh40 daemon.notice easycwmpd: end session failed
Apr  3 01:01:25 hh40 daemon.notice easycwmpd: retry session in 240 sec, RetryCount = 6
Apr  3 01:01:32 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:01:32 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:01:39 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:01:39 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:01:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:01:46 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:01:48 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:01:48 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 01:02:18 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:02:18 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:03:10 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:03:10 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:03:24 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:03:24 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:03:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:03:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:03:43 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:03:43 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:04:10 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:04:10 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:04:32 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:04:32 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:05:19 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:05:19 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:05:29 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:05:29 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:05:34 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:05:34 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:05:40 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:05:40 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:05:51 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:05:51 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:05:58 hh40 daemon.notice easycwmpd: start session
Apr  3 01:05:58 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 01:05:58 hh40 daemon.notice easycwmpd: external script init
Apr  3 01:06:00 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 01:06:01 hh40 daemon.notice easycwmpd: send Inform
Apr  3 01:06:03 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:06:03 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:06:31 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30032 milliseconds
Apr  3 01:06:31 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 01:06:31 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 01:06:31 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 01:06:31 hh40 daemon.notice easycwmpd: external script exit
Apr  3 01:06:31 hh40 daemon.notice easycwmpd: end session failed
Apr  3 01:06:31 hh40 daemon.notice easycwmpd: retry session in 480 sec, RetryCount = 7
Apr  3 01:06:38 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:06:38 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:07:13 hh40 daemon.err watchquagga[2674]: Forked background command [pid 7285]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 01:07:13 hh40 daemon.warn watchquagga[2674]: restart zebra process 7285 exited with non-zero status 2
Apr  3 01:07:13 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:07:13 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:07:29 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:07:29 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:08:03 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:08:03 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:08:36 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:08:36 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:08:42 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:08:42 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:09:42 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:09:42 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:09:48 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:09:48 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:10:18 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:10:18 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:10:33 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:10:33 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:10:46 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:10:46 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:10:49 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:10:49 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 01:10:55 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:10:55 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:11:28 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:11:28 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:12:17 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:12:17 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:13:25 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:13:25 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:13:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:13:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:14:14 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:14:14 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:14:31 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:14:31 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:15:04 hh40 daemon.notice easycwmpd: start session
Apr  3 01:15:04 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 01:15:04 hh40 daemon.notice easycwmpd: external script init
Apr  3 01:15:04 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:15:04 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:15:06 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 01:15:07 hh40 daemon.notice easycwmpd: send Inform
Apr  3 01:15:11 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:15:11 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:15:37 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30055 milliseconds
Apr  3 01:15:37 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 01:15:37 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 01:15:37 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 01:15:37 hh40 daemon.notice easycwmpd: external script exit
Apr  3 01:15:37 hh40 daemon.notice easycwmpd: end session failed
Apr  3 01:15:37 hh40 daemon.notice easycwmpd: retry session in 960 sec, RetryCount = 8
Apr  3 01:15:50 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:15:50 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:16:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:16:00 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:16:23 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:16:23 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:16:45 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:16:45 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:17:05 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:17:05 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:17:17 hh40 daemon.err watchquagga[2674]: Forked background command [pid 9527]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 01:17:17 hh40 daemon.warn watchquagga[2674]: restart zebra process 9527 exited with non-zero status 2
Apr  3 01:17:34 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:17:34 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:18:06 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:18:06 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:18:40 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:18:40 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:18:55 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:18:55 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:19:11 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:19:11 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:19:49 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:19:49 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:20:34 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:20:34 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:20:53 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:20:53 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:21:26 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:21:26 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:22:26 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:22:26 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:22:30 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:22:30 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:22:47 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:22:47 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:23:05 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:23:05 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:23:55 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:23:55 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:24:42 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:24:42 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:25:18 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:25:18 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:25:32 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:25:32 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:25:54 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:25:54 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:26:36 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:26:36 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:26:52 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:26:52 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:27:02 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:27:02 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:27:18 hh40 daemon.err watchquagga[2674]: Forked background command [pid 11732]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 01:27:18 hh40 daemon.warn watchquagga[2674]: restart zebra process 11732 exited with non-zero status 2
Apr  3 01:27:22 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:27:22 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 01:27:26 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:27:26 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:27:34 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:27:34 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:27:52 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:27:52 hh40 daemon.err 6relayd[2224]: Received 88 Bytes from kernel%netlink
Apr  3 01:29:08 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:29:08 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:29:12 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:29:12 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:29:47 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:29:47 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:29:47 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:29:47 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:30:54 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:30:54 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:31:24 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:31:24 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:31:34 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:31:34 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:31:57 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:31:57 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:32:10 hh40 daemon.notice easycwmpd: start session
Apr  3 01:32:10 hh40 daemon.notice easycwmpd: configured acs url https://lte.cpe-mgmt.at:7024/cwmpWeb/CPEMgt
Apr  3 01:32:10 hh40 daemon.notice easycwmpd: external script init
Apr  3 01:32:11 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:32:11 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:32:12 hh40 daemon.notice easycwmpd: external: execute inform parameter 
Apr  3 01:32:13 hh40 daemon.notice easycwmpd: send Inform
Apr  3 01:32:18 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:32:18 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:32:43 hh40 daemon.notice easycwmpd: LibCurl Error: Connection timed out after 30079 milliseconds
Apr  3 01:32:43 hh40 daemon.notice easycwmpd: sending http message failed
Apr  3 01:32:43 hh40 daemon.notice easycwmpd: sending Inform failed
Apr  3 01:32:43 hh40 daemon.notice easycwmpd: external: execute apply service 
Apr  3 01:32:43 hh40 daemon.notice easycwmpd: external script exit
Apr  3 01:32:43 hh40 daemon.notice easycwmpd: end session failed
Apr  3 01:32:43 hh40 daemon.notice easycwmpd: retry session in 1920 sec, RetryCount = 9
Apr  3 01:32:54 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:32:54 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:33:56 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:33:56 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:34:13 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:34:13 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:35:03 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:35:03 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:35:40 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:35:40 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:35:56 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:35:56 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:37:19 hh40 daemon.err watchquagga[2674]: Forked background command [pid 13952]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 01:37:19 hh40 daemon.warn watchquagga[2674]: restart zebra process 13952 exited with non-zero status 2
Apr  3 01:37:28 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:37:28 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:37:48 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:37:48 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:38:21 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:38:21 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:39:23 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:39:23 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:39:49 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:39:49 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:39:58 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:39:58 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:40:34 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:40:34 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:40:57 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:40:57 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:41:12 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:41:12 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:42:31 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:42:31 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:43:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:43:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:43:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:43:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:44:11 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:44:11 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:45:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:45:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:46:59 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:46:59 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:47:20 hh40 daemon.err watchquagga[2674]: Forked background command [pid 16039]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 01:47:20 hh40 daemon.warn watchquagga[2674]: restart zebra process 16039 exited with non-zero status 2
Apr  3 01:47:37 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:47:37 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:48:18 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:48:18 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:48:53 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:48:53 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:49:49 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:49:49 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:49:51 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:49:51 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:50:58 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:50:58 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:51:23 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:51:23 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:51:49 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:51:49 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:52:44 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:52:44 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:53:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:53:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:53:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:53:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:54:04 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:54:04 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:54:44 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:54:44 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:55:35 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:55:35 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:55:38 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:55:38 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:56:22 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:56:22 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:56:44 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:56:44 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:57:10 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:57:10 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:57:21 hh40 daemon.err watchquagga[2674]: Forked background command [pid 18361]: /usr/sbin/quagga.init watchrestart zebra
Apr  3 01:57:21 hh40 daemon.warn watchquagga[2674]: restart zebra process 18361 exited with non-zero status 2
Apr  3 01:58:10 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:58:10 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:58:39 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:58:39 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:58:47 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:58:47 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:59:44 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:59:44 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:59:44 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:59:44 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 01:59:52 hh40 daemon.err 6relayd[2224]: --
Apr  3 01:59:52 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 02:00:39 hh40 daemon.err 6relayd[2224]: --
Apr  3 02:00:39 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 02:00:47 hh40 daemon.err 6relayd[2224]: --
Apr  3 02:00:47 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 02:01:00 hh40 daemon.err 6relayd[2224]: --
Apr  3 02:01:00 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
Apr  3 02:01:11 hh40 daemon.err 6relayd[2224]: --
Apr  3 02:01:11 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 02:01:21 hh40 daemon.err 6relayd[2224]: --
Apr  3 02:01:21 hh40 daemon.err 6relayd[2224]: Received 76 Bytes from kernel%netlink
Apr  3 02:01:30 hh40 daemon.err 6relayd[2224]: --
Apr  3 02:01:30 hh40 daemon.err 6relayd[2224]: Received 128 Bytes from kernel%netlink
```
