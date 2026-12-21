# d3c Native
## Terminal command cookbook

**Android USB-MIDI controller | Reference version 3.0.1**

From source archive to installed Android app and working Ableton Live mappings. The v3.0.1 on-device app label remains d3c.

The reboot was assembled using a terminal on Ubuntu MATE, following the proven Dual Deck toolchain. This cookbook reconstructs the practical workflow; Android Studio can be used to manage the SDK but is not required as an IDE.

The reference target was a Lenovo Tab M10 HD TB-X306F running Android 10. Live 10.1.43 on Windows 11 was the actual host tested. Other Android and Live versions are design targets, not verified compatibility.

**Credits**

Conceived, designed and physically validated by Don W. Voorhies.

Developed using OpenAI’s ChatGPT through an iterative, human-directed software development process.

The standalone reboot was originally developed on 20 December 2026, following the original d3c v2 TouchOSC project.

**License and disclaimer**

Original documentation licensed CC BY-SA 4.0. Original standalone code designated GPL version 3 only; third-party licenses remain applicable. The material is provided AS IS, subject to the applicable licenses and mandatory law. Independent of Ableton, Hexler, Mixxx and OpenAI.

The examples below use Bash on Ubuntu MATE, unless noted otherwise. Correct paths for your own installation. The existing source archives contain a local test signing key, not a production release credential.

---

## 1. Prepare the development host

The reference build uses Java 17, Node 24, Android SDK 36, Build Tools 36.0.0, NDK 27.1.12297006 and Gradle wrapper 9.0.0. Check your environment before changing it.

```bash
java -version
node -v
npm -v

export ANDROID_HOME="$HOME/Android/Sdk"
export PATH="$ANDROID_HOME/platform-tools:$PATH"

ls "$ANDROID_HOME/platforms"
ls "$ANDROID_HOME/build-tools"
ls "$ANDROID_HOME/ndk"
adb version
```

If Java 17 is missing, install it using your distribution's package manager. In Ubuntu:

```bash
sudo apt install openjdk-17-jdk unzip
```

Use Android Studio's SDK Manager to install missing SDK components. If Android SDK Command-line Tools are installed in cmdline-tools/latest, the equivalent is:

```bash
SDKMANAGER="$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager"
"$SDKMANAGER" --install "platform-tools" "platforms;android-36" \
  "build-tools;36.0.0" "ndk;27.1.12297006"
"$SDKMANAGER" --licenses
```

Review and accept applicable SDK terms yourself. If sdkmanager is not present, install command-line tools via SDK Manager. Do not assume the highest installed NDK is the configured NDK. These SDK/NDK settings are pinned in android/build.gradle. If Gradle cannot find the SDK, verify ANDROID_HOME or create a machine-specific android/local.properties file containing the correct sdk.dir path. Do not publish that file.

---

## 2. Extract source and run checks

Download d3c_v3.0.1_source.zip from the project repository. Earlier v3.0.0 is historical; current reference is v3.0.1.

```bash
mkdir -p "$HOME/projects"
cd "$HOME/projects"
unzip "$HOME/Downloads/d3c_v3.0.1_source.zip"
cd D3C-3.0.1

ls -l package.json package-lock.json android/gradlew
npm ci
npm run typecheck
npm run test:core
npm test -- --runInBand
```

Run npm ci from the project root (not your home folder or android/). If it complains about a missing lockfile, check pwd and ls first. Do not discard the supplied lockfile or run npm audit fix --force blindly: that can change the known React Native/Android compatibility baseline. Review audit warnings separately.

The source contains the tests and a record of prior results. At publication preparation, TypeScript, all 15 v3.0.1 Node core tests and all four Jest app tests passed again. These checks cover MIDI and simulated layout/state logic, not the physical device or Live's runtime.

Optional static inspection:

```bash
grep -E 'minSdkVersion|targetSdkVersion|ndkVersion' \
  android/build.gradle
grep -E 'applicationId|versionCode|versionName' \
  android/app/build.gradle
grep '^reactNativeArchitectures=' android/gradle.properties
```

Expected minimum API 24, target API 36, versionName 3.0.1 and separate applicationId com.donvoorhies.d3c. Both ARM ABIs must remain configured.

---

## 3. Assemble and inspect the APK

From the project directory:

```bash
cd android
chmod +x gradlew
./gradlew assembleRelease
ls -lh app/build/outputs/apk/release/
```

First build may download Gradle, native dependencies and SDK packages, and can take several minutes. Read the actual build output rather than assuming success. Expected path: app/build/outputs/apk/release/app-release.apk.

```bash
AAPT="$ANDROID_HOME/build-tools/36.0.0/aapt"
APK="app/build/outputs/apk/release/app-release.apk"
"$AAPT" dump badging "$APK" | \
  grep -E "package:|sdkVersion:|targetSdkVersion:|native-code:"
```

| Field | Expected for reference build |
| --- | --- |
| package | com.donvoorhies.d3c |
| versionName / versionCode | 3.0.1 / 2 |
| sdkVersion | 24 |
| targetSdkVersion | 36 |
| native-code | arm64-v8a, armeabi-v7a, x86, x86_64 |

The table is expected output based on configuration, not a new APK inspection. Verify your actual artifact. If the build succeeds, it bundles JavaScript and runs without Metro at runtime. Gradle release uses the inherited debug signing configuration in this source for local evaluation only.

---

## 4. Install on the Android device

Enable Developer options and USB debugging on your tablet, connect using a data cable, accept the device's debugging authorization and check that ADB sees the device.

```bash
adb devices -l
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.product.cpu.abilist
adb shell pm list features | grep midi
```

If no device appears, check the cable, USB settings, authorization and Linux host permissions. If more than one device appears, select the intended device using adb -s SERIAL before the command. Do not confuse an installed Android SDK with a connected device.

From android/ after assembly:

```bash
adb install -r app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.donvoorhies.d3c/.MainActivity
adb shell dumpsys package com.donvoorhies.d3c | \
  grep -E 'versionName|versionCode'
```

Use -r to update an existing build of the same package and signing identity. Do not uninstall merely to overcome a signature error without considering data loss. For a fresh install, adb install also works without -r.

On the tablet check Classic, Heresy and four-channel layouts in Preview. In v3.0.1, verify the horizontal crossfader is fully accessible in both fader views, and that Heresy contains no faders. Confirm Dual Deck is unaffected.

---

## 5. Connect USB MIDI and verify reception

Disconnect the tablet from the Ubuntu development host and plug it into the Windows computer running Live. On Android select MIDI from the USB connection preferences. A USB data cable is required, and OEM USB functionality varies. ADB is not required for normal MIDI operation.

1. Open d3c Native's USB / MIDI tab. Check platform MIDI feature/service status.
2. Tap Refresh devices. Select the Android USB Peripheral endpoint (name may differ).
3. Tap Connect port 0. Verify MIDI OPEN and TX/RX or TX-only status.
4. Move the diagnostic CC dial. At maximum the expected message is BF 1E 7F (global channel 16, CC 30, value 127).
5. Verify the input indicator or mapped movement in Live. Do not map the diagnostic address.

An app TX log confirms only Android accepted a write. If No MIDI endpoints found appears, check Android's USB configuration, unplug/reconnect, switch back to MIDI and refresh. If a port is busy, close other MIDI apps and reconnect. If the host sees the device but Live does not, inspect Live's MIDI port switches.

Optional Linux transport-only diagnostic, while the tablet is connected to that Linux computer (not a test of Live):

```bash
aconnect -l
aseqdump -l
amidi -l
```

Use the actually listed raw MIDI port, not a hardcoded card ID. For example, if amidi lists hw:4,0,0:

```bash
amidi -p hw:4,0,0 -d
```

Move the diagnostic control and look for bytes. Ctrl+C stops the monitor. Close it before launching another app that needs the same port. Linux host enumeration alone does not establish Ableton compatibility.

---

## 6. Map in Live and save a template

This portion is performed in the Windows Live GUI. The accompanying mapping guide and CSV contain the complete mapping reference.

- Use a Session View test set with four tracks, some clips, suitable return effects and A/B track assignments. Set a comfortable listening level.
- In Preferences / Link-MIDI (menu name varies by Live version), enable Remote for the tablet MIDI input. Enable Remote output for optional CC feedback. No Mackie Control surface is required; ordinary MIDI Map mode is the intended integration.
- Press Ctrl+M. Select a Live control and move the corresponding d3c Native dial or fader. Map the 4 CHANNEL controls, then HERESY master pan.
- START should map to the per-track highlighted-scene launch control in the relative Session mapping strip. STOP should map to Stop Clips for the track. Map previous/next highlighted scene and Launch Scene using the relative strip.
- Use absolute CC mode and consider Pickup takeover. For short Note pulses use Trigger rather than Gate clip launch. Live handles launch quantisation.
- Exit MIDI Map mode. Save the configured Live Set as a template. Test actions and parameters outside mapping mode.

Check that switching layouts does not alter values unexpectedly and equivalent controls work without remapping. The v3.0.1 source preserves addresses from v3.0.0; the old TouchOSC v2 mappings are not equivalent.

Enable Remote output if Live should send feedback. Confirm an actual RX CC event and corresponding UI movement; lack of feedback is not automatically an error. d3c Native does not display authoritative play state or scene numbers.

Official mapping guide: https://help.ableton.com/hc/en-us/articles/360000038859-Making-custom-MIDI-Mappings

---

## 7. Troubleshoot, document and publish

| Symptom | First action |
| --- | --- |
| npm ci fails with EUSAGE | Confirm current dir contains supplied package-lock.json. |
| SDK/NDK missing | Verify configured version, SDK path and installed tools. |
| Build fails | Read the first meaningful Gradle error; do not randomly upgrade dependencies. |
| ADB has no devices | Check USB data cable, debugging, authorization and host permissions. |
| No MIDI endpoint | Select Android USB MIDI mode, reconnect and refresh. |
| TX visible but no Live response | Check actual host reception and Live input Remote. |
| Mapping jumps | Consider Pickup and feedback; verify actual Live value. |
| Clip starts wrong slot | Map relative launch strip, not a single clip slot. |
| Crossfader clipped | Verify v3.0.1 and screen geometry; log device dimensions. |

Record the exact device and OS, Live version, build result, tested controls and any exceptions. The reference v3.0.1 layout was checked on the Lenovo; almost all mapped Live controls worked as intended according to Don's physical trial. No broad Android/Live matrix, stress test, production signing or complete dependency audit has been performed.

For GitHub, upload the source archives, README, DIY prompt and this cookbook (both PDF and Markdown), the Live mapping documentation, validation notes and license notices. Preserve the legacy d3c v2 site separately. No Live Set or APK is necessary for the DIY source release. If distributing an APK later, generate and safeguard your own private production signing key, provide the appropriate corresponding source and upstream notices, and review dependencies and applicable licenses. Never upload production keys or local credentials.

Documentation license: https://creativecommons.org/licenses/by-sa/4.0/

Code license: https://www.gnu.org/licenses/gpl-3.0.html

Happy building and happy mixing!
