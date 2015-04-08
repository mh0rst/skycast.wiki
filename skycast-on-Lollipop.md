# Lollipop support
The skycast module itself does not need any adjustments to work on Lollipop, however, Xposed 3.0 alpha 2 does not support hooking of native methods (current version as of 09.04.2015), which is required to disable the skull screen.

I have compiled a version of Xposed 3.0 alpha 2 with native method hooking enabled, please follow the instructions below for installation.

## Disclaimer and warnings
- This version is experimental like the original Xposed alpha versions. All warnings for the original versions also apply to this one! You may experience app crashes or bootloops!
- Samsung based ROMs are not supported!

## Lollipop 5.0 on ARMv7+
1. **Make a backup with a custom recovery!**
2. Download xposed-arm-20150406.zip from: http://www19.zippyshare.com/v/WgsBBQSS/file.html
3. Flash it with a custom recovery.
4. Install the Xposed installer APK from http://forum.xda-developers.com/showthread.php?t=3034811 (if you haven't already)

## Lollipop 5.1 and 5.0 with any other platform (x86, ARMv64)
Sorry, no support yet! If you try to flash the zip file from above you WILL put your phone into a bootloop! Open a new issue or leave a comment in an existing one so I can estimate the demand and may build custom Xposed versions for that.

## Troubleshooting
I currently do not have time to troubleshoot individual problems. If you encounter problems, uninstall the modified Xposed 3.0 alpha 2 by flashing xposed-arm-20150308.zip from http://forum.xda-developers.com/showthread.php?t=3034811, if that doesn't help, restore from your backup.

## Credits
Thanks to rovo89, the developer of Xposed. If you like Xposed, consider donating to him for this great project: http://repo.xposed.info/donate