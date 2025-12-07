Welcome to the TargetedFix wiki!

**The Basic of TargetedFix**

- **The target.txt & the .json/prop is located to data/adb/modules/targetedfix/config​/**

- **With TargetedFix can "fix" multiple target.​**

- **The target.txt, is the list which put the apps you want "fix" FP.​**

- **The fix.json/prop, is the file which write the FP.**

<details>
  <summary>example.fix.json</summary>

```
  
{
  // Build Fields
    "MANUFACTURER": "",
    "MODEL": "",
    "FINGERPRINT": "",
    "BRAND": "",
    "PRODUCT": "",
    "DEVICE": "",
    "RELEASE": "",
    "ID": "",
    "INCREMENTAL": "",
    "TYPE": "",
    "TAGS": "",
    "SECURITY_PATCH": "",
    "DEVICE_INITIAL_SDK_INT": "",

  // System Properties
    "*.build.id": "",       
    "*.security_patch": "", 
    "*api_level": "", 

  // Advanced Settings
    "spoofBuild": "1",
    "spoofProps": "0",
    "spoofProvider": "0",
    "spoofSignature": "0",
    "verboseLogs": "0"
}

```
  
</details>

<details>
  <summary>example.fix.prop</summary>

```  
# Build Fields
MANUFACTURER=
MODEL=
FINGERPRINT=
BRAND=
PRODUCT=
DEVICE=
RELEASE=
ID=
INCREMENTAL=
TYPE=
TAGS=
SECURITY_PATCH=
DEVICE_INITIAL_SDK_INT=

# System Properties
*.build.id=
*.security_patch= 
*api_level=

# Advanced Settings
spoofBuild=1
spoofProps=
spoofProvider=
spoofSignature=
verboseLogs=

```

</details>

Note: You can remove the  Advanced Settings if no needed.




**For all the apps, with same FP.**

**1. Customize target packages in /data/adb/targetedfix/config/target.txt
2. FP in the /data/adb/targetedfix/config/fix.json/prop to "fix" the FP.**

**For multi-target with different FPs.**

**1. Customize target packages in /data/adb/targetedfix/config/target.txt, but 
2. Instead of fix.json/prop rename it to the package name or process of the apps (example com.android.vending.json/prop & com.google.android.gms.unstable.json/prop).**

**Note: For the GMS, it's the same process with PIFork.**
