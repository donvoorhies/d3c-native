# d3c Native

**The TouchOSC-free successor to the original d3c DJ controller.**

d3c Native turns an Android tablet or phone into a touchscreen controller for Ableton Live's Session View. The application is the standalone successor to [Don Voorhies's original d3c v2 TouchOSC project](https://donvoorhies.github.io/d3c/), rebuilt in React Native with native Android MIDI support.

The project is published as d3c Native; the actual v3.0.1 app retains the on-device name d3c and package ID com.donvoorhies.d3c to preserve the tested implementation.

The computer runs Live and handles all playback, mixing and effects. The Android device sends MIDI commands over a USB data cable. No TouchOSC installation, network bridge, Max for Live device or custom Remote Script is required.

## Features

- **2 Channel:** two independent tracks with volume faders, pan, reverb and delay controls, clip start/stop, master fader and crossfader.
- **Heresy:** a deliberately faderless two-channel layout with rotary volume, master volume, master pan and crossfade controls.
- **4 Channel:** four independent tracks with the same per-track controls, a master fader and crossfader.
- Previous/next highlighted scene and launch scene controls in all three layouts.
- Consistent MIDI addresses and shared control values across layouts: learn each control once.
- USB MIDI connection and diagnostics, raw TX/RX monitoring, and optional continuous-parameter feedback.
- Offline preview when no MIDI endpoint is connected.

Reverb and delay normally control Live's send amounts, not audio effects processed on the Android device.

## Compatibility and status

| Component | Status |
| --- | --- |
| Current source release | **v3.0.1** |
| Android minimum | Android 7.0 (API 24), configured build minimum |
| Physically tested device | Lenovo Tab M10 HD (TB-X306F), Android 10 |
| Ableton Live | Live 8 onwards is the design target; **Live 10.1.43 on Windows 11** is the tested combination |
| CPU architectures | arm64-v8a, armeabi-v7a, x86, x86_64 |
| Development host | Ubuntu MATE; terminal-based Android build |
| USB | Device must expose Android's USB MIDI peripheral mode |

Version 3.0.0 established the standalone controller. Version 3.0.1 corrected the horizontal crossfader layout while retaining the same MIDI addresses and application ID. Physical testing confirmed the crossfader correction and all three layouts; the developer reported that almost all controls mapped and behaved as intended in Live and that the mappings persisted across the upgrade. This is practical validation, not certification of every function, Android version or Live edition.

Live 8/9/11/12, Android 7–9, different devices, phone ergonomics and complete host feedback are not yet physically verified. The rotary crossfader in Heresy has a less convenient position for some gestures, but is retained as a distinct design choice.

This is a MIDI controller, not an audio interface, a replacement for Live, or a full host-state mirror. Live supplies clips, scenes, return effects, quantisation and audio routing.

## Two ways to build d3c Native

1. **Build from existing source:** download the recommended v3.0.1 archive, follow the Terminal Cookbook, then configure Live using the mapping guide.
2. **Recreate it using AI:** use the DIY Build Prompt with an AI coding assistant to recreate or extend the project. This is a functional specification, not a guarantee of byte-identical output from another model.

## Documentation and downloads

### Current release
- [d3c Native v3.0.1 source code](d3c_v3.0.1_source.zip)
- [d3c Native v3.0.0 source code (historical)](d3c_v3.0.0_source.zip)
- [DIY Build Prompt (PDF)](D3C-Native-DIY-Build-Prompt-v3.0.1.pdf)
- [DIY Build Prompt (Markdown)](D3C-Native-DIY-Build-Prompt-v3.0.1.md)
- [Terminal Cookbook (PDF)](D3C-Native-Terminal-Cookbook-v3.0.1.pdf)
- [Terminal Cookbook (Markdown)](D3C-Native-Terminal-Cookbook-v3.0.1.md)
- [Ableton MIDI mapping guide](D3C-Native-Ableton-Mapping-v3.0.1.md)
- [MIDI address reference (CSV)](D3C-Native-MIDI-Map-v3.0.1.csv)
- [Validation and remaining checks](D3C-Native-Validation-v3.0.1.md)

The source archives contain the Native Android project, JavaScript/TypeScript source, lockfile, Gradle wrapper, tests and mapping documentation. Unlike Dual Deck, d3c Native does not require Mixxx XML/JavaScript mapping files. Live saves its own mapping within a Live Set.

No public APK or Ableton Live Set is included. Build locally for evaluation; use a private production signing key before distributing an APK.

## Getting started

1. Extract the v3.0.1 ZIP. Build and install it by following the Terminal Cookbook.
2. Connect the Android device to the Live computer with a USB data cable and select **MIDI** in Android's USB configuration.
3. In d3c Native, open **USB / MIDI**, refresh, select the USB peripheral endpoint and connect port 0.
4. In Live's MIDI preferences, enable **Remote** for the relevant MIDI input, and output for optional feedback. Use ordinary MIDI mapping; Mackie Control is not required.
5. Map the four-channel view and Heresy master pan as needed. Assign tracks to crossfader A/B in Live. Save the configured Live Set as a reusable template.
6. Verify real MIDI reception and control behaviour before performing.

See the mapping guide for relative clip launching, scene navigation and absolute CC settings.

## The DIY approach

The reboot is also a practical example of human-directed, AI-assisted software development: requirements specification, reuse of a proven native transport, iterative UI correction, automated checks, actual hardware testing and user acceptance. The DIY prompt and terminal cookbook make the process accessible to anyone wishing to build or adapt the controller.

## Credits

**d3c Native**

Conceived, designed and physically validated by Don W. Voorhies.

Developed using OpenAI’s ChatGPT through an iterative, human-directed software development process.

The standalone reboot was originally developed on 20 December 2026.

Successor to the original d3c v2 TouchOSC project by Don Voorhies; its original credits include Dimitri Pike. The original TouchOSC project remains separate.

## Licensing

- Original application code for this standalone reboot: [GNU General Public License version 3](LICENSE) (GPL-3.0-only).
- Original documentation, including the DIY Build Prompt and Terminal Cookbook: [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0).
- Third-party materials and dependencies retain their respective licenses. See [licensing and attribution notes](LICENSING.md). The historical TouchOSC assets are not included or relicensed here.

## Disclaimer

The material is provided AS IS, without warranties of any kind, to the extent permitted by applicable law. d3c Native is an independent project, not affiliated with, endorsed or supported by Ableton, Hexler, Mixxx or OpenAI. Test with a safe audio level and a non-critical Live Set before performance. No guarantee of device compatibility, uninterrupted operation or fitness for a particular purpose is made. The applicable licenses govern distribution and disclaimers.

Happy building — and happy mixing!
