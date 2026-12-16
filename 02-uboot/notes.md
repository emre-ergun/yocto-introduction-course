# Artifacts from the Build Steps and Answer for the Questions

## Part 1 - Build the Binaries

### Task 1.1 - Clone the source

U-Boot cloned from the source with the command below:

```bash
❯ git clone --depth=1 --branch v2026.07 https://github.com/u-boot/u-boot.git
Cloning into 'u-boot'...
```

**Question**
What is the trade-off between a full clone and a shallow, single-branch clone? When would each matter?

**Answer**
A shallow, single-branch clone downloads only the snapshot for a specific release tag, sacrificing commit history and other branches in exchange for fast download speeds and minimal disk space for making it ideal for automated CI builds, limited storage, or simply compiling a known stable version. In contrast, a full clone takes longer and uses significantly more storage, but gives you the entire project history and all branches, which matters when you are actively developing patches, porting a new board, or switching between different releases.

### Task 1.2 - Identify your board

When I check the document which is placed at `doc/board/broadcom/raspberrypi.rs` I can see the board `Raspberry Pi 4b` is under the `rpi_arm64_defconfig` configuration. Because our board architecture has 64-bit Arm architecture.

### Task 1.3 - Install the toolchain

From the Bootlin toolchain sources I have already downloaded toolchain for 64-bit Arm arhchitecture in the directory `$HOME/projects/embedded-linux-workspace/aarch64--glibc--stable-2024.05-1/bin`

It will be exported before building the U-Boot.

### Task 1.4 - Configure the build

The build configured as it follows:

```bash
❯ make O=build rpi_arm64_defconfig
  HOSTCC  scripts/basic/fixdep
  GEN     Makefile
  HOSTCC  scripts/kconfig/conf.o
  YACC    scripts/kconfig/zconf.tab.[ch]
  LEX     scripts/kconfig/zconf.lex.c
  HOSTCC  scripts/kconfig/zconf.tab.o
  HOSTLD  scripts/kconfig/conf
#
# configuration written to .config
#
```

### Task 1.5 - Point the build at your cross-compiler

Build system informed with toolchain and architecture as it follow:

```bash
❯ export PATH=$HOME/projects/embedded-linux-workspace/aarch64--glibc--stable-2024.05-1/bin:$PATH
❯ export CROSS_COMPILE=aarch64-linux-
❯ export ARCH=arm64
```

### Task 1.6 - Build, then collect the outputs

```bash
❯ cd build/
❯ make -j$(nproc)
  GEN     Makefile
scripts/kconfig/conf  --syncconfig Kconfig
  UPD     include/config.h
  CFG     u-boot.cfg
  .
  .
  .
  .
  LD      u-boot
  OBJCOPY u-boot.srec
  OBJCOPY u-boot-nodtb.bin
  SYM     u-boot.sym
  RELOC   u-boot-nodtb.bin
  COPY    u-boot.bin
  DTC     arch/arm/dts/bcm2835-rpi-a.dtb
  DTC     arch/arm/dts/bcm2835-rpi-a-plus.dtb
  DTC     arch/arm/dts/bcm2835-rpi-b.dtb
  DTC     arch/arm/dts/bcm2835-rpi-b-plus.dtb
  DTC     arch/arm/dts/bcm2835-rpi-b-rev2.dtb
  DTC     arch/arm/dts/bcm2835-rpi-cm1-io1.dtb
  DTC     arch/arm/dts/bcm2835-rpi-zero.dtb
  DTC     arch/arm/dts/bcm2835-rpi-zero-w.dtb
  DTC     arch/arm/dts/bcm2836-rpi-2-b.dtb
  DTC     arch/arm/dts/bcm2837-rpi-3-a-plus.dtb
  DTC     arch/arm/dts/bcm2837-rpi-3-b.dtb
  DTC     arch/arm/dts/bcm2837-rpi-3-b-plus.dtb
  DTC     arch/arm/dts/bcm2837-rpi-cm3-io3.dtb
  DTC     arch/arm/dts/bcm2711-rpi-4-b.dtb
  COPY    dts/dt.dtb
  COPY    u-boot.dtb
  OFCHK   .config
```

The necessary files `u-boot.bin` and `bcm2711-rpi-4-b.dtb` copied into the new `boot` folder.

```bash
❯ cd boot/
❯ cp ../u-boot/build/u-boot.bin ./u-boot.bin
❯ cp ../u-boot/build/arch/arm/dts/bcm2711-rpi-4-b.dtb ./bcm2711-rpi-4-b.dtb
❯ ll
.rw-rw-r--  41k home 16 Dec 16:18  bcm2711-rpi-4-b.dtb
.rw-rw-r-- 938k home 16 Dec 16:17  u-boot.bin

```

**Question**
The DTB filename encodes your model. For Rpi 4 it's `bcm2711-rpi-4-b.dtb`. What is the pattern, and what would the file be called for a Raspberry Pi 2 Model B?

**Answer**
The naming pattern is `<soc>-rpi-<generation>-<model>.dtb`, all lowercase, separated by hyphens. For a Raspberry Pi 2 Model B, the file is `bcm2836-rpi-2-b.dtb` for the original BCM2836 version, or `bcm2837-rpi-2-b.dtb` for the later v1.2 revision.

## Part 2 - Prepare Binaries and Flash the SD Card

### Task 2.1 - Fetch the firmware blobs

The proprietary firmware required for the Raspberry Pi in order to boot cloned from the source as a shallow copy.

```bash
❯ git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
Cloning into 'firmware'...
```

### Task 2.2 - Copy the right blobs

All necessary files from the `firmware/boot` folder copied into `boot` folder:

```bash
❯ cp ../firmware/boot/start4.elf ./start4.elf
❯ cp ../firmware/boot/fixup4.dat ./fixup4.dat
❯ cp ../firmware/boot/bcm2711-rpi-4-b.dtb ./bcm2711-rpi-4-b.dtb
❯ cp ../firmware/boot/overlays/disable-bt.dtbo disable-bt.dtbo
❯ ll
.rw-rw-r--  56k home 16 Dec 16:33  bcm2711-rpi-4-b.dtb
.rw-rw-r-- 1.1k home 16 Dec 16:35  disable-bt.dtbo
.rw-rw-r-- 5.4k home 16 Dec 16:32  fixup4.dat
.rw-rw-r-- 2.2M home 16 Dec 16:32  start4.elf
.rw-rw-r-- 938k home 16 Dec 16:17  u-boot.bin
```

**Question**
Which of these does the Rpi 4 need, and which does it skip? Why is the `start*.elf` filename different across models?

**Answer**
Rpi 4 needs `start4.elf`, `fixup4.dat`, and `overlays/disable-bt.dtbo`, and skips `bootcode.bin` and standard `start.elf/fixup.dat`. On the Raspberry Pi 4, the first-stage bootloader lives on an onboard SPI EEPROM instead of the SD card.

The BCM2711 SoC on the Pi 4 uses a completely redesigned memory map and GPU architecture compared to older Broadcom chips (BCM283x), so it requires its own dedicated 4-suffixed firmware and fixup pair (`start4.elf / fixup4.dat`) rather than the legacy `start.elf / fixup.dat` used by Pi 0–3.

### Task 2.3 - Write a minimal `config.txt`

`congig.txt` created in the `boot` folder as it follow:

```bash
❯ cat > config.txt << 'EOF'
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
EOF

❯ ll
.rw-rw-r--  56k home 16 Dec 16:33  bcm2711-rpi-4-b.dtb
.rw-rw-r--   65 home 16 Dec 16:45  config.txt
.rw-rw-r-- 1.1k home 16 Dec 16:35  disable-bt.dtbo
.rw-rw-r-- 5.4k home 16 Dec 16:32  fixup4.dat
.rw-rw-r-- 2.2M home 16 Dec 16:32  start4.elf
.rw-rw-r-- 938k home 16 Dec 16:17  u-boot.bin
```

### Task 2.4 - Find and format the SD Card

Because I don't have SD card and physical Rpi4 board, I will create `sdcard.img` and practice on it for this task.

```bash
❯ truncate -s 64M sdcard.img
❯ LOOPDEV=$(sudo losetup --find --show --partscan sdcard.img)
❯ echo "Mapped sdcard.img to ${LOOPDEV}"
Mapped sdcard.img to /dev/loop1
❯ sudo parted "${LOOPDEV}" --script mklabel msdos mkpart primary fat32 1MiB 100%
❯ sudo mkfs.vfat -F 32 "${LOOPDEV}p1"
mkfs.fat 4.2 (2021-01-31)
❯ sudo losetup -d "${LOOPDEV}"
❯ sudo mkdir -p /mnt/boot
❯ sudo mount "${LOOPDEV}p1" /mnt/boot
```

### Task 2.5 - Copy the boot files and flash

After mounting the partition, all necessary files copied into the sd card.

```bash
❯ cd boot/
❯ sudo cp start4.elf fixup4.dat bcm2711-rpi-4-b.dtb u-boot.bin config.txt /mnt/boot/
❯ sudo mkdir -p /mnt/boot/overlays
❯ sudo cp disable-bt.dtbo /mnt/boot/overlays/
❯ sync
❯ ll /mnt/boot/
.rwxr-xr-x  56k root 16 Dec 16:59  bcm2711-rpi-4-b.dtb
.rwxr-xr-x   65 root 16 Dec 16:59  config.txt
.rwxr-xr-x 5.4k root 16 Dec 16:59  fixup4.dat
drwxr-xr-x    - root 16 Dec 17:00  overlays
.rwxr-xr-x 2.2M root 16 Dec 16:59  start4.elf
.rwxr-xr-x 938k root 16 Dec 16:59  u-boot.bin
❯ sudo umount /mnt/boot
```

### Task 2.6 - Boot the board

I will use Qemu with the with `-M raspi4b` argument to land at U-Boot promt.

```bash
❯ cd build/
❯ qemu-system-aarch64 -M raspi4b -kernel u-boot.bin -dtb arch/arm/dts/bcm2711-rpi-4-b.dtb -display none -serial null -serial mon:stdio
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-pcie has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-rng200 has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-thermal has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-genet-v5 has been disabled!


U-Boot 2026.07 (Dec 16 2026 - 16:12:47 +0300)

DRAM:  960 MiB
RPI 4 Model B (0xb03115)
Core:  174 devices, 15 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   No ethernet found.

starting USB...
USB DWC2
Bus usb@7e980000: 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
U-Boot>
```

Successfully we landed to `U-Boot>` terminal.
