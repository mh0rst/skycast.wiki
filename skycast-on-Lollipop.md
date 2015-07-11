# Lollipop support
The skycast module itself does not need any adjustments to work on Lollipop, and the newest Xposed versions for Lollipop also fully support it! ~~however, Xposed 3.0 alpha 4 does not support hooking of native methods (current version as of 21.06.2015), which is required to disable the skull screen.~~
Please follow the instructions below for installation.

## Disclaimer and warnings
- This version is experimental like the original Xposed alpha versions. All warnings for the original versions also apply to this one! You may experience app crashes or bootloops!

## Lollipop 5.0 on ARMv7+/ARM64/x86
1. **Make a backup with a custom recovery!**
2. Download xposed-vXX-sdk21-(arm/arm64/x86).zip from: http://forum.xda-developers.com/showthread.php?t=3034811
3. Flash it with a custom recovery.
4. Install the Xposed installer (XposedInstaller_3.0_alpha4.apk) from http://forum.xda-developers.com/showthread.php?t=3034811 (if you haven't already)

## Lollipop 5.0 on Samsung TouchWiz based roms
1. **Make a backup with a custom recovery!**
2. Follow the instructions on http://forum.xda-developers.com/xposed/unofficial-xposed-samsung-lollipop-t3113463 to install the modified Xposed version by arter97. It is important that you use version V4 or later (xposed-v65-sdk21-arm-arter97-V5)!

## Lollipop 5.1 on ARMv7+/ARM64/x86
1. **Make a backup with a custom recovery!**
2. Download xposed-vXX-sdk22-(arm/arm64/x86)-by-romracer-201XXXXX.zip from: http://forum.xda-developers.com/xposed/super-alpha-posted-permission-xposed-t3072979
3. Flash it with a custom recovery.
4. Install the Xposed installer (XposedInstaller_3.0_alpha4.apk) from http://forum.xda-developers.com/showthread.php?t=3034811 (if you haven't already)

## Troubleshooting
Please visit the XDA thread of the respective Xposed version for troubleshooting.

## Version history of modified Xposed framework
**Don't use these anymore, I compiled these before native hooking was enabled in other Xposed builds**
- [Xposed 3.0 alpha 4 for Lollipop 5.1 on ARMv7+ with enhancements](http://www.mediafire.com/download/ni4p461civf6csz/xposed-sdk22-arm-20150628.zip) (**outdated**)  
Release notes:
 - Based on the latest improvements by rovo89 which were merged to romracer's modified Xposed for LP 5.1 (commit https://github.com/romracer/android_art/commit/9082bb64c96fa3c3899055eec2f35856295c5e1e ). They finally enable native method hooking :)
 - Modification to fix a bootloop with XPrivacy which was caused by native hooking support (see https://github.com/mh0rst/android_art/commit/19d8a4526db14099b10ba01db0c53d318a097062 )
 - ```SHA1: 6399fe266bc843b15fc10b9949ef89a03889c836```
- [Xposed 3.0 alpha 4 for Lollipop 5.1 on ARMv7+](http://www.mediafire.com/download/fc40bb8px89zp6d/xposed-sdk22-arm-20150515.zip) (**outdated**)  
Release notes:
  - Based on the modification from romracer and C3C076 of rovo89's Xposed 3.0 alpha 4 to make Xposed compatible with LP 5.1
  - Enabled hooking of native methods
  - ```SHA1: 1f9d68a0184d28d0173c62f8f8e39d9d7f922e5a```
- [Xposed 3.0 alpha 4 for Lollipop 5.0 on ARMv7+](http://www.mediafire.com/download/ee365fobly1twfo/xposed-sdk21-arm-20150501.zip) (**outdated**)  
Release notes:
  - Based on rovo89's Xposed 3.0 alpha 4
  - Enabled hooking of native methods
  - ```SHA1: 24a47ce8a383fed50de26d27641a7b8d58b1b06e```
- [Xposed 3.0 alpha 2 for Lollipop 5.0 on ARMv7+](http://www.mediafire.com/download/nqt305unfk7r836/xposed-arm-20150406.zip) (**outdated**)  
Release notes:
  - Based on rovo89's Xposed 3.0 alpha 2
  - Enabled hooking of native methods
  - ```SHA1: 2af3769d7130e8ca28dfb45a9200bf98fef62e7b```