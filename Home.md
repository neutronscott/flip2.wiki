# About me
I bought this phone during a vacation just to tinker with, thinking it was the KaiOS version with Maps & Assistant.
I'm a Linux Engineer and have messed with one other embedded device. I've no need for this but I recently lost my
project car in an accident and need a hobby. If you feel like donating, please do for what work has already been done
and phones already bricked. Do understand my attention my drift. I work on computers all day and sometimes that's enough,
which explains why I spent a year trying to fix up a 31 year old car (And almost got away with it! [Before & After](https://scottn.us/before-after.png))

## Donation addresses
- Zelle: scott.nicholas@scottn.us
- PayPal: https://paypal.me/neutronscott

# Root

- Magisk v25.2 boot.img: https://scottn.us/downloads/neutron.img
<details>

- Download one of the boot img files
- Open [MTK Meta](https://www.mediafire.com/file/7i5kcbdpnj17vky/MTKMETAUtilityV52.rar) and select "Reboot Fastboot Mode"
- Plug in powered off flip phone
- fastboot flashing unlock
- fastboot flash boot neutron.img
- fastboot reboot
- Menu > Settings > Phone Settings > Key shortcuts
- Change left or right key to Magisk and select Save (If not an option, reboot once more)
- Launch Magisk, download full version, setup Key shortcut again, launch Magis and allow to reboot.

To remove write protection on emmc partitions in normal boot run `/vendor/bin/write_protect 0`
</details>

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
- Enable virtual mouse: `settings --user 0 put system keyboard_pointer_enable 1`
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

## Virtual mouse toggle (Intercept intercepted keys) 

Need to intercept QuickDial/Messenger/etc keys for our own use (virtual mouse etc).

- DONE: Create custom remap service based off https://github.com/cjg/heud/blob/main/examples/grab-and-map-end.c
- INPROGRESS: Package it with an apk front end with options and other mods

2022-09-09 Perhaps can just override keylayout in `/data/system/devices/keylayout/DEVICE_NAME.kl` and have existing apps do this work? Hopefully once the evdev code is mapped to an Android key that is not intercepted, we can stop using our native evdev service.

## Network unlock

There are several files left in `/vendor/etc/mddb` which leads me to believe NVRAM can be modified to disable SIM lock.
I have been unsuccessful with using Modem META just as I have been with SP Flash Tools though.

## Misc

- What is /sys/fs/pstore
- Create full scatter file
- Disable auth in preloader (**DO NOT** overwrite the 2048 byte EMMC_BOOT header - Brick #2)
- Why some have issues with mount rw
- Disect changes in firmware upgrade
