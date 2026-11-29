# TB 1176

A VST 2.4 plugin of the **UREI 1176LN Peak Limiter** for **Mac OS X 10.8.5 Mountain Lion** (64-bit Intel),
for Pro Tools 11 through Blue Cat PatchWork. Personal, non-commercial use.

Built from two of the user's drawings (in `Docs/`):

- **Rev D**: S/N suffix "D", dated 1-9-70 (serials 1239-2331)
- **Rev F**: the 3-15-73 drawing, updated through later changes to S/N suffix "K"

## Front panel (left to right, as on the user's photo)

| Control | What it does |
|---|---|
| **INPUT** | Dial marked inf 48 36 30 24 18 12 6 0 (dB of attenuation). Sets how hard the FET is driven, so it sets the amount of limiting. |
| **OUTPUT** | Same dial. Make-up gain only (the side chain is fed from before it). |
| **ATTACK** | 1 to 7 (7 fastest: 800 us to 20 us). Fully down clicks **OFF**: gain reduction off, the unit as a line amp. |
| **RELEASE** | 1 to 7 (7 fastest: 1.1 s to 50 ms). |
| **RATIO** | 20 / 12 / 8 / 4 latching buttons. **Option-click** (Alt-click) any of them for **all buttons in**. |
| **METER** | GR / +8 / +4 / OFF. The backlit VU shows gain reduction, or the output with 0 VU at +8 or +4 dBu. OFF turns the meter lamps and needle off (not the audio). |

## Plugin strip

- **REVISION D / F / G** (slide switch, lamp lit over the engaged position)
  - **D**: the "T" attenuator into the UTC 0-12 input transformer; class A line amp (2N3053) into the UA-5002
  - **F**: the same input transformer; push-pull class AB line amp (the 1109-style amp) into the 163-12614
  - **G**: the Rev F drawing exactly as drawn: the IC2 balanced op-amp input (no input transformer), class AB line amp
- **MODE MONO / STEREO / DUAL MONO**
  - MONO: both inputs summed into one unit, its output on both sides
  - STEREO: two units with their gate storage tied together, like two 1176s on the J1 stereo interconnect (the louder side drives both)
  - DUAL MONO: two independent units
- **BYPASS**: this plugin only (never the host's bypass, so PatchWork is unaffected). Dry is delayed by the plugin's latency so it lines up. Presets leave it alone.
- **PRESETS**: SAVE, then a slot; type a name (up to 40 characters) and press Return. Click the readout to rename the preset in use.
- Readout: the last control touched, in words.

## How it's modelled

Everything runs at 4x the host rate (latency 40 samples, reported to the host).

1. **Input**: Rev D/F transformer (LF core saturation, wide bandwidth); Rev G op-amp (clips at its rails).
2. **FET gain reduction** (Q1, BF245A / UREI 13-0027): R6 27K into the FET's channel, a voltage divider.
   The channel conductance follows the gate voltage, exponential just above pinch-off and square-law
   further on. That is why the ratios hold steady over the first 15-20 dB of reduction and soften past that. The LN
   circuit's gate feedback (about half the drain signal) cancels most of the FET's 2nd harmonic; the
   remainder is left in.
3. **Preamp** Q2-Q4: gain 1 + R21/R14 (Rev F, 42.7) or 1 + R15/R84 (Rev D, 38.8), from the drawings.
4. **Side chain** from the preamp output: the RATIO tap on R26/R25/R24/R2/R23 (56K/68K/56K/56K/47K), the
   GR control amp, the CR3/CR4 voltage doubler (C19/C20), a threshold per ratio (the R42-R44 bias network),
   ATTACK into the gate storage, RELEASE back to the Q bias. Feedback limiting: the reduced signal is what
   is measured.
5. **OUTPUT**, then the **line amp**: Rev D class A (soft, asymmetric, 2nd-harmonic rich, about +23 dBu
   before clipping) or Rev F/G class AB (a trace of crossover, about +27 dBu before clipping), then the output
   transformer (Rev D's UA-5002 with a touch more low end).

The revisions are level-matched at small signals, so the switch compares character rather than loudness.

### Measured (tests)

- Calibration (0 dBu in, both dials at 12 o'clock, attack OFF): +1.1 dBu out on every revision (the
  calibration procedure's +1 VU)
- 20:1 at the same settings: about 9.4 dB of gain reduction (the procedure's 10 dB)
- Ratios measured near 10 dB of reduction: 4.5 / 8.4 / 12.6 / 20.8
- Driven to +19 dBu out: Rev D 2.9 % THD (mostly 2nd harmonic), Rev F/G 0.6 %
- Response (attack OFF): Rev F/G within 0.7 dB from 20 Hz to 20 kHz; Rev D about +0.6 dB at 40 Hz
- CPU: about 3 % of one core for stereo at 44.1 kHz on the test machine

## Estimates (named constants in `Source/DSP/Limiter1176.cpp`, to tune by ear)

| Constant | Value | Notes |
|---|---|---|
| `kBeta`, `kVp`, `kNVt` | 2.8 mA/V², -1.2 V, 0.04 V | BF245A |
| `kRestLossDb` | 1 dB | Q bias: the FET just conducting (calibration procedure) |
| `kLambda` | 0.47 | LN gate feedback (0.5 cancels the FET's 2nd harmonic fully) |
| `kKg`, `kKgr` | 0.10, 6.1 | storage-to-gate scaling, GR amp gain: these set where limiting starts |
| `kVth[]` | 1.15 / 3.82 / 6.8 / 12.7 | threshold per ratio, set so the slopes are 4 / 8 / 12 / 20 |
| all buttons in | tap x2, `kAllLambda` 0.38, `kAllOverU` 0.9, `kAllAttack` 0.6 | the shorted bias network: more reduction, more distortion, quicker attack |
| `kInStepUp` | 1.6 | input transformer step-up (and Rev G's level match) |
| line amps | D: +13 / -10 V ceilings, `kH2D` 0.0006; F: 19 V, crossover 0.03 | |
| output transformers | D: +1 dB shelf below 70 Hz; saturation amounts 0.03 / 0.02 | |
| attack / release ranges | 20-800 us, 50 ms-1.1 s | UREI specification |
| `kVoltsPerUnit` | 8.72 V | 0 dBFS sine = +18 dBu |

## Install (Mac OS X 10.8.5)

1. GitHub: **Actions** -> the latest run -> **Artifacts** -> `TB-1176-mountain-lion-vst`, download.
2. Unzip twice to get **TB 1176.vst**.
3. Copy it to `/Library/Audio/Plug-Ins/VST/`.
4. Rescan in Blue Cat PatchWork.

GitHub has no 10.8 machines: the build is checked to declare Mac OS X 10.8.5 as its minimum and to link
only 10.8-era system libraries, but the first load on the real Mac Pro is the real test.

## Build and tests

- `make -C Tests run` (DSP tests, demo WAVs in `Tests/renders`) and `make -C Tests vst-run` (the plugin in a
  mini VST host), C++98, on Linux or a Mac. `make -C Tests asan` runs both under the sanitizers.
- `scripts/build_vst_mac.sh` builds and checks the bundle on macOS. CI (`.github/workflows/build.yml`) runs the
  tests, builds on GitHub's Intel Mac, drives the panel offscreen and publishes screenshots to the
  `gui-preview` branch.

The panel is an original drawing laid out like the user's photo; the TB electronic logo replaces the
maker's logo. No manufacturer artwork or photos are in this repository.
