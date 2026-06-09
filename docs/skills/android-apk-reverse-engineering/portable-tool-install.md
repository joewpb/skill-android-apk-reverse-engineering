# Portable APK Tool Installation

Install on any Linux without sudo. Uses portable JDK tarball + standalone tools.

**Warning:** All community apktool Docker images on Docker Hub (cslowik/apktool, calico/apktool, suker/apktool, apk-mitm/apktool) have been removed as of 2026-06. Do not attempt Docker-based installs. Always install natively.

## Quick Install

```bash
mkdir -p ~/apk-tools && cd ~/apk-tools

# 1. Portable JDK 17 (Eclipse Temurin — no installer, just extract)
wget -q "https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.16%2B8/OpenJDK17U-jdk_x64_linux_hotspot_17.0.16_8.tar.gz"
tar xzf OpenJDK17U-jdk_x64_linux_hotspot_17.0.16_8.tar.gz
export JAVA_HOME=$HOME/apk-tools/jdk-17.0.16+8
export PATH=$JAVA_HOME/bin:$PATH

# 2. apktool (standalone fat jar)
wget -q "https://github.com/iBotPeaches/Apktool/releases/download/v2.12.0/apktool_2.12.0.jar"

# 3. jadx (ships with bundled JRE — no Java dependency)
wget -q "https://github.com/skylot/jadx/releases/download/v1.5.3/jadx-1.5.3.zip"
unzip -q jadx-1.5.3.zip -d jadx

# 4. Verify
$JAVA_HOME/bin/java -version
jadx/bin/jadx --version
$JAVA_HOME/bin/java -jar apktool_2.12.0.jar --version
```

## Signing Tools

Android SDK build-tools are usually already present under `~/Android/Sdk/build-tools/`. Check for zipalign and apksigner:

```bash
ls ~/Android/Sdk/build-tools/*/zipalign
ls ~/Android/Sdk/build-tools/*/apksigner
```

If missing, install via sdkmanager:
```bash
sdkmanager "build-tools;37.0.0"
```

Or download the command-line tools from:
https://developer.android.com/studio#command-line-tools-only

## SSH Considerations

When working over SSH, `export` doesn't propagate automatically. Use full paths:
```bash
$HOME/apk-tools/jdk-17.0.16+8/bin/java -jar $HOME/apk-tools/apktool_2.12.0.jar ...
```

Or set variables explicitly in each SSH command:
```bash
ssh user@host 'JAVA_HOME=$HOME/apk-tools/jdk-17.0.16+8 PATH=$JAVA_HOME/bin:$PATH command...'
```

## Keytool

`keytool` ships with the JDK. No separate install needed. For debug keystore:
```bash
keytool -genkey -v -keystore debug.keystore \
  -alias debug -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass android -keypass android \
  -dname "CN=Debug, OU=Debug, O=Debug, L=Debug, ST=Debug, C=US"
```
