# Cadence algorithms in Actipass

Actipass finds the step frequency (cadence) of every second of walking, running and stair walking, and of
"Other" when it is periodic. Steps are the sum of the cadence over move, walk, run and stairs; the cadence is
also used for slow/fast walking, for the walking MET and for the walk-to-run correction (walking with a cadence
above 150 steps/min becomes running). The algorithm is chosen with the setting **Cadence algorithm**
(`CADALG`, see [Settings](Desktop-App-Manual-Settings#cadence-algorithm)).

| Setting | Status | Method |
|---|---|---|
| `FFT` | **default**, validated | Frequency analysis of the thigh acceleration along the thigh, as in Acti4: the highest peak of the spectrum of a 5 s window after a 1.5-2.5 Hz band-pass (walking) or with an extra 3 Hz high-pass (running). Validated against counted steps in walking and running in Acti4 ([Ingebrigtsen et al. 2013](https://doi.org/10.4172/2165-7556.1000119); see [References](Actipass-References)). Also see [Pellerine et al. 2024](https://doi.org/10.1080/02640414.2024.2419222) detailing inaccuracies at lower and higher cadences compared to previous validation.|
| `Motus` | experimental | Port of the cadence algorithm of the sister project [ActiMotus](https://github.com/actimotus/actimotus): the thigh's angle from vertical swings once per stride; each stride rate is scored by the sum of its first four harmonics in a 4 s window, checked for an octave error and doubled. Range 48-216 steps/min (walking, stairs, other), 120-264 (running). |
| `Wavelet1` | experimental | Wavelet based walking recognition on the vector magnitude ([Straczkiewicz et al. 2023](https://doi.org/10.1038/s41746-022-00745-z)), step range 84-138 steps/min. Independent of the activity types. |
| `Wavelet2` | experimental | As `Wavelet1`, step range 81-174 steps/min. |

## Comparison on free-living data

All four algorithms were run on the same data: three free-living datasets, 32 week-long thigh recordings
(25 Hz), 251 days with 311 h of walking, 40 h of stair walking and 5.2 h of running. There was no step
reference, so seconds within longer walking or running periods were also compared with a time-domain count of
the thigh swings (peaks of the thigh angle, one per stride), mostly where the strides were regular (stride
time varying less than 10%). The count is a check, not a validated reference.

### Summary

| | FFT | Motus | Wavelet1 | Wavelet2 |
|---|---:|---:|---:|---:|
| Walking seconds without a cadence | 0% | 0% | 23% | 23% |
| Stair walking seconds without a cadence | 0% | 0% | 45% | 41% |
| Running seconds without a cadence | 0% | 0% | 98% | 8% |
| Mean walking cadence (steps/min) | 111 | 97 | 109 | 109 |
| Steps per day, relative to FFT | | -10 to -15% | -14 to -21% | -13 to -18% |
| Regular walking >= 100 steps/min: within 10% of the swing count | 98-100% | 99-100% | | 96-99% |
| Regular walking < 80 steps/min: within 10% of the swing count | 0-40% | 93-98% | | 0-8% |
| Regular running: within 5% of the swing count | 59% | 99% | 0% | 95% |
| Walking next to running (jogging?): within 10% of the swing count | 90% | 88% | 50% | 81% |

![Cadence distributions of the four algorithms](images/cadence_algorithms_distributions.png)

The FFT cadence takes only discrete values about 12 steps/min apart (the spikes); the others are continuous.
The wavelet algorithms are not shown for the seconds without a cadence.

### Slow walking: FFT picks a harmonic

FFT cannot report less than about 83 steps/min, and in slow walking it often reports a harmonic of the stride
(1.5x or 2x the cadence). Regular walking within longer walking periods, by swing count:

| Swing count (steps/min) | FFT within 10% | Motus within 10% | FFT ~ 1.5x or 2x |
|---|---:|---:|---:|
| < 70 | 0% | 93% | 81% |
| 70-79 | 40% | 98% | 42% |
| 80-89 | 81% | 99% | 12% |
| 90-99 | 93% | 99% | 1% |
| >= 100 | 98-100% | 99-100% | 0% |

![Slow walking: seconds where FFT reads much higher than Motus](images/cadence_slow_walking_examples.png)

In most of these examples the large swings of the thigh come every 1.6-1.8 s (about 70 steps/min, as Motus); in
some there is a pause or irregular movement.

### Irregular walking: Motus may halve

In short and irregular walking Motus often gives a lower cadence than FFT, sometimes half of it, and the two
agree within 10% in only 62-72% of all walking seconds. Including irregular walking, Motus agrees with the swing
count more often below 100 steps/min and FFT more often from 100 steps/min (Motus halves about 2% of those
seconds). Motus puts 18-27% of the walking time below 80 steps/min; this lowers the mean cadence and changes the
slow/fast walking times (cut-off 100 steps/min) a lot.

### Running and jogging

Neither FFT nor Motus picks a wrong harmonic in running (0.0-0.1% of the seconds); both are within 10% of the
swing count in 99.9% of regular running. FFT is less precise: at 150-159 steps/min, the most common running
cadence, it mostly reads 167 (median +9 steps/min).

![Running: FFT and Motus against the thigh-swing count](images/cadence_running_vs_swing_count.png)

Jogging that is classified as walking: FFT cannot report more than about 155 steps/min there, and sometimes reads
about 120 for jogging at about 170. Motus gets those seconds right, but is wrong in about as many others, so
neither is better there.

### Wavelet algorithms

The wavelet algorithms do not report wrong harmonics, but they miss the cadence in about a quarter of the
walking and 40-45% of stair walking (short periods, low amplitude, cadences outside their range), and
`Wavelet1` in nearly all running. They give 14-21% fewer steps per day than FFT. Where they find a cadence, it
is within 10% of FFT in about 95% of the walking seconds. They also give a cadence in other activities (sitting,
standing, cycling); it is not counted as steps, but the cadence of "Other" and kneeling is used for their MET.

## Recommendation

Use `FFT` (the default for the time being): it is the algorithm that was validated against counted steps in walking and running
([Ingebrigtsen et al. 2013](https://doi.org/10.4172/2165-7556.1000119)). `Motus` is more accurate in slow, regular walking and in running, but it can halve the
cadence in irregular walking and gives fewer steps; the wavelet algorithms miss many steps. The experimental
algorithms need a validation against counted steps (including slow and irregular walking and slow jogging)
before they are used for study results.
