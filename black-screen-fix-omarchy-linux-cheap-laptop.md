# Black Screen Fix for Cheap/OEM Laptops on Linux

If you have a white-label laptop (Axioo, Advan, Zyrex, Maxtron, etc.) with an **INSYDE BIOS** and your screen goes black during Linux boot — brightness keys don't work, or you get a black screen after the bootloader — this guide is for you.

## The symptom

- Laptop boots, you hear sounds, maybe see a faint image on the screen
- Screen is black but laptop is clearly running (fans spinning, caps lock toggles)
- Without boot parameters: **black screen**
- With partial parameters: backlight works but brightness keys don't

## What causes this

Your laptop's BIOS firmware was written by **INSYDE Corp.** — they provide cheap UEFI firmware for OEM laptops. The ACPI tables (which tell Linux how to talk to your hardware) have two problems:

1. **ACPI _OSI checks** — The firmware only initializes the display (panel power, backlight PWM) when it thinks it's talking to Windows 2020. For any other OS, it skips or breaks initialization.

2. **Broken ACPI video backlight** — The firmware exposes fake backlight controls that don't physically control your panel.

3. **Buggy Video BIOS Table (VBT)** — The panel timing data in the firmware is inaccurate.

## The fix: 3 kernel parameters

Add these to your bootloader's kernel command line:

```
acpi_osi=! acpi_osi="Windows 2020" acpi_backlight=native
```

### What each parameter does

| Parameter | Function |
|-----------|----------|
| `acpi_osi=!` | Clears all Windows version strings from ACPI (reset to neutral) |
| `acpi_osi="Windows 2020"` | Tells firmware "I'm Windows 10/11 2020" — enables display init code path |
| `acpi_backlight=native` | Ignores ACPI backlight, uses raw GPU PWM control (works every time) |

## Where to add them

### GRUB
Edit `/etc/default/grub`:
```
GRUB_CMDLINE_LINUX_DEFAULT="acpi_osi=! acpi_osi=\"Windows 2020\" acpi_backlight=native quiet splash"
```
Then run:
```
sudo update-grub
```

### systemd-boot
Edit `/boot/loader/entries/<your-entry>.conf`:
```
options acpi_osi=! acpi_osi="Windows 2020" acpi_backlight=native root=...
```

### Limine
Edit `/boot/limine.conf`:
```
cmdline: acpi_osi=! acpi_osi="Windows 2020" acpi_backlight=native root=...
```

### EFISTUB / dracut
```
acpi_osi=! acpi_osi="Windows 2020" acpi_backlight=native
```

## How to verify it's working

After booting, check:
```bash
# Should show intel_backlight (NOT acpi_video0)
ls /sys/class/backlight/

# Should NOT show "Skipping intel_backlight registration"
dmesg | grep -i backlight

# Brightness should be controllable
echo 5000 | sudo tee /sys/class/backlight/intel_backlight/brightness
```

## Check your BIOS version

```bash
cat /sys/class/dmi/id/bios_vendor
cat /sys/class/dmi/id/bios_version
cat /sys/class/dmi/id/bios_date
cat /sys/class/dmi/id/product_name
```

## Can I fix it permanently?

**Option A: BIOS update** (best, if available)
- Check your laptop brand's driver/support website
- For Axioo: https://driver.axiooworld.com/ (select PONGO series, enter serial number)
- Be extremely careful — failed BIOS update can brick the laptop

**Option B: DSDT override** (advanced)
- Disassemble DSDT with `iasl -d dsdt.dat`
- Find `_OSI("Windows 2020")` blocks, patch them to always execute
- Recompile and load via initrd override
- Must be redone after kernel/initrd updates
- Often not worth the effort for INSYDE BIOS — they use a templated mess

**Option C: Just use the parameters** (recommended)
- They work reliably with zero side effects
- Configured once, survive kernel updates
- Used by thousands of Linux users on cheap laptops

## Which laptops need this

Any laptop with:
- INSYDE Corp. BIOS
- Intel 11th-14th gen + NVIDIA dGPU (common in white-label gaming laptops)
- Brands: Axioo (Pongo series), Advan, Zyrex, Maxtron, and many Indonesian/Indian OEM laptops

Check with:
```bash
cat /sys/class/dmi/id/bios_vendor
# If it says "INSYDE Corp.", you likely need these parameters
```

## Credits

Written for the Linux community. This is not a distro bug — it's a firmware bug in cheap OEM laptops that only ship with Windows in mind.
