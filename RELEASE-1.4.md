# POLY5 1.4 for the M-VAVE FM-1

Five synths in one. Every note you play goes to the next synth, or to a random one. Lofi and melodic, with worn tape,
wow and flutter, and noise used on purpose.

- 24 factory patches, each with its own sequence; 32 slots for yours
- Play modes: round robin, random, unison, single; an arpeggiator with seven styles; a step sequencer
- A key and a scale: with one set, whatever you play is in key
- Each synth has ten pages (wave, envelopes, filter, LFO, noise, saturation, modulation, delay, reverb)
- Nine effects pages on everything: saturation, filter, length, modulation, delay, reverb, bit reduction, lofi tape, mastering
- GLO rolls something new for whatever is on the screen: all five synths, one page of a synth, an effect, the sequence, the key
- On the home screen the four knobs are filter, length, delay and reverb
- Naming a patch: a random name, two word knobs, or typed on the keys
- USB audio to your computer at 44.1 or 48 kHz, USB and TRS MIDI in, a sustain pedal (CC 64)

Manual, videos and a playable version in your browser: https://questron5000.github.io/poly5/

## New in 1.4

- POLY5 answers with a new identity, FM-1_9455012. The old one, FM-1_945, has since fallen inside another firmware's range on the FM-1 Firmware Hub. Nothing else changed; installing over 1.3 or older keeps your patches.
- The startup screen shows v1.4.

## New in 1.3

- ARP now opens a page with four dials: KNOB1 the key, KNOB2 the scale, KNOB3 the play mode, KNOB4 the arpeggiator and its style. HOME or ARP leaves it.
- Key and scale: major, minor, harmonic minor, dorian, phrygian, lydian, mixolydian, locrian, major and minor pentatonic, blues. With a scale chosen, every note is moved to the nearest note of the key, from the keys, from MIDI and from the sequence. OFF plays every note as it is. The key is saved with the patch; your older patches load with it OFF.
- The page's keyboard shows the key in blue and its root in white; the notes that sound light up in their synth's colour.
- The play mode POLY is now called SINGLE. The modes are chosen on ARP's page (before: holding ARP).
- GLO works on every page, on what you are looking at: a synth's page re-rolls that page (hold it for the whole synth), an effects page that effect, the sequencer's page the notes of its steps (in key, if a key is set), ARP's page the key and scale. On the home screen it re-rolls all five synths, as before.

## New in 1.2

- LENGTH is an effects page too: turn ALGORITHM past FILTER and it is there, with its dial and the five tails. It is the same value as KNOB2 on the home screen.

## New in 1.1

- Mastering: the compressor now works on single notes as well as chords, and gives back half of what it takes away, so more COMP is denser, not quieter.
- A real limiter, always on: everything is 3 dB louder and held under a ceiling, so chords and unison stay clean. All patches are louder and closer to each other in level.
- The MASTERING page shows two meters, COMP and LIMITER, each with its reduction in dB.
- After an install POLY5 starts on F01, as new (from the install after this one: the firmware that is running when the install starts is the one that notes it). Your patches stay.

## Install

In Chrome or Edge, from the browser: https://questron5000.github.io/poly5/install/

Or as a file, `poly5-1.4.fwsc` (below), from a terminal: `python3 tools/fm1_install.py poly5-1.4.fwsc --yes`.

Package identity: FM-1_9455012. SHA-256 of `poly5-1.4.fwsc`:
`f50975bec4ab0e471cc1758f0b03962ff82e2059e82c5dc164b7eaed3e948b06`

## Safe to try

POLY5 is built on Dinghy 0.5 (zvenson) and uses its updater, update loader, rescue and flash code unchanged.

- Both FM-1 flash chips are accepted: the Puya P25Q80 of older units and the UC25HQ80 of newer ones. Any other chip
  is refused before anything is erased.
- The loader checks the whole package before it writes and verifies every block; the part of the flash that starts
  the FM-1 is never touched.
- Hold OCT- while switching on for the USB rescue. Two crashes while starting lead there by themselves.
- Back to the official firmware at any time with the Firmware Hub.

Tested on one FM-1 (the author's), where an update cut off halfway was resumed and finished. The older or newer flash chip is covered by a test of the chip check, not by a
second device. Installing firmware is at your own risk: keep the cable in until the FM-1 restarts by itself.

## Credits and licence

GPL-3.0. Built on Dinghy by zvenson, which stands on Felucca (Leo Kuroshita, Hügelton Instruments) and SLOOP (isod89).
POLY5 by B. Danos.
