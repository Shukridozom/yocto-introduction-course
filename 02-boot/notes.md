## 🛠️ Part 1 — Build the Binaries
**Task 1.1 — Clone the source.**

```bash
git clone --depth=1 --branch v2024.10 https://source.denx.de/u-boot/u-boot.git

```
- *Question:* what is the trade-off between a full clone and a shallow,
  single-branch clone? When would each matter?

    The full clone donwloads the full commit history (all commits, branches and commits), however the download size is bigger and it is slower (specially for big-size projects)

    The shallow, single-branch clone downloads the latest commits (the latest n commit passed to --depth), so the download size is smaller and it is faster, however it doesn't download the full repository (branches, commits and tags)

    Usually, if you're developing the project, you clone the full repository, instead if you're using that project to build/use it locally, you download only the release (commit/tag) you need rather than the full reposiroty


    **Note:** You don't want to clone a branch (for example, main or master) because branches change the commits they point to—every new commit moves the branch forward so it no longer points to the previous commit hash. Instead, you want to download a fixed-commit release (for example, a commit pointed to by a fixed tag).

---
**Task 1.2 — Identify your board.**
- Write down your board's **architecture** (32-bit vs 64-bit).

    64-bit

- Write down the **`defconfig` name** for your model.

    rpi_arm64_defconfig

---
**Task 1.3 — Install the toolchain.**

ARM64

---

**Task 1.4 — Configure the build.**


`make O=build rpi_arm64_defconfig`

---

**Task 1.5 — Point the build at your cross-compiler.**
Before building, tell the build system which toolchain and architecture to use.

```bash
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64

make -j$(nproc)
```

---

**Task 1.6 — Build, then collect the outputs.**

- *Question:* the DTB filename encodes your model. For Rpi 4 it's
  `bcm2711-rpi-4-b.dtb`. What is the pattern, and what would the file be called
  for a Raspberry Pi 2 Model B?

    The pattern: `bcm<soc>-rpi-<variant-number>[-<model>].dtb`

    For Raspberry Pi 2 Model B, it would be either `bcm2709-rpi-2-b.dtb` or `bcm2710-rpi-2-b.dtb` (basedo n the board's revision)

---
---

## 💾 Part 2 — Prepare Binaries and Flash the SD Card

To make the SD card bootable, some required files live **outside** U-Boot — they
come from the Raspberry Pi firmware. Understanding *why* is part of the exercise.

**Task 2.1 — Fetch the firmware blobs.**

```bash
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```
---

**Task 2.2 — Copy the right blobs.**

- *Question:* which of these does the Rpi 4 need, and which does it skip? Why is
  the `start*.elf` filename different across models?

    - `start4.elf` & `fixup4.dat` are needed to boot Rpi-4 and load `u-boot.bin`
    - `overlays/disable-bt.dtbo` is needed to disable bluetooth chip, so we can get the logs from these pins over UART
    - `bootcode.bin` is not needed by Rpi-4, starting with the BCM2711 (Pi 4), the second-stage GPU bootloader is stored inside an onboard SPI EEPROM on the board itself, so it no longer loads bootcode.bin from the SD card, however, it is needed for previous variant-number boards (Rpi1/2/3)

    - `boot/start4.elf` and `boot/fixup4.dat` are used wtih Rpi-4, `start.elf` and `fixup.dat` are used with older board versions

---

**Task 2.3 — Write a minimal `config.txt`.**

```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

---

**Task 2.4 — Find and format the SD card.**
```bash
sudo dmesg

sudo umount /dev/sdX1
sudo parted /dev/sdX --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sdX1
```

**Task 2.5 — Copy the boot files and flash.**
```bash
sudo mkdir -p /mnt/boot
sudo mount /dev/sdX1 /mnt/boot
sudo cp start4.elf fixup4.dat bcm2711-rpi-4-b.dtb u-boot.bin config.txt /mnt/boot/
sudo mkdir /mnt/boot/overlays
sudo cp disable-bt.dtbo /mnt/boot/overlays
sync
sudo umount /mnt/boot
```
---

**Task 2.6 — Boot the board.**

Serial output

```text


U-Boot 2026.07 (Dec 18 2026 - 19:48:45 +0400)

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
[?25h
starting USB...
USB DWC2
Bus usb@7e980000: 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
[2K
Hit any key to stop autoboot: 2[2K
Hit any key to stop autoboot: 1[2K
Hit any key to stop autoboot: 0
7[r[999;999H[6n8Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Cannot persist EFI variables without system partition
Missing RNG device for EFI_RNG_PROTOCOL
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
U-Boot> 
```



