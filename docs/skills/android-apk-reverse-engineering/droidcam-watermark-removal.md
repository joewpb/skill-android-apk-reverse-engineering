# DroidCam Watermark Removal — Session Trace

**Date:** 2026-06-04  
**APK:** DroidCam.apk (18 MB, from Pop!_OS ~/Downloads)  
**Target:** Remove "DroidCam" text overlay from video feed

## Finding the Watermark

### Step 1 — String Search

`grep -ri "watermark"` in apktool-unpacked `res/values*/strings.xml` found:
```
<string name="watermark_label_prefix">"AdMob - "</string>
<string name="hd_reward">View an Ad, and unlock HD video (remove watermark) for 1 hour.</string>
```

Resource ID: `0x7f0e0120` (from `res/values/public.xml`)

### Step 2 — Trace to Code

The resource ID only appeared in Google AdMob library smali, not DroidCam's own code. 
Switched strategy: searched decompiled Java (jadx) for `drawText|Canvas|Paint` in `com/dev47apps/obsdroidcam/`.

Hit: `C1657fmWqVQje.java` — contains Paint objects and drawText calls on a Surface/Canvas.

### Step 3 — Read Rendering Logic

File: `sources/com/dev47apps/obsdroidcam/C1657fmWqVQje.java` (jadx output)

Method `m10781GlcwkgrJu` creates OpenGL textures for video rendering. Key Java:

```java
int i5 = z ? 3 : 2;              // z = boolean from caller
int[] iArr = new int[i5];        // array of 2 or 3 texture IDs

// ... create textures 0 and 1 (video + overlay) ...

if (i5 == 2) return;             // ← GATE: skip watermark if only 2 textures

// Create texture 2 (watermark):
Surface surface2 = new Surface(this.f8900je);
Canvas canvas = surface2.lockHardwareCanvas();
Paint paint = new Paint();
paint.setColor(-269488145);      // Light gray ARGB
paint.setLetterSpacing(0.3f);
canvas.drawColor(0, PorterDuff.Mode.CLEAR);
paint.setTextSize(i4 > 1084 ? 56.0f : 32.0f);
canvas.drawText(str, i, i2, paint);  // ← "DroidCam" text drawn here
```

### Step 4 — Find Smali Gate

Smali file (apktool-unpacked):
`smali_classes2/com/dev47apps/obsdroidcam/㪈f㼇èὙmᵟÙ㗬À㷳åὄüᬡWᚾqᇩVⷂQⴑøᬝjᥘßᑄeⰓÎⴈî㴂ዀፄ㫉Ꭰᨐ㶆.smali`

The obfuscated filename corresponds to `C1657fmWqVQje`.

Lines 1005-1016 (the gate):
```
    const/4 v6, 0x2              # v6 = 2
    const/4 v7, 0x3              # v7 = 3
    if-eqz p4, :cond_0           # if z==false → cond_0
    move v8, v7                  # v8 = 3 (watermark ON)
    goto :goto_0
    :cond_0
    move v8, v6                  # v8 = 2 (watermark OFF)
    :goto_0
    new-array v9, v8, [I         # texture array of size v8
```

**Patch (line 1012):**
```
-    if-eqz p4, :cond_0
+    goto :cond_0
```

Applied via: `sed -i "1012s/if-eqz p4, :cond_0/goto :cond_0/" "$SMALI"`

### Step 5 — Rebuild & Sign

```bash
java -jar apktool.jar b -o droidcam_nowm.apk droidcam_unpacked/
~/Android/Sdk/build-tools/37.0.0/zipalign -p 4 droidcam_nowm.apk droidcam_aligned.apk
~/Android/Sdk/build-tools/37.0.0/apksigner sign --ks debug.keystore --ks-pass pass:android droidcam_aligned.apk
```

**Keytool command for debug keystore generation:**
```bash
keytool -genkey -v -keystore debug.keystore \
  -alias debug -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass android -keypass android \
  -dname "CN=Debug, OU=Debug, O=Debug, L=Debug, ST=Debug, C=US"
```

### Result

- Output: `/home/joe/Downloads/DroidCam_NoWatermark.apk` (19 MB)
- Verified: `apksigner verify` passes
- Effect: Video feed renders without "DroidCam" text overlay
- Other free-version limitations (resolution caps, ads) are unaffected by this patch

## Environment

- **Machine:** pop-os (Pop!_OS 24.04 LTS, x86_64)
- **Java:** Temurin 17.0.16 (portable tarball, extracted to ~/apk-tools/)
- **apktool:** 2.12.0 (jar)
- **jadx:** 1.5.3 (bundled JRE)
- **SDK build-tools:** 37.0.0 (under ~/Android/Sdk/)
- **Access:** SSH over Tailscale (no sudo on remote)
