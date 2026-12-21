# d3c Native
## DIY build prompt

**Standalone Android USB-MIDI controller for Ableton Live | Reference version 3.0.1**

The public project is named d3c Native; the v3.0.1 application retains its original on-device label d3c.

A reproducible, human-directed AI development specification.

This document is intended for use with an AI coding assistant. Copy the full specification from the following page onward into a new coding session. Supply the reference source archive if you want to compare behaviour against the existing implementation. The objective is a compatible implementation, not a byte-for-byte reconstruction.

The project is the standalone reboot of the original d3c v2 TouchOSC controller. It reuses the established native Android transport and gesture-control approach from Dual Deck, but is a separate app with different MIDI assignments and a different DJ workflow.

**Credits**

Conceived, designed and physically validated by Don W. Voorhies.

Developed using OpenAI’s ChatGPT through an iterative, human-directed software development process.

The standalone reboot was originally developed on 20 December 2026.

Original d3c v2 project: https://donvoorhies.github.io/d3c/ (original credits include Dimitri Pike).

**License and scope**

Original documentation: CC BY-SA 4.0. Original standalone application code: GNU GPL version 3 only. Third-party components retain their applicable licenses.

No representation is made that every device or Ableton version works. The material is provided AS IS subject to the applicable licenses and mandatory law. d3c Native is independent of Ableton, Hexler, Mixxx and OpenAI.

---

## 1. Objective and non-negotiable constraints

Act as a senior React Native and Android developer. Create an original offline touchscreen DJ controller called d3c Native for Ableton Live's Session View. The Android phone or tablet is the MIDI peripheral and the computer is the USB host. Live performs all audio processing; the app is not a synthesizer, mixer engine or audio interface.

Deliver a complete, buildable bare React Native Android project, not just snippets, mockups or an Expo-only preview. Retain the Android 7.0 (API 24) configured minimum and both ARM architectures. If any dependency makes that impossible, report the incompatibility and obtain approval before raising the floor. Do not equate configured minimum SDK with verified support.

The intended Live target is version 8 onward with standard MIDI 1.0 CCs and Notes. The physically reported reference combination is Lenovo TB-X306F, Android 10, Windows 11 / Live 10.1.43. Older/newer Live versions, older Android devices and other hardware must be separately tested. Do not claim support based only on manuals or emulators.

Exclude TouchOSC, a network relay, custom Live Remote Scripts, Max for Live, Google Play Services and a runtime cloud dependency. No account or internet service is necessary to operate the built app. Keep the existing original d3c TouchOSC project and Dual Deck separate.

**Deliverables**

- Source archive, pinned dependency lockfile, Gradle wrapper, native Kotlin module, tests and build instructions.
- Stable MIDI address reference as CSV; Live MIDI Learn guide and a physical acceptance checklist.
- Diagnostic page with clear preview status, explicit device selection and connection control.
- Release notes and test evidence separating code inspection, automated tests, APK build and physical test results.
- Source and documentation license notices, retaining applicable third-party notices. Do not include production signing credentials or promise a full audit.

---

## 2. UI and interaction design

Use a dark, landscape, touch-oriented mixer with cyan, amber, purple and green channel accents; compact status bar; readable values and labels; and large controls. Four tabs: 2 CHANNEL, HERESY, 4 CHANNEL, USB / MIDI. Retain the safe-area layout and keep the screen awake while using the controller.

### 2 Channel (Classic)
- Two independently adjustable tracks, numbered 1 and 2.
- Three rotary controls per strip: PAN, REVERB, DELAY.
- START and STOP buttons per strip (clip start in highlighted scene, track clip stop).
- Independent vertical channel volume faders, vertical master fader, horizontal crossfader A/B at the bottom.
- Shared previous/next scene and launch scene controls along the top.

### Heresy
- Two channels and the same pan/send/clip controls.
- Large rotary channel volume controls instead of faders.
- Master volume, master pan and A/B crossfade all rotary. No vertical or horizontal faders anywhere in this view.
- Same scene controls; global and channel controls use exactly the same addresses as Classic.

### 4 Channel
- Four independent strips, each with pan, reverb, delay, start/stop and a vertical volume fader.
- Vertical master fader, horizontal crossfader and the same scene controls.
- Tracks 3 and 4 retain their values when hidden; tracks 1 and 2 and globals share values between views.

### Geometry and gesture requirements
Use actual measured available width and height, safe areas and font scale. In fader-based modes, put the scene controls, flexible scrollable channel viewport and fixed bottom crossfader in sibling regions. Never place the bottom crossfader inside the channel scroller. Resize vertical fader travel to the measured board. Provide horizontal/vertical scrolling inside the channel viewport on compact devices rather than clipping controls. In Heresy, scrolling may be necessary for the dial board. Test independent gestures, accessible labels, clamped values, finger release flushing and tab switching. Keep the header indicator truthful: PREVIEW or MIDI OPEN, not a claim of host reception.

---

## 3. Reference toolchain and application structure

Retain this known build baseline unless there is a specific reason to migrate. Use the reference archive and its lockfile when exact dependency reproduction is required.

| Component | Reference setting |
| --- | --- |
| React Native | 0.83.1, bare project |
| React | 19.2.0 |
| Gesture Handler | 2.30.0 |
| Safe Area Context | ^5.5.2, locked in source ZIP |
| Language | TypeScript and Kotlin |
| Build host | Ubuntu MATE; Java 17 and Node 24 |
| SDK | min 24; compile and target 36 |
| Build tools / NDK | 36.0.0 / 27.1.12297006 |
| Gradle / Kotlin | 9.0.0 wrapper / 2.1.20 |
| Android ABIs | arm64-v8a, armeabi-v7a, x86, x86_64 |
| Android application ID | com.donvoorhies.d3c |
| App version | 3.0.1; versionCode 2 |
| Architecture | New Architecture, Hermes enabled |
| App component | D3C; visible label d3c (unchanged in v3.0.1) |

### File responsibilities
- App.tsx: responsive layouts, shared state, diagnostics and native connection lifecycle.
- src/Controls.tsx: rotary dials, faders, crossfader and simultaneous gestures.
- src/layout.ts: pure geometry helper for available space and scrolling decisions.
- src/midi.ts: CC/Note encoding, stable address tables, coalescing queue and incoming CC parser.
- specs/NativeUsbMidi.ts: TurboModule contract; Codegen generates NativeUsbMidiSpec.
- android/app/src/main/java/com/donvoorhies/d3c: native module, package registration and app entry points.
- docs and tests: mapping, acceptance, compatibility and validation evidence.

Use the source lockfile with npm ci; do not silently substitute new dependencies or version numbers. A fresh implementation may use equivalent code, but must preserve the tested protocol, release identity constraints and compatibility target.

---

## 4. MIDI protocol: exact addresses

Use standard MIDI 1.0 three-byte messages. MIDI channels below are 1-based; status-byte channel bits are zero-based. Absolute continuous controls range from 0 to 127. Channel control IDs are stable across tabs.

| Control (each track 1-4) | MIDI address on that track's channel |
| --- | --- |
| Volume | CC 7; initial display 0 |
| Pan | CC 10; initial display 64 |
| Reverb | CC 20; initial display 0 |
| Delay | CC 21; initial display 0 |
| START | Note 60 pulse |
| STOP | Note 61 pulse |

| Global control | MIDI channel 16 |
| --- | --- |
| Master volume | CC 7; initial display 100 |
| Master pan (Heresy only) | CC 10; initial display 64 |
| Crossfade | CC 11; initial display 64 |
| Previous scene | Note 60 pulse |
| Next scene | Note 61 pulse |
| Launch scene | Note 62 pulse |
| Diagnostic test | CC 30 and Note 72; reserved, never map |

For CC, encode status 0xB0 OR (channel - 1), controller number, value. For each action emit Note On (0x90 OR channel offset) with velocity 127 and matching Note Off (0x80 OR offset) with velocity 0 immediately in order. Never leave a note held waiting for a later touch. Examples: channel 1 volume at 100 = B0 07 64; global crossfade midpoint = BF 0B 40; global diagnostic maximum = BF 1E 7F.

Maintain 19 unique CC addresses and 11 unique note addresses, excluding diagnostic messages. Reject invalid channels/values and clamp UI changes to integer 0-127. All three views share one state keyed by control ID.

Use a 16 ms coalescing queue for continuous changes, retaining the newest message for each independent control. Flush at gesture release, cancel before switching tabs/device or backgrounding. Immediate Note pulses bypass the queue. Do not send initial state, preview changes, or any parameter writes merely because a tab was selected or an endpoint connected.

---

## 5. Native transport, connection lifecycle and feedback

Use Android's platform MIDI service; the operating system, not the app, creates the USB MIDI peripheral function. Declare android.software.midi optional so the UI can still preview on unsupported devices. API 24-32 use legacy MIDI device enumeration and callbacks; API 33+ use MIDI byte-stream transport enumeration/callbacks. Guard API-specific calls.

Expose a typed native module named NativeUsbMidi with getCompatibility, listDevices, connect(deviceId), disconnect and send(bytes). Supply device-change, disconnection and received-packet events. Enumerate name, ID, type and port counts. Kotlin should serialize ownership, opens, closes and writes on a HandlerThread; protect pending operations against stale callbacks, close ports when removed, and handle busy ports, unsupported features and write failures. Validate byte arrays. Use five-second open timeout as in the reference implementation.

For the selected endpoint open writable Android MIDI input port 0 and optional readable output port 0. Android's input/output naming is from the device perspective; explicit host verification is still necessary. Select Android USB Peripheral (or the matching manufacturer-provided name), not an unrelated virtual port. Do not automatically choose arbitrary device IDs or claim to enable USB gadget mode within the app.

USB / MIDI diagnostics: show Android version/API, ABI list, low-RAM flag, feature/service availability, discovered endpoint port counts, refresh/connect/disconnect and a bounded raw message log (60 entries). Distinguish accepted local TX, RX, errors and preview. Use reserved test CC 30/ch16 and note 72/ch16; ensure the reserved controls are not mapped in Live.

Incoming byte chunks may contain split messages, running status, realtime and system bytes. Parse incrementally; accept only mapped CC messages for UI feedback, ignore unknown mappings and do not echo received CCs back. Defer updates for controls being touched. Report TX-only if no receive port is open. Do not invent clip names, play/queued indicators, selected scene numbers or a complete snapshot of host values. Initial displays are local defaults, not confirmed Live state.

---

## 6. Ableton Live integration

Use Live's ordinary MIDI Map mode. A Mackie Control surface is not part of this design. In Live's preferences, enable Remote on the tablet's MIDI input and optionally on its output for feedback. Do not require Track or Sync switches for parameter mapping. The names of menus and endpoints vary by version.

In a test Session View set, create four audio tracks, appropriate clips and return tracks (e.g. A reverb, B delay). Assign the desired tracks to crossfader A/B in Live. The controller does not change A/B routing.

- Map volume and pan to corresponding tracks; map reverb and delay to the desired send amounts (or effect parameters).
- Map global master, crossfader and Heresy master pan where supported.
- While Ctrl+M (Windows MIDI Map mode) is active, use the relative navigation strip for previous/next highlighted scene, launch scene and per-track highlighted-scene clip launch. Do not bind START permanently to a single clip slot.
- Map STOP to that track's Stop Clips action, not global transport stop.
- Use absolute CC mode; consider Pickup takeover because the app's local defaults may differ from the host. For clip pulses, use Trigger launch mode rather than Gate. Launch quantisation remains Live's responsibility.
- Map all four tracks from the 4 CHANNEL view and master pan in HERESY; equivalent controls in other views need not be learned again.
- Save the mapped Live Set as a reusable template. Existing d3c v2 TouchOSC assignments differ; remap instead of assuming import compatibility.

Verify with real MIDI activity, audible/control behaviour, and optional output feedback. Do not infer success from the Android TX log alone.

Official reference reading:
- Ableton custom MIDI mappings: https://help.ableton.com/hc/en-us/articles/360000038859-Making-custom-MIDI-Mappings
- Live 8 manual, MIDI and Key Remote Control, chapter 26: https://downloads.ableton.com/manuals/80/ableton_live_8_manual_en.pdf
- Live 12 MIDI and Key Remote Control: https://www.ableton.com/en/live-manual/12/midi-and-key-remote-control/

---

## 7. Build, validation and handoff

Write automated tests for distinct MIDI addresses, encoding, release pulses, parsing, coalescing, preview, feedback without echo, shared state and Heresy without faders. Test measured geometry at spacious and narrow viewport sizes; assert crossfader is outside the scrollable channel area in both fader modes. Check API/ABI constraints and separate app identity.

Run typecheck, Node core tests and Jest. Build an Android APK using the local SDK if available. If not, hand off exact terminal commands and report that the native build was not run. Inspect APK badging and install on the actual device. See the accompanying Terminal Cookbook for commands.

Verify physical layout, connection, host MIDI reception, each mapped function, relative launches, independent controls, switching views, disconnect/reconnect, no startup parameter jumps, and optional feedback. Record exact device/OS/Live versions. Verify older Android and Live versions separately rather than broadening a claim from one success.

Reference outcome: the initial v3.0.0 build exposed a partly clipped crossfader; v3.0.1 pinned it below the channel viewport and adjusted fader geometry without changing MIDI addresses. Don confirmed the corrected layout on his Lenovo Android 10 tablet and reported that almost all controls mapped and worked as intended on Live 10.1.43 / Windows 11. Heresy's crossfade dial position is a known ergonomic compromise. Re-run any necessary unverified acceptance tests; do not mark them passed without evidence.

Provide the actual working source, source archive, stable CSV, mapping guide and acceptance results. Keep production credentials private; inherited debug signing is local evaluation only. Review dependencies and license notices before public binary distribution.

**End of prompt.**

Documentation license: https://creativecommons.org/licenses/by-sa/4.0/

Code license: https://www.gnu.org/licenses/gpl-3.0.html
