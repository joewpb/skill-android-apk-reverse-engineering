# android-apk-reverse-engineering

APK reverse engineering — unpacking, decompiling, smali patching, and rebuilding Android apps on Linux. Use when the user wants to mod, patch, remove features, analyze, or reverse engineer an APK. Covers programmatic watermark removal, feature toggling, resource inspection, and signing.

---

## Narrative

# Android APK Reverse Engineering

End-to-end workflow for modding Android APKs on Linux: unpack → analyze → patch → rebuild → sign.

## When to Use

- User wants to remove a watermark, ad, or feature from an APK
- User wants to analyze what an app does (permissions, network calls, embedded SDKs)
- User wants to patch smali to toggle behavior, bypass checks, or remove code paths
- User says "mod this APK", "remove the watermark", "bypass the license check", "patch this app"

## Tool Stack (portable, no sudo)

Download to `~/apk-tools/`:

```
# Portable JDK (no install — just extract)
wget https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.16%2B8/OpenJDK17U-jdk_x64_linux_hotspot_17.0.16_8.tar.gz
tar xzf jdk-*.tar.gz
export JAVA_HOME=$HOME/apk-tools/jdk-17.0.16+8

# apktool (jar)
wget https://github.com/iBotPeaches/Apktool/releases/download/v2.12.0/apktool_2.12.0.jar

# jadx (bundled JRE, just unzip)
wget https://github.com/skylot/jadx/releases/download/v1.5.3/jadx-1.5.3.zip
unzip jadx-*.zip -d jadx
```

**Important:** Docker apktool images are all dead/removed from Docker Hub. Install natively.

Android SDK build-tools (zipalign, apksigner) are usually under `~/Android/Sdk/build-tools/`. If missing, install via `sdkmanager "build-tools;37.0.0"`.

## Workflow

### Phase 1: Unpack & Decompile

```bash
# Unpack resources + smali (editable)
java -jar apktool.jar d -f -o unpacked/ target.apk

# Decompile to readable Java (analysis only, not used for rebuild)
jadx/bin/jadx -d decompiled/ target.apk
```

### Phase 2: Identify Target

Three watermarks/features live in different places:

**A. Static image watermark** — PNG/JPG in `res/drawable-*` or `res/raw/`. Replace or delete the file in `unpacked/res/`.

**B. Programmatic text/overlay** — Drawn at runtime via Canvas/OpenGL. Search strategy:
1. `grep -ri "watermark\|overlay\|drawText" decompiled/sources/` to find the rendering code
2. `grep "string_name" unpacked/res/values/public.xml` to get the resource ID
3. `grep -rl "0x7f0e0120" unpacked/smali*/` to trace where the string is used
4. Read the decompiled Java to understand the logic, find the boolean gate
5. Patch smali to force the gate

**C. Native code watermark** — in `lib/*.so`. Use Ghidra or radare2. Search strings in the .so, find the watermark function, patch ARM RET at entry.

**D. Paywall / License Check / Feature Gate** — App gates features behind a boolean flag in SharedPreferences. Search strategy:
1. `grep -rn "getBoolean\|putBoolean" decompiled/sources/<pkg>/` to find preference reads
2. Look for keys with suspicious names: `"iiiL"`, `"pro"`, `"paid"`, `"unlock"`, `"license"`
3. Find the product IDs for in-app purchases: `grep -rn "BillingClient\|SkuDetails\|queryPurchases"`
4. Trace how purchase tokens get saved to SharedPreferences (look for `putString`/`putBoolean` with token-ish keys)
5. The cleanest bypass: patch the `getBoolean` wrapper method to return `true` when the pro-flag key is passed

### Phase 3: Patch Smali

The most common pattern is forcing a boolean gate. In Java:
```java
int n = condition ? 3 : 2;
```

In smali this becomes:
```
const/4 vX, 0x2
const/4 vY, 0x3
if-eqz pZ, :false_branch    # ← change this to: goto :false_branch
move vResult, vY
goto :merge
:false_branch
move vResult, vX
:merge
```

Patch: change `if-eqz pZ, :false_branch` to `goto :false_branch`. This forces the false path, making the feature/watermark never activate.

Other common smali patches:
- **Return early from method**: add `return-void` after `.locals` declaration
- **Force constant**: change `move vX, pY` to `const/4 vX, 0x0`
- **Skip method call**: comment out `invoke-*` line with `#`
- **Force getBoolean to return true for a specific key**: Add an early-return check at the top of the SharedPreferences wrapper method (see `references/droidcam-paywall-removal.md` for a worked example). Requires bumping `.locals 0` → `.locals 1` and adding a `String.equals()` comparison before the normal flow.

### Phase 4: Rebuild & Sign

```bash
# Rebuild
java -jar apktool.jar b -o output.apk unpacked/

# Align
~/Android/Sdk/build-tools/37.0.0/zipalign -p 4 output.apk aligned.apk

# Generate keystore (one-time)
keytool -genkey -v -keystore debug.keystore \
  -alias debug -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass android -keypass android \
  -dname "CN=Debug, OU=Debug, O=Debug, L=Debug, ST=Debug, C=US"

# Sign
~/Android/Sdk/build-tools/37.0.0/apksigner sign \
  --ks debug.keystore --ks-pass pass:android aligned.apk
```

META-INF warnings during verify are normal — they're unsigned library metadata files, not a problem.

### Phase 5: Install

1. Uninstall the original app from the device
2. Transfer the signed APK to the device
3. Enable "Install unknown apps" for your file manager
4. Install the APK
5. The debug signature means it won't appear as an update to the Play Store version

## Pitfalls

- **Docker apktool images are dead**: All community apktool Docker images (cslowik/apktool, calico/apktool, suker/apktool, apk-mitm/apktool) have been removed from Docker Hub. Always install natively.
- **No sudo**: Download a portable JDK tarball (Adoptium/Zulu) instead of `apt install`.
- **JAVA_HOME not inherited in SSH**: Use full path to java: `$JAVA_HOME/bin/java -jar apktool.jar`.
- **SMALI backup files break rebuild**: apktool will include `.smali.bak` files in the rebuilt APK. Either delete them or accept the warning (harmless).
- **Obfuscated class names**: ProGuard/R8 rename classes to non-Latin characters. sed/grep may need `LC_ALL=C` or careful quoting. Find files by content search rather than name.
- **jadx errors**: 30-50 decompilation errors on large APKs is normal. The errors are usually on unreachable/dead code — the interesting methods still decompile cleanly.

## Resources

- `references/droidcam-watermark-removal.md` — Full trace for DroidCam watermark removal (smali gate pattern: ternary to unconditional jump)
- `references/droidcam-paywall-removal.md` — Full trace for DroidCam paywall removal (SharedPreferences getBoolean interception: key-specific early return)
- `references/portable-tool-install.md` — Portable JDK/apktool/jadx setup commands

---

## Architecture

### Inputs

### Outputs

### Dependencies
_None specified_

### Data Flow

```mermaid
flowchart LR
    subgraph Inputs
    end

    subgraph Processing
        P[android-apk-reverse-engineering]
    end

    subgraph Outputs
    end

```


---

## Provenance

| Field | Value |
|-------|-------|
| Hermes Run ID | discovery |
| Payload Hash | 9768a4a2978d6d7e021a008857f6d8c1a422f42e9163af6400f95e8a6860ebdd |
| Source Path | /home/hermes/.hermes/skills/software-development/android-apk-reverse-engineering |
| Published At | 2026-06-08T23:56:32Z |
| Kind | skill |
| Destination | new_repo |