# Support / Questions

I'd ask the folks on the App4Flip forum: [Alcatel TCL Flip 2 (T408DL)](https://forums.apps4flip.com/d/596-alcatel-tcl-flip-2-t408dl). I've mostly quit this already, for now.

# Root / Enable APK installation

## Credits
- Finding APK unlock: Apps4Flip-Admin ([forum post](https://forums.apps4flip.com/d/596-alcatel-tcl-flip-2-t408dl/84))
- boot.img with Magisk: Biden2020prez & EnriqueMcquade
- Fastboot method & using Magisk's overlay.d: darth
- First to put it all together: me

## Install / files
This is only slightly modified to allow APK installs. an init.rc is injected that runs `resetprop -n ro.vendor.tct.endurance true`

- Download neutron.img and autobooter.exe from latest release [flip2 releases](https://github.com/neutronscott/flip2/releases)
- If you don't have adb/fastboot it's part of a big [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) or try [minimal adb and fastboot](https://xdaforums.com/t/tool-minimal-adb-and-fastboot-2-9-18.2317790/)
- Download and install [mtkdrivers.exe](https://scottn.us/downloads/mtkdrivers.exe) (wow direct download no ads)
- Launch autobooter.exe (the bat file reboots into recovery) to enter fastboot mode
- Plug in powered off phone
- `fastboot flashing unlock`
- `fastboot flash boot neutron.img`
- `fastboot reboot`
- Dial `*#*#217703#*#*` to bring up list of apps
- Launch Magisk (stub downloader) and allow download full version.
- Launch Magisk again (down for recent apps will likely not work since it's replaced itself, dial code again) and allow to update and reboot.

****NOTE****: Sometimes magisk doesn't run every boot. If you have enabled ADB DEBUG and enter `adb shell` you can see if magisk is installed with `adb shell pm list packages -3`. The expected result is `package:com.topjohnwu.magisk`. If you don't see it, reboot.

To remove write protection on emmc partitions in normal boot, enter `adb shell` execute `su` and select grant on phone. Finally run `/vendor/bin/write_protect 0` and reboot. This disables the Power-On protection enforced by the bootloader. You can then allow Magisk to update itself with the direct-install method.

# Fastbootd / Faster Flashing

Fastbootd is available as described in [Moving Fastboot to Userspace](https://source.android.com/docs/core/architecture/bootloader/fastbootd). Untested by myself but I'm told it takes only 2min to flash and is documented to support logical partitions, largely making my recovery modifications obsolete.

Once you enter fastboot, issue a `fastboot reboot fastboot` to be in the linux fastbootd implementation which has a lot more umph!

# Recovery Image

Modified recovery image: https://scottn.us/downloads/recovery2.img

Added utilities: su, busybox, e2fsck, tune2fs, dmctl, lpp

## Faster flashing! (probably obsolete)

You should be able to flash super in about **1.5 minutes instead of 35**. First set the device file as world writable since adbd is not running as root.

```
C:\Users\m\Downloads>adb shell readlink /dev/block/by-name/super
/dev/block/mmcblk0p41

C:\Users\m\Downloads>adb shell su -c chmod a+rw /dev/block/mmcblk0p41

C:\Users\m\Downloads>adb shell ls -l /dev/block/mmcblk0p41
brw-rw-rw- 1 root root 259,   9 2022-09-21 06:53 /dev/block/mmcblk0p41

C:\Users\m\Downloads>adb push -p super.img /dev/block/mmcblk0p41
super.img: 1 file pushed, 0 skipped. 25.7 MB/s (2147483648 bytes in 79.621s)
```

Then about another 20 sec for it to flush the RAM to the eMMC. 1m27s.

## Modify logical partitions in super

Android recovery skips setting up super. For this reason I made [lpp](http://scottn.us/downloads/lpp.zip) which is a modified version of [parse-android-dynparts](https://github.com/tchebb/parse-android-dynparts) to parse the super metadata into dmctl commands (vs dmsetup). You can use it like this:

```
$ su
# lpp
dmctl create product linear 0 158584 /dev/block/by-name/super 2048
dmctl create vendor linear 0 405168 /dev/block/by-name/super 161792
dmctl create system linear 0 2466944 /dev/block/by-name/super 567296
# lpp | sh
# ls -l /dev/block/mapper
total 0
drwxr-xr-x 2 root root 100 2022-09-21 06:39 by-uuid
lrwxrwxrwx 1 root root  15 2022-09-21 06:39 product -> /dev/block/dm-0
lrwxrwxrwx 1 root root  15 2022-09-21 06:39 system -> /dev/block/dm-2
lrwxrwxrwx 1 root root  15 2022-09-21 06:39 vendor -> /dev/block/dm-1
# mount /dev/block/mapper/system /mnt/system
```

# Virtual mouse toggle & intercepted keys

## Overview

Ready made applications such as Macro Droid can enable/disable the included virtual mouse by changing the global settings or running the command `settings put system keyboard_pointer_enable 1`. The built-in virtual mouse was made for the Chromium browser and has hardcoded borders to keep the pointer out of the top notification area and the bottom key shortcut labels.

One issue with using an accessibility application to trigger on key presses is that the Android framework intercepts most buttons and they
cannot be detected. To fix this a Magisk module can be made, or edits to the system partition, to replace the keylayout file to rename keys.

## Remapping keys using Magisk module

Making magisk module in adb shell:

```
Gflip6_TF:/ $ su
Gflip6_TF:/ # PATH=$(magisk --path)/.magisk/busybox:$PATH
Gflip6_TF:/ # mkdir -p /data/adb/modules/mymodule && cd $_
Gflip6_TF:/data/adb/modules/mymodule # vi module.prop
Gflip6_TF:/data/adb/modules/mymodule # mkdir -p system/usr/keylayout && cd $_
Gflip6_TF:/data/adb/modules/mymodule/system/usr/keylayout # cp /system/usr/keylayout/mtk-kpd.kl .
Gflip6_TF:/data/adb/modules/mymodule/system/usr/keylayout # cp /system/usr/keylayout/matrix-keypad.kl .
Gflip6_TF:/data/adb/modules/mymodule/system/usr/keylayout # vi matrix-keypad.kl
```

The contents of module.prop is described in the [Magisk Developer Guide](https://topjohnwu.github.io/Magisk/guides.html#moduleprop)

I replaced `key 138 FAVORITE_CONTACTS` with `key 138 FOCUS` which disables the built-in function of the `*` key. (You can also change `QUICK_DIAL`
in mtk-kpd.kl but I wouldn't touch the volume/power key!) Now that it does nothing we can assign it a function with an accessibility app.

# Useful stuff

## Secret Codes 
- Enable adb: `*#*#DEBUG#*#*` (`*#*#33284#*#*`)
- Launcher list all apps: `*#*#217703#*#*`
- barometer calibration: `*#*#1013#*#*`
- carrier choose: `*#*#22384#*#*`
- testing settings `*#*#73884647#*#*` (Seems to do nothing unless on a particular network?)
- Enable APN editing: `*#*#9663223#*#*`

## Properties
- Enable PackageManager: `resetprop -n ro.vendor.tct.endurance true`

## Settings
- Enable virtual mouse: `settings put system keyboard_pointer_enable 1`
- Enable developer mode: `settings put global development_settings_enabled 1`
- Allow hotspot: `settings put global hotspot_entitlement_check_mode 0`

## Commands
- Disable write protection: `/vendor/bin/write_protect 0`

## Other stuff
- More logging:
```
dumpsys package log a on
dumpsys package log DEBUG_LOGGING on
dumpsys package log ENABLE_TRACE on
```

# TODO/Progress

## Customize recovery

adb has no key storage setup. setting ro.adb.secure=0 in props allows adb to run
but then it fails with `shell_service.cpp:380 Could not set SELinux context for subprocess`

2022-09-09 /data/misc/recovery or /cache/recovery may have logs to check once back in normal mode (last_log, last_kmsg, etc)
2022-09-21 made recovery2.img with su. rather have adbd run as root but shifting focus on building a proper TWRP port since this is "good enough"

## Network unlock

There are several files left in `/vendor/etc/mddb` which leads me to believe NVRAM can be modified to disable SIM lock.
I have been unsuccessful with using Modem META just as I have been with SP Flash Tools though.

## Misc

- Disable auth in preloader (**DO NOT** overwrite the 2048 byte EMMC_BOOT header - Brick #2)
- Why some have issues with mount rw
- Disect changes in firmware upgrade
