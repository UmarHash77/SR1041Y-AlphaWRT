# Installing AlphaWRT on the FiberHome SR1041Y from Arch Linux

Serial adapter at `/dev/ttyUSB0`. Commands marked **laptop** run in this folder
(`out/`) on the laptop; commands marked **router** run in the router's shell.

AlphaWRT goes into flash bank B. The stock firmware stays in bank A.

> **Do not skip step 4 (backup).** The `config` partition holds your unit's own
> MAC addresses and Wi-Fi calibration. Nobody else has a copy.

These images were built from source and checked on a build machine. They have
**not** been booted on real hardware by the builder.

## 0. Before you start

**laptop**

```bash
sudo pacman -S --needed python openssh tio
```

```bash
sha256sum -c SHA256SUMS
```

Serial port access: Arch uses the `uucp` group. Log out and in afterwards.

```bash
sudo usermod -aG uucp "$USER"
```

Wiring, header **XP1** (square pad = pin 1), adapter set to **3.3 V**:

| XP1 pin | Router signal | Adapter |
|---|---|---|
| 2 | TX | RX |
| 3 | RX | TX |
| 4 | GND | GND |

Leave the adapter's VCC pin unconnected.

The scripts in `tools/sr1041y/` default to macOS port names, so always pass
`/dev/ttyUSB0`. Only one program can use the port at a time: close `tio` before
running `ram_boot.py`.

## 1. RAM boot

**laptop**: start this first, then power-cycle the router when it tells you to.

```bash
python3 -I tools/sr1041y/ram_boot.py alphawrt-0.3.0-r37113+179-e4974473db-airoha-en7528-fiberhome_sr1041y-initramfs-kernel.bin /dev/ttyUSB0
```

The transfer is 17770044 bytes and takes roughly 30 minutes. It then
jumps to the image and shows 60 seconds of boot output. When it exits, open a
console and press Enter:

```bash
tio -b 115200 /dev/ttyUSB0
```

(`Ctrl-t q` quits `tio`.) If anything goes wrong, power-cycle: the router
returns to the stock firmware.

**A RAM boot is not strictly read-only.** This kernel can write to flash in two
places before you type anything:

- It attaches bank B (`KernelB`) read-write, so UBI may do housekeeping there.
- If the bad-block *mapping* table (BMT) is missing or corrupt, the driver
  rebuilds and saves it. Step 2 shows how to tell.

`boot` and `config` are read-only, and bank A is not attached at boot.

## 2. Check that the flash is detected

**router**

```sh
dmesg | grep -iE 'spi-nand|SPI NAND|BBT|BMT|block size|usable'
```

```sh
cat /proc/mtd
```

What you want to see:

- `Micron SPI NAND was found.` Your XTX XT26G02E reports the Micron ID
  `2C 24`. This is expected: XTX's datasheet (Rev 1.1) gives the same ID, the same
  2-plane layout and the same ECC status codes as the kernel's
  MT29F2G01ABAGD entry.
- `256 MiB, block size: 128 KiB, page size: 2048, OOB size: 128`
- `BBT & BMT found`
- These four partitions, in this order:

| mtd | size | erasesize | name |
|---|---|---|---|
| mtd0 | 00200000 | 00020000 | boot |
| mtd1 | 02800000 | 00020000 | KernelA |
| mtd2 | 02800000 | 00020000 | KernelB |
| mtd3 | 02300000 | 00020000 | config |

Then check that real data reads back correctly:

```sh
dmesg | grep -iE 'ubi|ubifs|ecc'
```

```sh
ls -l /tmp/factory/factory_conf /tmp/factory/wlan/RT30xxEEPROM_5.bin
```

UBI checks a CRC on the header of every block it attaches. Clean attaches of
`KernelB` and `config`, plus both files above, show that reads work across both
flash planes.

**Stop here, and do not write anything, if** the chip is not found, you see
`BBT not found`, `giving up`, many ECC errors, partitions that differ from the
table, or the two factory files are missing. `BMT missing or corrupted` followed
by `BMT written to block` means the driver rebuilt the table: still take the
backup, but look into it before installing.

## 3. Connect over the network

Plug the laptop into **port 2, 3 or 4**. Port 1 is the WAN port and SSH is
blocked there. Turn off Wi-Fi if your home network also uses `192.168.1.x`.
The router hands out an address by DHCP. Otherwise set one by hand, replacing
`enp0s25` with your interface from `ip link`:

```bash
sudo ip addr add 192.168.1.2/24 dev enp0s25
```

**laptop**: set up a short name for this session. The SSH host key changes on
every RAM boot, so it is not saved. There is no root password yet: press Enter
if asked.

```bash
R() { ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR root@192.168.1.1 "$@"; }
```

```bash
R 'cat /tmp/sysinfo/board_name'
```

It must print `fiberhome,sr1041y`. Run the remaining laptop commands in this
same terminal, because `R` exists only there. Use `bash` (not fish).

## 4. Full backup of mtd0 to mtd3

**laptop**: detach bank B first, so nothing changes it during the copy. This
does not erase anything.

```bash
R 'ubidetach -m 2; cat /proc/mtd'
```

Stream each partition to the laptop, and compare its checksum with one computed
on the router:

```bash
mkdir -p ../sr1041y-backup && chmod 700 ../sr1041y-backup
```

```bash
(
  cd ../sr1041y-backup || exit 1
  : > SHA256SUMS
  for p in 0:boot:2097152 1:KernelA:41943040 2:KernelB:41943040 3:config:36700160; do
    IFS=: read -r i name size <<< "$p"
    f="mtd$i-$name.bin"
    [ "$(R "cat /sys/class/mtd/mtd$i/name")" = "$name" ] || { echo "STOP: mtd$i is not $name"; exit 1; }
    R "cat /dev/mtd${i}ro" > "$f"           || { echo "STOP: reading $f failed"; exit 1; }
    [ "$(stat -c %s "$f")" = "$size" ]      || { echo "STOP: $f has the wrong size"; exit 1; }
    dev=$(R "sha256sum /dev/mtd${i}ro" | cut -d' ' -f1)
    pc=$(sha256sum "$f" | cut -d' ' -f1)
    [ -n "$dev" ] && [ "$dev" = "$pc" ]     || { echo "STOP: $f checksum mismatch"; exit 1; }
    echo "$pc  $f" | tee -a SHA256SUMS
  done
  echo "BACKUP OK"
)
```

Continue only if it ends with `BACKUP OK`. Then test the files once more and
copy the folder to a second place, such as a USB stick:

```bash
(cd ../sr1041y-backup && sha256sum -c SHA256SUMS && ls -l)
```

**Keep this backup private.** `config` contains your admin password, Wi-Fi key
and ISP details. Never upload it or commit it. (`tools/dump_mtd.sh` in the
repository does the same job but uses macOS-only options, so use the loop above.)

The backup does not include the bad-block tables at the end of the flash or the
OOB bytes. It is meant for restoring partitions through Linux, not for writing
to the chip with an external programmer.

## 5. Install into bank B

This **erases bank B** and then changes the boot flag in bank A. Nothing else in
bank A is touched.

**laptop**

```bash
python3 -I tools/sr1041y/mkflag.py check kernel.trx && echo KERNEL OK
```

`-O` is needed because the router has no SFTP server:

```bash
scp -O -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null kernel.trx root.squashfs flag-bankA.bin flag-bankB.bin tools/sr1041y/install_bank_b.sh tools/sr1041y/set_bank.sh root@192.168.1.1:/tmp/
```

Compare these checksums:

```bash
sha256sum kernel.trx root.squashfs flag-bankA.bin flag-bankB.bin
```

```bash
R 'cd /tmp && sha256sum kernel.trx root.squashfs flag-bankA.bin flag-bankB.bin'
```

**router**: use the serial console, so a dropped network link cannot interrupt
the install. Do not cut the power while it runs.

```sh
sh /tmp/install_bank_b.sh /tmp/kernel.trx /tmp/root.squashfs /tmp/flag-bankB.bin
```

The script reads the kernel and root filesystem back and compares them before it
touches the boot flag. Success ends with:

```text
== done: the bootbase will boot bank B next
```

If it prints `ERROR` instead, do not reboot yet: read the message, fix it and run
it again. While the flag still says bank A, a reboot starts the stock firmware.

```sh
reboot
```

Keep the serial console open for the first boot. Then open <http://192.168.1.1>,
**set a root password**, and check:

```sh
alphawrt-bootbank
```

It should say `running:   bank b` and `next boot: bank b`.

Later upgrades need no serial cable: use `sysupgrade` with
`alphawrt-0.3.0-r37113+179-e4974473db-airoha-en7528-fiberhome_sr1041y-squashfs-sysupgrade.bin`. Do not use that file in step 5.

## 6. Going back to stock

**AlphaWRT still works:** on the router:

```sh
alphawrt-bootbank stock
```

```sh
reboot
```

**AlphaWRT does not boot:** repeat steps 1 and 3 (RAM boot, network), then on
the **laptop**:

```bash
scp -O -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null flag-bankA.bin tools/sr1041y/set_bank.sh root@192.168.1.1:/tmp/
```

and on the **router**:

```sh
sh /tmp/set_bank.sh /tmp/flag-bankA.bin
```

It must print `next boot: bank A`. Then:

```sh
reboot
```

The bootbase switches to the other bank by itself only when a kernel's checksum
is wrong. A kernel that starts and then hangs needs the RAM boot above.

**To return to AlphaWRT afterwards:** do the same with `flag-bankB.bin`.

Going back this way leaves AlphaWRT in bank B, where stock kept its second copy.
The stock firmware runs from bank A without it. Keep `mtd2-KernelB.bin`
in case you ever want the original contents back.

## Known limits (from the project's documentation)

- PPPoE on a live Unifi line (VLAN 500) has not been tested.
- Pairing an iPhone for the first time with Personal Hotspot already on has
  reset the router. Plug it in first, then turn the hotspot on.
