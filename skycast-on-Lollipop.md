# Lollipop support
The skycast module itself does not need any adjustments to work on Lollipop, however, Xposed 3.0 alpha 4 does not support hooking of native methods (current version as of 21.06.2015), which is required to disable the skull screen.

I have compiled a version of Xposed 3.0 alpha 4 with native method hooking enabled, please follow the instructions below for installation.

## Disclaimer and warnings
- This version is experimental like the original Xposed alpha versions. All warnings for the original versions also apply to this one! You may experience app crashes or bootloops!
- Samsung TouchWiz based ROMs may be supported by the latest Xposed version (V4) from arter97, it already contains support for native method hooking: http://forum.xda-developers.com/xposed/unofficial-xposed-samsung-lollipop-t3113463
- All modified versions **except** for the latest Lollipop 5.1 on ARMv7+ (xposed-sdk22-arm-20150628) will _not_ work with the Xposed module XPrivacy, your device will most likely bootloop!

## Lollipop 5.0 on ARMv7+
1. **Make a backup with a custom recovery!**
2. Download xposed-sdk21-arm-20150501.zip from: http://www.mediafire.com/download/ee365fobly1twfo/xposed-sdk21-arm-20150501.zip
3. Flash it with a custom recovery.
4. Install the Xposed installer APK from http://forum.xda-developers.com/showthread.php?t=3034811 (if you haven't already)

## Lollipop 5.1 on ARMv7+
1. **Make a backup with a custom recovery!**
2. Download xposed-sdk22-arm-20150628.zip from: http://www.mediafire.com/download/ni4p461civf6csz/xposed-sdk22-arm-20150628.zip
3. Flash it with a custom recovery.
4. Install the Xposed installer APK from http://forum.xda-developers.com/showthread.php?t=3034811 (if you haven't already)

## Lollipop 5.0/5.1 on any other platform (x86, ARM64)
Sorry, no support yet! If you try to flash the zip file from above you WILL put your phone into a bootloop! Open a new issue or leave a comment in an existing one so I can estimate the demand and may build custom Xposed versions for that.

## Troubleshooting
I currently do not have time to troubleshoot individual problems. If you encounter problems, uninstall the modified Xposed 3.0 alpha 4 by flashing xposed-sdk21-arm-20150430.zip from http://forum.xda-developers.com/showthread.php?t=3034811 (for LP 5.0) or xposed-sdk22-arm-20150514.zip from http://forum.xda-developers.com/xposed/super-alpha-posted-permission-xposed-t3072979 (for LP 5.1), if that doesn't help, restore from your backup.

## Credits
Thanks to rovo89, the developer of Xposed. If you like Xposed, consider donating to him for this great project: http://repo.xposed.info/donate  
Thanks to romracer and C3C076 for the adjustments to make Xposed work on Lollipop 5.1.

## Version history of modified Xposed framework
- [Xposed 3.0 alpha 4 for Lollipop 5.1 on ARMv7+ with enhancements](http://www.mediafire.com/download/ni4p461civf6csz/xposed-sdk22-arm-20150628.zip) (**current**)  
Release notes:
 - Based on the latest improvements by rovo89 which were merged to romracer's modified Xposed for LP 5.1 (commit https://github.com/romracer/android_art/commit/9082bb64c96fa3c3899055eec2f35856295c5e1e ). They finally enable native method hooking :)
 - Modification to fix a bootloop with XPrivacy which was caused by native hooking support (see https://github.com/mh0rst/android_art/commit/19d8a4526db14099b10ba01db0c53d318a097062 )
 - ```SHA1: 6399fe266bc843b15fc10b9949ef89a03889c836```
- [Xposed 3.0 alpha 4 for Lollipop 5.1 on ARMv7+](http://www.mediafire.com/download/fc40bb8px89zp6d/xposed-sdk22-arm-20150515.zip) (**outdated**)  
Release notes:
  - Based on the modification from romracer and C3C076 of rovo89's Xposed 3.0 alpha 4 to make Xposed compatible with LP 5.1
  - Enabled hooking of native methods
  - ```SHA1: 1f9d68a0184d28d0173c62f8f8e39d9d7f922e5a```
- [Xposed 3.0 alpha 4 for Lollipop 5.0 on ARMv7+](http://www.mediafire.com/download/ee365fobly1twfo/xposed-sdk21-arm-20150501.zip) (**current**)  
Release notes:
  - Based on rovo89's Xposed 3.0 alpha 4
  - Enabled hooking of native methods
  - ```SHA1: 24a47ce8a383fed50de26d27641a7b8d58b1b06e```
- [Xposed 3.0 alpha 2 for Lollipop 5.0 on ARMv7+](http://www.mediafire.com/download/nqt305unfk7r836/xposed-arm-20150406.zip) (**outdated**)  
Release notes:
  - Based on rovo89's Xposed 3.0 alpha 2
  - Enabled hooking of native methods
  - ```SHA1: 2af3769d7130e8ca28dfb45a9200bf98fef62e7b```