# d3c Native v3.0.1 — validation and remaining checks

CC BY-SA 4.0 | Don W. Voorhies | 21 December 2026

## Development and user testing

- v3.0.0: the initial standalone application was built and installed; the horizontal crossfader was partially outside the tablet viewport.
- v3.0.1: rebuilt and installed on the Lenovo Tab M10 HD TB-X306F running Android 10. Don confirmed the crossfader was visible, Heresy was usable (noting the less convenient rotary crossfade placement) and the four-channel view had the expected controls.
- Ableton Live 10.1.43 / Windows 11: Don reported that almost all controls mapped and worked as intended and that the mappings remained functional across versions. No exhaustive per-control test log is available.
- The two versions retain the same MIDI address table and native transport. Their independent package ID does not replace Dual Deck.

## Automated checks

| Test | Result |
| --- | --- |
| v3.0.0 core tests, historical record | 11 passed |
| v3.0.0 Jest, historical record | 3 passed |
| v3.0.1 TypeScript, rerun 21 December | Passed |
| v3.0.1 Node core tests, rerun 21 December | 15 passed |
| v3.0.1 Jest, rerun 21 December | 4 passed |

Historical build-stage records and the full acceptance checklist remain inside the source archives. They document the state at the time of development; the physical observations above postdate those records. The app code itself was not changed during publication preparation. Automated tests do not establish end-to-end timing or host compatibility.

## Unverified or incomplete

- Android 7-9, other tablet/phone configurations, low-RAM and ARM32 hardware, newer Android variants.
- Live 8, 9, 11, 12 and different editions; exact behaviour of all clip/scene operations and CC feedback combinations.
- Comprehensive reconnect and multitouch trials, prolonged live-performance stress testing, and latency measurement.
- Full dependency license/security review and private production signing.
- A public APK and downloadable Live Set are not included.

## Repeatable acceptance procedure

Use a non-critical Session View set. Verify four independently mapped tracks, main/master volume, A/B assignments, all scene commands, relative clip start and track stop, sends, pan, crossfader range, tab switching without messages, shared state, optional CC feedback, independent two-finger gestures, cable disconnection/reconnection, and preview without a host. Record device model, Android release, Live version, edition and the exact mapping/setup. See docs/ACCEPTANCE.md inside the source archive for the complete original checklist.
