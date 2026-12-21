# d3c Native v3.0 MIDI mapping in Ableton Live

## Preparation

Use a fresh **Session View** test set with four audio tracks, two return tracks with suitable reverb/delay devices, and a few scenes containing audio clips. Assign track 1 to crossfader A and track 2 to B. Assign tracks 3/4 to A, B or neither according to your preferred routing; the app deliberately does not change A/B assignments. Make the crossfader and sends visible. For only two tracks, map those two first. A Live edition must support the desired number of tracks/returns/effects.

Use the 4 CHANNEL tab to map all four tracks and globals, plus the HERESY tab to map master pan. Other tabs share identical MIDI addresses, so do not map their equivalent controls again.

Set the Control Surface selector to **None**, with its input/output also None. Mackie Control is a specific protocol, not the generic MIDI Learn option. In the separate **MIDI Ports** section select the tablet/USB MIDI Device ports: Remote input on, Remote output on for feedback. Leave Track and Sync off unless intentionally required for another purpose. If only one of input/output enumerates, test TX first and document feedback unavailability. Avoid turning on a virtual loopback that feeds controller messages back to Live as new input.

## Learn once

Enter MIDI Map mode (Ctrl+M). Choose an assignable target and activate/move the corresponding d3c Native control; then verify the mapping list. The mapping is saved in the Live Set, not in this Android app. Use absolute mode for mapped CCs and consider Live's Pickup takeover mode, particularly before the app has received current host values.

| d3c Native control | Live target |
|---|---|
| Channel 1–4 Volume | Volume of corresponding audio track |
| Pan 1–4 | Pan on the corresponding track |
| Reverb 1–4 | Send A amount (if return A contains reverb), or preferred equivalent parameter |
| Delay 1–4 | Send B amount (if return B contains delay), or preferred equivalent parameter |
| Master | Master/main volume |
| Master Pan (Heresy) | Master/main pan if available in the version/edition |
| Crossfader | Main crossfader, with your track A/B assignments |
| Channel START | Relative clip-launch button in the mapping strip for that track |
| Channel STOP | Track's Stop Clips button (not global transport stop) |
| PREV/NEXT | Previous/next highlighted scene controls in the relative navigation strip |
| LAUNCH SCENE | Launch currently highlighted scene (all clips in scene) |

Important: ordinary absolute clip slot mapping binds to one particular slot. For d3c Native's relative DJ workflow, select the hidden **relative Session View mapping strip** / per-track highlighted-scene clip-launch controls that appear while MIDI Map mode is enabled. Do not accidentally map a clip in one row. Relative scene navigation is documented in Live 8 and newer manuals. A note pulse sends Note On 127 immediately followed by Note Off 0; choose Trigger-style clip launch, not Gate, for DJ clip playback. Live's launch quantisation may defer the action. The scriptless controller does not directly set tempo, sync, scene selection display or jog/scratch state.

Exit MIDI Map mode. Save the Set. Test that the mapped controls work, not merely that the mapping list contains an entry. When moving a parameter in Live with the mouse, check whether d3c Native receives a matching CC and updates its display. Host MIDI feedback is optional, not guaranteed for every parameter/version. Do not assume the initial knob value represents the current Live value.

## Protocol

`MIDI_MAP.csv` is the authoritative generated reference. Track MIDI channels 1–4; global channel 16. MIDI channel numbers are 1-based. CC values are 0–127. All actions are note pulses. Live may display different octave names, so use the numeric note and channel or simply MIDI Learn. There is no Mixxx XML/JS preset for d3c Native and no separate Remote Script installation.

- All four tracks: CC7 volume, CC10 pan, CC20 reverb, CC21 delay; note 60 START, note 61 STOP.
- Global ch16: CC7 master, CC10 master pan, CC11 crossfade; note 60 previous scene, 61 next scene, 62 launch scene.
- Reserved diagnostics: ch16 CC30 and note72. Do not map these.
- Startup display values: channel volumes and sends 0, pan/crossfade 64, master 100. No startup or tab-switch messages are transmitted. Preview changes are not replayed on connect.
- Use Live Pickup to avoid sudden parameter jumps without a feedback snapshot. d3c Native displays last local/received CC, not a confirmed snapshot of all Live controls.
- No application-level clip playing indicators are shown because generic Note mapping does not provide authoritative state across versions.

## Official technical references

- Live 8 manual, MIDI and Key Remote Control, chapter 26: https://downloads.ableton.com/manuals/80/ableton_live_8_manual_en.pdf (relative Session View navigation on printed p.463).
- Live 11 manual: https://www.ableton.com/en/live-manual/11/midi-and-key-remote-control/
- Live 12 manual: https://www.ableton.com/en/manual/midi-and-key-remote-control/
- Ableton custom MIDI mappings and Remote switches: https://help.ableton.com/hc/en-us/articles/360000038859-Making-custom-MIDI-Mappings

## Documentation license

Original d3c Native documentation: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Attribution: Don W. Voorhies; created using ChatGPT in a human-directed process on 20 December 2026.
