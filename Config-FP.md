**For all the apps, with same FP.**

**1. Customize target packages in /data/adb/targetedfix/config/target.txt
2. FP in the /data/adb/targetedfix/config/fix.json/prop to "fix" the FP.**

**For multi-target with different FPs.**

**1. Customize target packages in /data/adb/targetedfix/config/target.txt, but 
2. Instead of fix.json/prop rename it to the package name or process of the apps (example com.android.vending.json/prop & com.google.android.gms.unstable.json/prop).**

**Note: For the GMS, it's the same process with PIFork.**