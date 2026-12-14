# LISTEN

**Is it the fan, or just the room?**

Smart Living, Round 1 · PDEU, Gandhinagar

[Explore the pilot](https://widhia-solanki.github.io/LISTEN/) · [Read the proposal](idea.html) · [Review the methods](EXPERIMENTS.md) · [Download all 60 measurements](trials.csv)

A new noise near a table fan can be hard to place. LISTEN would use an Android phone’s microphone and accelerometer to compare a fan with its own reference at a familiar speed. If a noise persists, a second check after the blades stop could point the owner towards another source in the room.

## What we recorded

On 13 December 2026, we captured 60 pairs of sound and vibration recordings under 20 conditions. We used two phones with separate clocks. The website displays measurements from those recordings and runs offline. Open index.html in a browser to explore the results.

In the Silent Guardian experiment, we kept a separate 440 Hz tone playing through three trials with the fan running and three with it fully stopped.

| State | Trials | Median vibration RMS | Peak in 430–450 Hz band |
|---|---:|---:|---:|
| Running with tone | 3 | 0.2195 m/s² | 440.0 Hz |
| Stopped with tone | 3 | 0.0109 m/s² | 440.0–440.1 Hz |

Median vibration fell by **95.0%**. The tone remained in all six recordings. Select Trial 1, 2 or 3 on the website to inspect the readings behind the comparison.

We kept three separate fan trials labelled off in the dataset and flagged them because vibration remained high. This ambiguity is one reason a consumer app should allow an inconclusive result.

## What remains a proposal

A future on-device model would learn the usual sound and vibration of one fan and explain changes in plain language. The next test is simultaneous capture on one phone. We will compare audio alone with both sensors and the stopped-fan check across new sessions. We have no labelled mechanical faults or accuracy estimate.

We share derived measurements only. Household audio and original sensor logs remain private. The team collected the recordings and supplied the condition labels. We used AI assistance to prepare analysis code, the website and submission materials.

