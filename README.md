# Raspberry Pi 4 -- Custom Boot Splash Screen

## Overview

This guide explains how to replace the Plymouth boot splash image on a
Raspberry Pi 4 running Raspberry Pi OS Desktop with a PNG image of your
choice.

**Scope:** This changes the Plymouth splash screen. It may not change
the earliest Raspberry Pi firmware or bootloader screen.

## Requirements

-   Raspberry Pi 4 running Raspberry Pi OS Desktop.
-   A PNG image saved on the Raspberry Pi.
-   Terminal access with `sudo` privileges.

Recommended image size: match your display resolution (for example, 1280
× 800 for a 1280 × 800 display).

## 1. Select your image

Copy the chosen PNG image to the Desktop. For these instructions, the
image is named `splash.png`.

Check that it exists:

``` bash
ls -lh ~/Desktop/splash.png
file ~/Desktop/splash.png
```

If your image has a different name or location, use its actual path in
Step 5.

## 2. Install Plymouth packages

``` bash
sudo apt update
sudo apt install plymouth plymouth-themes
```

## 3. Check the Plymouth theme

List installed themes:

``` bash
ls -1 /usr/share/plymouth/themes/
```

Check the `pix` theme directory and its splash image:

``` bash
ls -la /usr/share/plymouth/themes/pix/
test -f /usr/share/plymouth/themes/pix/splash.png && echo "Splash image found" || echo "Splash image not found"
```

Continue only if `/usr/share/plymouth/themes/pix/splash.png` exists. If
it does not, identify the active theme and its image file before
proceeding; do not assume every Raspberry Pi OS version uses the `pix`
theme.

## 4. Back up the original image

Run this command once:

``` bash
sudo cp -n /usr/share/plymouth/themes/pix/splash.png /usr/share/plymouth/themes/pix/splash-original.png
```

The `-n` option prevents an existing backup from being overwritten.

## 5. Replace the splash image

For an image named `splash.png` on the Desktop:

``` bash
sudo cp ~/Desktop/splash.png /usr/share/plymouth/themes/pix/splash.png
```

For an image in Downloads:

``` bash
sudo cp ~/Downloads/splash.png /usr/share/plymouth/themes/pix/splash.png
```

For a differently named image, substitute its filename. Example:

``` bash
sudo cp ~/Desktop/my-logo.png /usr/share/plymouth/themes/pix/splash.png
```

## 6. Rebuild the boot image

Check whether the theme command is available:

``` bash
command -v plymouth-set-default-theme
```

If it is available and `pix` is the theme being used, run:

``` bash
sudo plymouth-set-default-theme --rebuild-initrd pix
```

If the command is unavailable, do not run an alternative command
blindly. Raspberry Pi OS versions use different boot and initramfs
configurations; use the instructions applicable to the installed OS
version.

## 7. Restart and test

``` bash
sudo reboot
```

Check whether the custom image appears during the Plymouth stage of
startup.

## Troubleshooting

### Image file not found

Check the image path and filename:

``` bash
ls -lh ~/Desktop/splash.png
```

Use the correct path in the copy command.

### `cp: missing destination file operand`

Enter the source and destination on one line, with a space between them:

``` bash
sudo cp ~/Desktop/splash.png /usr/share/plymouth/themes/pix/splash.png
```

Do not put a space immediately after a line-continuation backslash
(`\\`).

### `No such file or directory`

Check the spelling of the destination path. It begins with `/usr/`, not
`/use/`. Also verify that the `pix` theme directory exists.

### Custom image does not appear

-   Verify that `pix` is the active Plymouth theme.
-   Verify that the theme actually uses `splash.png`.
-   Confirm that the boot image was rebuilt using the method supported
    by your OS version.
-   Remember that Plymouth does not control every early firmware or
    bootloader screen.

## Restore the original splash image

To restore the backup:

``` bash
sudo cp /usr/share/plymouth/themes/pix/splash-original.png /usr/share/plymouth/themes/pix/splash.png
```

Rebuild the boot image using the supported method for your OS version,
then restart:

``` bash
sudo reboot
```

## System information for troubleshooting

If the instructions do not match your installation, collect:

``` bash
cat /etc/os-release
uname -a
ls -1 /usr/share/plymouth/themes/
command -v plymouth-set-default-theme
command -v update-initramfs
```
