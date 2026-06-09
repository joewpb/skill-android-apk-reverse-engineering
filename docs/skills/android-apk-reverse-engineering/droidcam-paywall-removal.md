# DroidCam Paywall Removal — Session Trace

**Date:** 2026-06-04
**APK:** DroidCam.apk (18 MB, from Pop!_OS ~/Downloads)
**Target:** Unlock all pro features (HD video, no resolution cap, no watermark)

## Finding the Pro Flag

### Step 1 — Find the Purchase Flow

Searched decompiled Java for Play Billing integration:

```
grep -rli "BillingClient\|purchase\|billing" com/dev47apps/obsdroidcam/
```

Key classes:
- `C1247SPLCsAzhx` — billing manager (product IDs: `"d_obs_sub1"`, `"d_obs_pro1"`)
- `Cn` — purchase callback
- `X1` — billing result listener

### Step 2 — Trace Purchase Storage

In `C1247SPLCsAzhx.m9767GlcwkgrJu` (purchase acknowledgement handler):

```java
// On successful in-app purchase:
Settings.m6385vNHZGlcw(ctx, "lldI", System.currentTimeMillis());  // timestamp
Settings.m6382oiXE(ctx, "lllI" + hash, token);                    // purchase token

// On successful subscription:
Settings.m6382oiXE(ctx, "lllI" + hash, str);                      // subscription token
```

### Step 3 — Find the Pro-Status Check

Searched for all SharedPreferences keys related to pro:

```
grep -rn "iiiL\|lllI\|lldI" *.java
```

The key `"iiiL"` appears in `MainActivity` and `Settings`:

```java
// MainActivity line 500 — reads pro flag
boolean z = Settings.m6388iXERBvNHZ(ctx, "iiiL", false);

// MainActivity line 744 — gates rate prompts for pro users
if (Settings.m6388iXERBvNHZ(ctx, "iiiL", false)) return false;

// MainActivity line 921 — resets pro flag on failure
Settings.m6398je(ctx, "iiiL", false);

// MainActivity line 988 — UI check (shows "verify" vs "pro" label)
if (Settings.m6388iXERBvNHZ(ctx, "iiiL", false)) { ... }
```

And the set-to-true call in `Settings.java` line 296 (update handler):
```java
editor.putBoolean("iiiL", true);
```

### Step 4 — Patch the getBoolean Wrapper

The method `Settings.m6388iXERBvNHZ` (obfuscated Unicode name) is the single gateway for all `"iiiL"` reads:

```java
public static boolean getBoolean(Context ctx, String key, boolean def) {
    return PreferenceManager.getDefaultSharedPreferences(ctx).getBoolean(key, def);
}
```

Smali file: `smali_classes2/com/dev47apps/obsdroidcam/Settings.smali`

Original smali (`.locals 0`, 6 instructions):
```
.method public static ᴛá...é(Context;String;Z)Z
    .locals 0
    invoke-static {p0}, PreferenceManager;->getDefaultSharedPreferences(Context;)SharedPreferences;
    move-result-object p0
    invoke-interface {p0, p1, p2}, SharedPreferences;->getBoolean(String;Z)Z
    move-result p0
    return p0
.end method
```

**Patch — add early return for `"iiiL"`:**

```smali
.method public static ᴛá...é(Context;String;Z)Z
    .locals 1                          # bumped from 0

    const-string v0, "iiiL"
    invoke-virtual {p1, v0}, String;->equals(Object;)Z
    move-result v0
    if-eqz v0, :normal
    const/4 p0, 0x1                    # return true for "iiiL"
    return p0

    :normal
    invoke-static {p0}, PreferenceManager;->getDefaultSharedPreferences(Context;)SharedPreferences;
    move-result-object p0
    invoke-interface {p0, p1, p2}, SharedPreferences;->getBoolean(String;Z)Z
    move-result p0
    return p0
.end method
```

Applied via sed replacing lines 1323-1344 of the smali file.

### Step 5 — Rebuild Combined APK

Both patches (watermark + paywall) were rebuilt together into a single APK:

```bash
java -jar apktool.jar b -o droidcam_pro.apk droidcam_unpacked/
~/Android/Sdk/build-tools/37.0.0/zipalign -p 4 droidcam_pro.apk droidcam_pro_aligned.apk
~/Android/Sdk/build-tools/37.0.0/apksigner sign --ks debug.keystore --ks-pass pass:android droidcam_pro_aligned.apk
```

### Result

- Output: `/home/joe/Downloads/DroidCam_ProUnlocked.apk` (19 MB)
- Effect: App believes pro is purchased — all premium features unlocked
- The `"iiiL"` check returns `true` for every gate: HD resolution, no watermark, no rate-limit prompts, no "verify purchase" UI

## Why This Approach vs. Modifying Each Call Site

The getBoolean wrapper is called from 4 different locations in MainActivity. Patching the single wrapper method is cleaner than finding and modifying each call site. It also catches any future reads of `"iiiL"` from code I might have missed.

## Pitfall: `.locals` Count

The method originally declared `.locals 0`. Adding a local variable (`v0`) requires bumping to `.locals 1`. Forgetting this causes a verification error at rebuild time (smali rejects the method).
