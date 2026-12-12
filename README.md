# LISTEN — A Silent Guardian for everyday appliances

**Smart Living · Round 1 concept · PDEU, Gandhinagar**

Is it the fan, or just the room? LISTEN proposes a ten-second appliance check using the sound and vibration sensed by an Android phone.

[Try the interactive demo](https://widhia-solanki.github.io/LISTEN/) · [Read the proposal](https://widhia-solanki.github.io/LISTEN/idea.html) · [Experiment protocol](EXPERIMENTS.md) · [Blank data log](trials.csv)

## Try the concept

Open the demo link above. Choose **Room noise** and run the fan-off check. Then choose **New rattle** and repeat the scan. The responses are available in English, Hindi and Gujarati.

The website is an interactive illustration. All waveforms and decisions are scripted. No audio, motion, personal data or live inference is used by the demo. The Android model and physical validation are future work.

## Proposed phone workflow

1. Learn the same fan at a familiar speed using three readings from one stable placement.
2. Compare sound frequency bands and vibration energy with that reference. Reject weak or disturbed readings.
3. When a sound persists, compare with the fan fully stopped. Recheck a repeated change under the same conditions before recommending inspection.
4. Keep features and history locally and discard raw consumer audio after analysis.

A reference cannot certify safety. Normal speed changes and ambient sounds are experimental controls, not mechanical failures. No accuracy or repair savings are claimed.

## Design principle

Technology should protect people without constantly disturbing them. It should understand when to observe, when to intervene and when to stay silent.

