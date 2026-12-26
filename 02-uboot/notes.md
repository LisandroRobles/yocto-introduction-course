1. Download u-boot:

```bash
git clone --depth 1 --branch v2026.10 https://source.denx.de/u-boot/u-boot.git
```

The `u-boot` must be cloned in the same directory where this repository is located:

```bash
u-boot/
yocto-introduction-course/
├── 02-uboot
├── README.md
└── task.md
```

The `docs/build/gcc.rst` says to install `aarch64-linux-gnu` which is already installed in the docker container.

2. Execute docker

```bash
cd 02-uboot/
docker compose up -d
docker compose exec work-dev bash
```

3. From inside the container

```bash
make O=build rpi_arm64_defconfig
cd build/
make -j$(nproc)
```

`rpi_arm64_defconfig` is explicitly designed to use the device tree provided by raspberry pi firmware at runtime

Since I already had Raspberry Pi OS already installed on RPi5 I checkedd it through:

```bash
ls -lh /boot/firmware/bcm2712*.dtb
```


Collected `u-boot.bin`, not `dtb` since u-boot seems to don´t support dtb compilation for RPi5. Will collect it from firmware

4. To get firmware blobs:

```bash
git clone --depth 1 --branch master https://github.com/raspberrypi/firmware.git

```

Collected:

- `bcm2712-rpi-5-b.dtb`
- `disable-bt-pi5.dtbo`: Disable bt for RPi 5

I did not collected `start*.elf` and `fixup*.dat` files since that Raspberry Pi version changed it's boot
architecture with the BCM2712. As the documentation states:

```bash
The Raspberry Pi 5 does not use elf files. The firmware is self-contained within the bootloader EEPROM.
```


Due to this, `bootcode.bin` (since RPi4), `start5.elf` are not necessary since they are integrated into EEPROM. `fixup5.dat`
doesn´t exists since it is no longer necessary.

Created `config.txt` with this parameters:

```bash
cat > config.txt << 'EOF'
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
EOF
```

5. Prepare SD card

- Connect SD card

```bash
dmesg -w
```

- My notebook seem to be using a native mmc controller so I got it on `/dev/mmcblk0`

```bash
[  527.212650] mmc0: new UHS-I speed SDR104 SDXC card at address d555
[  527.238617] mmcblk0: mmc0:d555 SM128 119 GiB
[  527.240247]  mmcblk0: p1 p2
```


```bash
lsblk -f /dev/mmcblk0
```

The partitions are:

```bash
lsblk -f /dev/mmcblk0
NAME        FSTYPE FSVER LABEL  UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
mmcblk0                                                                             
├─mmcblk0p1 vfat   FAT32 bootfs 64E8-10AF                             416,6M    17% /media/lisandro/bootfs
└─mmcblk0p2 ext4   1.0   rootfs e159c6ca-30f1-4f7e-abd3-10daf44fb6c1    106G     5% /media/lisandro/rootfs
 
```

- Format SD Card

```bash

 sudo parted /dev/mmcblk0 --script mklabel msdos mkpart primary fat32 1MiB 100%
 sudo mkfs.vfat -F 32 /dev/mmcblk0p1
```

- Copy binaries:

```bash
 sudo mkdir -p /mnt/boot
 sudo mount /dev/mmcblk0p1 /mnt/boot
 sudo cp uboot/bcm2712-rpi-5-b.dtb uboot/u-boot.bin uboot/config.txt /mnt/boot
 cp ../firmware/boot/overlays/disable-bt-pi5.dtbo uboot/
 sudo mkdir /mnt/boot/overlays
 sudo cp uboot/disable-bt-pi5.dtbo /mnt/boot/overlays
 sync
 sudo umount /mnt/boot
```

- Connect to UART: 

```bash
[ 3188.810417] usb 3-2: new full-speed USB device number 6 using xhci_hcd
[ 3188.966471] usb 3-2: New USB device found, idVendor=2e8a, idProduct=000c, bcdDevice= 1.01
[ 3188.966489] usb 3-2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 3188.966496] usb 3-2: Product: Debug Probe (CMSIS-DAP)
[ 3188.966503] usb 3-2: Manufacturer: Raspberry Pi
[ 3188.966509] usb 3-2: SerialNumber: E664A836A3257B37
[ 3189.556294] cdc_acm 3-2:1.1: ttyACM0: USB ACM device
[ 3189.556321] usbcore: registered new interface driver cdc_acm
[ 3189.556323] cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters

```

I'm using raspberry Pi debug probe, it seems to have an issue where USB suspends after 2 seconds of innactivity. Due to this, I was not
able to see the first u-boot logs:

```bash
cat /sys/module/usbcore/parameters/autosuspend
```

That means the default USB auto-suspend delay is two seconds. Individual devices can have different power management settings.

```bash
PROBE=$(realpath -e /sys/class/tty/ttyACM0/device/..)

<BS>cat "$PROBE/product"
cat "$PROBE/power/control"
cat "$PROBE/power/runtime_status"
cat "$PROBE/power/autosuspend_delay_ms"
```

`control` in `auto` and `runtime_status` `suspended` probe the USB is suspended.

To temporally disable runtime auto-suspend for that USB device:

```bash
echo on | sudo tee "$PROBE/power/control"
```

U-boot logs:

```bash
sudo tio /dev/ttyACM0 
[18:17:04.771] tio v2.7
[18:17:04.771] Press ctrl-t q to quit
[18:17:04.772] Connected

  1.19 RPi: BOOTSYS release VERSION:8f766213 DATE: 2026/12/02 TIME: 07:14:07
  1.20 MFG_VER: 3
  1.20 BOOTMODE: 0x06 partition 0 build-ts BUILD_TIMESTAMP=1796195647 serial ec01e80c boardrev d04171 stc 1205501
  1.21 AON_RESET: 00000000 PM_RSTS 00001000
  1.21 POWER_OFF_ON_HALT: 0 WAIT_FOR_POWER_BUTTON 0 power-on-reset 1
  1.22 EEPROM ID 0xef4015
  1.22 SFDP v1.5 Param v1.5 Capacity 2048KB
  1.23 RP1_BOOT chip ID: 0x20001927
  1.24 PCIEx1: PWR 0 DET_WAKE 1
  1.24 part 00000000 reset_info 00000000
  1.24 PMIC power-on reset-event 00000000 rtc 00000001 alarm 00000000 enabled 0
  1.25 uSD voltage 3.3V
  1.25 SDRAM_CONFIG: 14 board-rev 00000001
  1.25 Initialising SDRAM rank 2 total-size: 64Gbit part: 0 (0x14 0x14) odt: 0
  1.26 memsys_init: 0 64Gbit MCB 0x80015ff0: 7920
  1.27 DDR 4267 Mbps dual-rank:1 byte-mode:0 size-gbit:64 part-config:0 odt:0 lpddr4x:1
  1.95 RP1 FW: load 0
  1.97 RP1_BOOT chip ID: 0x20001927
  3.12 RP1 FW: load 1
  3.38 SDC start - success
  3.60 OTP boardrev d04171 bootrom a a
  3.60 Customer key hash 0000000000000000000000000000000000000000000000000000000000000000
  3.61 VC-JTAG unlocked
  3.63 RP1_BOOT chip ID: 0x20001927

  4.39 AB: P:N C:1
  4.42 PCI2 init
  4.42 PCI2 reset
  4.44 PCI2 inbound window 3b000000 8192KB
  4.47 PCIe scan 00001de4:00000001
  4.47 RP1_CHIP_INFO 20001927

  4.47 RPi: BOOTLOADER release VERSION:8f766213 DATE: 2026/12/02 TIME: 07:14:07
  4.48 MFG_VER: 3
  4.48 BOOTMODE: 0x06 partition 0 build-ts BUILD_TIMESTAMP=1796195647 serial ec01e80c boardrev d04171 stc 4486378
  4.49 EEPROM ID 0xef4015
  4.49 SFDP v1.5 Param v1.5 Capacity 2048KB
  4.50 PCIEx1: PWR 1 DET_WAKE 1
  4.50  state 03
  4.51 usb_pd_init status 3
  4.51 USB_PD CONFIG 0 41
  4.51 XHCI-STOP
  4.51 xHC0 ver: 272 HCS: 03000440 140000f1 07ff000a HCC: 0240fe6d
  4.52 USBSTS 1
  4.52 xHC0 ver: 272 HCS: 03000440 140000f1 07ff000a HCC: 0240fe6d
  4.53 xHC0 ports 3 slots 31 intrs 4
  4.54 XHCI-STOP
  4.54 xHC1 ver: 272 HCS: 03000440 140000f1 07ff000a HCC: 0240fe6d
  4.55 USBSTS 1
  4.55 xHC1 ver: 272 HCS: 03000440 140000f1 07ff000a HCC: 0240fe6d
  4.56 xHC1 ports 3 slots 31 intrs 4
  4.57 USB-PD: src-cap PDO object1 0x0a0191f4
  4.57 Current 5000 mA
  4.57 Voltage 5000 mV
  4.57 USB-PD: src-cap PDO object2 0x0002d12c
  4.58 Current 3000 mA
  4.58 Voltage 9000 mV
  4.58 USB-PD: src-cap PDO object3 0x0003c0e1
  4.59 Current 2250 mA
  4.59 Voltage 12000 mV
  4.59 USB-PD: src-cap PDO object4 0x0004b0b4
  4.59 Current 1800 mA
  4.60 Voltage 15000 mV
  4.64 SD_OC: 0
  4.64 Boot mode: SD (01) order f46
  5.15 SD HOST: 200000000 CTL0: 0x00800000 BUS: 400000 Hz actual: 390625 HZ div: 512 (256) status: 0x1fff0000 delay: 276
  5.17 SD HOST: 200000000 CTL0: 0x00800f00 BUS: 400000 Hz actual: 390625 HZ div: 512 (256) status: 0x1fff0000 delay: 276
  5.48 OCR c0ff8000 [479]
CID: 00035344534d313238875f413c2401aa
CSD: 400e0032db790003b9ab7f800a404000
  5.49 SD: bus-width: 4 spec: 2 SCR: 0x0205848f 0x00000000
  5.50 SD HOST: 200000000 CTL0: 0x00800f04 BUS: 50000000 Hz actual: 50000000 HZ div: 4 (2) status: 0x1fff0000 delay: 2
  5.51 MBR: 0x00000800,249997312 type: 0x0c
  5.51 MBR: 0x00000000,       0 type: 0x00
  5.51 MBR: 0x00000000,       0 type: 0x00
  5.52 MBR: 0x00000000,       0 type: 0x00
  5.52 Trying partition: 0
  5.52 type: 32 lba: 2048 'mkfs.fat' ' NO NAME    ' clusters 3905253 (64)
  5.53 rsc 64 fat-sectors 30528 root dir cluster 2 sectors 0 entries 0
  5.54 FAT32 clusters 3905253
  5.54 [sdcard] autoboot.txt not found
  5.54 Select partition rsts 0 C(boot_partition) 0 EEPROM config 0 result 1
  5.55 Trying partition: 1
  5.55 type: 32 lba: 2048 'mkfs.fat' ' NO NAME    ' clusters 3905253 (64)
  5.56 rsc 64 fat-sectors 30528 root dir cluster 2 sectors 0 entries 0
  5.57 FAT32 clusters 3905253
  5.57 Read config.txt bytes       65 hnd 0x23
  5.57 [sdcard] pieeprom.upd not found
  5.58 usb_max_current_enable default 0 max-current 5000
  5.59 Read bcm2712-rpi-5-b.dtb bytes    79532 hnd 0x3
  5.59 dt-match: compatible: raspberrypi,5-model-b match: brcm,bcm2712
  5.60 dt-match: compatible: brcm,bcm2712 match: brcm,bcm2712
  5.61 MESS:00:00:05.616670:0: *** Restart logging
  5.62 Read /config.txt bytes       65 hnd 0x23
  5.62 MESS:00:00:05.622728:0: board: boardrev d04171 otp d04171
  5.63 Read /config.txt bytes       65 hnd 0x23
  5.63 MESS:00:00:05.636119:0: Initial voltage 800000 temp 48271
  5.83 MESS:00:00:05.836449:0: avs_2712: AVS pred 8480 848000 temp 49370
  5.84 MESS:00:00:05.840037:0: vpred 848 mV +0
  5.84 MESS:00:00:05.844210:0: over-voltage idle: 0 avs: 88000 delta: 0 (0x00000000)
  5.85 MESS:00:00:05.854773:0: FB framebuffer_swap 1
  5.87 MESS:00:00:05.871222:0: Select resolution HDMI0/2 hotplug 0 max_mode 2
  5.87 MESS:00:00:05.875239:0: Select resolution HDMI1/2 hotplug 0 max_mode 2
  5.88 MESS:00:00:05.882305:0: dtb_file 'bcm2712-rpi-5-b.dtb'
  5.88 Loading 'bcm2712-rpi-5-b.dtb' to 0x00000000 offset 0x100
  5.90 Read bcm2712-rpi-5-b.dtb bytes    79532 hnd 0x3
  5.91 [sdcard] /overlays/overlay_map.dtb not found
  5.92  /overlays/overlay_map.dtb 
  5.92 [sdcard] /overlays/bcm2712d0.dtbo not found
  5.92  /overlays/bcm2712d0.dtbo 
  5.96 Read /config.txt bytes       65 hnd 0x23
  5.96 [sdcard] /overlays/disable-bt.dtbo not found

  6.00 [sdcard] /cmdline.txt not found
  6.00  /cmdline.txt 
  6.00 MESS:00:00:06.005688:0: Failed to open command line file 'cmdline.txt'
  6.11 MESS:00:00:06.113319:0: RPM 200, max RPM 204
  6.14 BMD "armstub8-2712.bin" not found
  6.14 fs_open: 'armstub8-2712.bin' 
  6.14 Loading 'u-boot.bin' to 0x00000000 offset 0x200000
  6.20 Read u-boot.bin bytes   939192 hnd 0x6
  6.20 MESS:00:00:06.203561:0: Kernel relocated to 0x80000
  6.20 MESS:00:00:06.208310:0: Device tree loaded to 0x2efec200 (size 0x13d92)
  6.21 PCI1 reset
  6.22 PCI2 reset
  6.23 set_reboot_order 0
  6.23 set_reboot_arg1 0
  6.23 USB-OTG disconnect
  6.27 MESS:00:00:06.278848:0: Watchdog stopped
  6.28 MESS:00:00:06.280262:0: Starting OS 6280 ms
  6.28 arm_local_timer: 00000000:00000000 aon_local_timer: 00000000:0000001e elapsed: 00000000:00000000
  6.29 arm_local_timer: 00000000:00000000 aon_local_timer: 00000000:0003c142 elapsed: 00000000:0003c124

NOTICE:  BL31: v2.6(release):v2.6-243-ge4d6694234-dirty
NOTICE:  BL31: Built : 15:34:41, Sep 28 2026


U-Boot 2026.10 (Dec 19 2026 - 19:12:19 +0000)

DRAM:  8 GiB
RPI 5 Model B (0xd04171)
Core:  31 devices, 13 uclasses, devicetree: board
MMC:   mmc@fff000: 0, mmc@1100000: 1
Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   No ethernet found.

PCIe BRCM: link down
PCIe BRCM: link up, 5.0 Gbps x4 (!SSC)
starting USB...
No USB controllers found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
U-Boot> <INTERRUPT>

```





