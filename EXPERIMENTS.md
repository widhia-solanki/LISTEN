# LISTEN pilot methods

Team LISTEN, 13 December 2026. [View the measurements](trials.csv) or [open the explorer](index.html).

## Design

We recorded audio and acceleration on separate phones. We matched streams by trial ID and used the central ten seconds from each independently. There is no sample-level timing claim. Each trial has one mono 48 kHz, 24-bit WAV and a three-axis acceleration export sampled at about 122 Hz. The dataset contains 60 distinct audio streams and 60 distinct sequences of XYZ values.

| Experiment | Conditions in recording order | Trials |
|---|---|---:|
| FAN, table fan | 00 off, 01–04 speed settings, 05 off again | 18 |
| SG, Silent Guardian | 00 fan on in quiet, 01 on with tone, 02 fully stopped with tone, 03 stopped in quiet, 04 restarted in quiet | 15 |
| TM, trimmer | 00 off, 01–02 speed settings | 9 |
| RF, refrigerator | 00 door closed, 01 door open | 6 |
| WM, washing machine | 00 off, 01 on, 02 spinning, 03 off again | 12 |

Each condition has repeats R1, R2 and R3. The team supplied the operating labels. We interpret WM_02 as the spin stage. Refrigerator door position does not establish compressor state. Speed numbers indicate settings rather than RPM. We used the corrected washer exports. We excluded the tone stimulus and a redundant copy of WM_00_R3 from the counts.

## Reading trials.csv

- **vibration_rms_m_s2** measures vibration at the phone. Subtract each axis mean, sum the three population variances and take the square root. The result depends on placement and how vibration reaches the phone.
- **audio_dBFS** equals 10 times the base-10 logarithm of the variance of full-scale-normalised samples. It describes recorded level. We did not calibrate sound pressure.
- **band_438_442_percent** gives the fraction of audio power around the external tone, expressed as a percentage. We used Welch’s method with one-second Hann windows, 50% overlap and 1 Hz bins. Sum 438 through 442 Hz inclusive and divide by the sum from 20 Hz to Nyquist. A higher fraction can reflect a quieter background.
- **peak_430_450_Hz** gives the largest spectral magnitude in that band for the six controlled tone trials. We used the full ten-second mean-centred audio segment with a Hann window and a 0.1 Hz Fourier grid. Blank cells mean this targeted check did not apply.
- **note** records review flags. A spread above 12 dB between the loudest and quietest one-second blocks is a review heuristic. A changing sound can be genuine.

## Controlled comparison

We kept the separate tone playing with the fan running (SG_01) and fully stopped (SG_02). In each group we took the median of the three RMS readings. The relative reduction equals 100 × (1 − 0.0108941 / 0.2195191), or 95.0% to one decimal place. The peak stayed within 440.0–440.1 Hz across all six trials. With the fan stopped in quiet (SG_03), median vibration was 0.0106 m/s². A comparison of individual repeats matches their repeat numbers only. They are separate recordings.

## Limits

The three FAN_05 readings labelled off retained high vibration for reasons we cannot resolve from the files. We excluded them as a stopped reference. SG_04_R3 also showed higher restart vibration than the other two repeats. The table retains all observations.

This pilot tests feasibility. We did not test mechanical faults or estimate predictive accuracy. Future evaluation should separate entire sessions across days and placements before comparing audio alone, vibration alone, both sensors and the follow-up check. We will count false alerts, missed controlled changes and requests to retry.

## Tools

We analysed the recordings with [NumPy](https://numpy.org/) and [SciPy](https://scipy.org/). The accelerometer protocol uses [phyphox](https://phyphox.org/experiment/acceleration-without-g/). No site visitor needs to grant sensor access.

