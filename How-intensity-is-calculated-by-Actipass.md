## How intensity (MET) is calculated by Actipass

Actipass gives every second of awake wear time an intensity, and puts it into an intensity class: sedentary
(`INT1`), light (`INT2`, and `INT2_Amb` without standing), moderate (`INT3`) and vigorous (`INT4`; `INT34` is
moderate and vigorous together). Two intensity algorithms are available, chosen with the
[Intensity algorithm](Desktop-App-Manual-Settings#intensity-algorithm) setting:

| Algorithm | How the intensity of each second is found |
|---|---|
| `posture` (default) | A fixed MET value for each activity type (posture or movement), with cadence-based values for walking. |
| `raw+posture` (experimental) | Machine-learning models estimate the energy expenditure from the raw thigh acceleration, with a separate model for each group of activity types. Two versions give the same result: `raw+posture (M)`, computed in Actipass, and `raw+posture (R)`, computed in R (needs R). |

The intensity variables are defined in [Actipass variable definitions](Actipass-variable-definitions#intensity-classes).

## The `posture` algorithm: activity type to MET

Each second gets the MET value of its activity type. The values are based on the
[2024 Adult Compendium of Physical Activities](https://doi.org/10.1016/j.jshs.2023.10.010) (Herrmann et al.,
*Journal of Sport and Health Science*, 2024).

| Activity type | MET | Parameter |
|---|---|---|
| Sleep interval (any activity in a sleep interval) | 0.90 | `MET_SI` |
| Lying still outside bedtime (`LieStill`) | 0.95 | `MET_LieStill` |
| Lying | 1.0 | `MET_Lie` |
| Sitting | 1.3 | `MET_Sit` |
| Standing | 1.55 | `MET_Stand` |
| Moving (standing with movement, no purposeful walking) | 2.0 | `MET_Move` |
| Slow walking (cadence below 100 steps/min) | 2 | `Wlk_Low_MET` |
| Fast walking (100 to 135 steps/min) | 4 | `Wlk_Fast_MET` |
| Very fast walking (135 steps/min or more) | 7 | `Wlk_VFast_MET` |
| Running | 10 | `MET_Running` |
| Stair walking | 8 | `MET_Stairs` |
| Cycling | 7 | `MET_Cycle` |
| Other, without periodic movement (no cadence) | 2 | `MET_Other` |
| Other, with periodic movement (a cadence) | as walking at that cadence | |
| Kneeling (calf accelerometer), without a cadence | 1.55 | `MET_Kneel` |
| Kneeling, with a cadence | as walking at that cadence | |

- **Walking**: with the [Walk MET](Desktop-App-Manual-Settings#walk-met) setting `fixed` (default), walking gets
  the three MET values above by cadence. With `regression`, the MET of each second comes from the height-adjusted
  curvilinear cadence-MET equation of O'Brien et al. (2020), using a height of 170 cm or each person's own height
  (see [Use personal data](Desktop-App-Manual-Settings#use-personal-data)). "Other" with a cadence is treated the
  same way. The cadence thresholds follow Tudor-Locke et al. (2018),
  [How fast is fast enough? Walking cadence (steps/min) as a practical estimate of intensity in adults](https://doi.org/10.1136/bjsports-2017-097628),
  and [Influence of anthropometrics on step-rate thresholds for moderate and vigorous physical activity in older adults](https://doi.org/10.2196/12363).
- **Kneeling** (with a calf accelerometer) is detected after the other activities and replaces them, so the
  activity it replaced is not known. It is treated like "Other": with a cadence it gets the walking MET of that
  cadence, otherwise `MET_Kneel`, 1.55 MET as standing. In the Compendium, static kneeling (20025, 1.3 MET)
  equals standing quietly (07040, 1.3 MET), and kneeling is not a sedentary posture (sitting, reclining or
  lying), so like standing it is put in light physical activity. Kneeling work is often more intense (for
  example scrubbing floors on hands and knees 2.0–6.5 MET, laying tile 3.8 MET), so 1.55 is a cautious value.
- The MET values are [algorithm parameters](Desktop-App-Manual-Settings#met-values) and can be changed in advanced mode.

The result is a continuous MET value for each second (the Thigh Activity Index, TAI).

### Smoothing the thigh activity index, TAI

Without smoothing, the TAI jumps from one fixed MET value to the next at every change of activity type, so each
activity period is a "square wave" of a single intensity. The body does not respond like that. O'Brien et al. (2023)
measured oxygen uptake during and after 6-min treadmill stages of walking and running: it took about 1 to 1.5 min to
reach a steady state, and about 1 to 2 min to return to baseline after stepping stopped, longer for faster stepping.
The intensity of each stage therefore had a trapezoid shape rather than a square wave. A short activity period
(shorter than about 90 s) never reaches its steady-state intensity, and the intensity stays raised for a while
after the activity ends. The paper proposes describing the intensity of activity bouts in this continuous way:

> O'Brien MW, Petterson JL, Pellerine LP, Shivgulam ME, Kimmerly DS, Frayne RJ, Hettiarachchi P, Johansson PJ.
> [Moving Beyond the Characterization of Activity Intensity Bouts as Square Waves Signals](https://journals.humankinetics.com/view/journals/jmpb/6/2/article-p162.xml).
> *Journal for the Measurement of Physical Behaviour* 2023;6(2):162–167. https://doi.org/10.1123/jmpb.2022-0041

The [TAI filter](Desktop-App-Manual-Settings#tai-filter) (off by default) applies this idea. It smooths the TAI with a
first-order exponential filter whose time constant (10 to 120 s) you choose. The smoothed intensity rises gradually
at the start of an activity and decays gradually after it, so very short activity periods and short breaks change
the intensity class less than with the raw square-wave TAI. The filter changes the intensity-class times (`INT1` to
`INT34`) and their bouts, not the activity-type times. With the `raw+posture` algorithm, the estimated energy
expenditure is smoothed in the same way.

### Intensity classes

The TAI (smoothed or not) is put into the intensity classes with these lower limits:

| Class | Lower limit (MET) | Variable |
|---|---|---|
| Sleep | 0 | |
| Sedentary | 0.95 | `INT1` |
| Light | 1.5 | `INT2` |
| Light ambulatory | 1.6 | `INT2_Amb` (light without standing, since standing is 1.55 MET) |
| Moderate | 3.0 | `INT3` |
| Vigorous | 6.0 | `INT4` |

So with the default values: sitting and lying are sedentary; standing, moving, kneeling, slow walking and "Other"
without periodic movement are light; fast walking is moderate; very fast walking, running, stair walking and cycling are
vigorous.

## The `raw+posture` algorithm: posture-specific machine-learning models

> **Experimental:** the `raw+posture` algorithm is experimental. Check its results before you use them, and report
> them as results of an experimental method.

The algorithm has two versions, which use the same features and models and give the same PAEE:

- `raw+posture (M)` is computed in Actipass (MATLAB). Its code is open source:
  [`algorithms/intensityPAEE.m`](https://github.com/Ergo-Tools/ActiPASS/blob/main/algorithms/intensityPAEE.m), with
  the models in `algorithms/IntensityModels.json`.
- `raw+posture (R)` is computed by an R module, which is kept for the development of the models. It needs R; its
  code will be published separately.

The `raw+posture` algorithm combines the activity types of Actipass with the raw thigh acceleration:

1. **Activity detection.** Actipass finds the activity type of each second, as for the `posture` algorithm.
2. **Feature extraction (10 s windows).** The raw triaxial acceleration (X, Y, Z) is split into non-overlapping 10 s
   windows. For each window, features are computed from the vector magnitude (VM = √(X² + Y² + Z²)) and from each
   axis:
   - time-domain features, which describe the movement magnitude, its variability and its temporal correlation:
     mean, standard deviation, signal energy (power), lag-1 autocorrelation, median, median absolute deviation
     (MAD) and percentiles (P10, P25, P75, P90);
   - frequency-domain features from a Fast Fourier Transform, which describe how the movement is spread over
     frequencies: for example spectral centroid, bandwidth, flatness, roll-off frequency, number of dominant peaks,
     power in frequency bands (such as the gait band) and Shannon entropy.

   About 85 features are computed per window; ENMO (Euclidean norm minus one) is computed as well.
3. **Posture-specific regression models.** Each 10 s window gets the most frequent activity type in it. A separate
   machine-learning regression model (MARS, multivariate adaptive regression splines) estimates the energy
   expenditure for each group of activity types:
   - standing and moving,
   - walking and running,
   - stair walking,
   - cycling.

   Separate models handle the non-linear relation between acceleration and energy cost that differs between
   activities: for example, cycling has a much higher energy cost than its thigh acceleration suggests, compared
   with walking on flat ground. The models were trained in a separate study with a treadmill protocol and short
   bouts of various postures.
4. **Fixed values for the other activity types.** Sleep intervals, lying, lying still and sitting get fixed values
   (0.86, 1.0, 0.95 and 1.3 MET); "Other" gets a fixed 0.1 kJ/kg/min (about 1.4 MET). No model was trained on
   kneeling (with a calf accelerometer): a window that is mostly kneeling gets 0.108 kJ/kg/min (1.55 MET) in
   `<ID> - PAEE.bin`, and in the statistics each kneeling second gets the value of the `posture` algorithm
   (`MET_Kneel`, or the walking MET with a cadence) as energy expenditure.
5. **Active seconds in a window without a model.** A window gets the model of its most frequent activity type, so
   a few seconds of standing, moving, walking, stairs, cycling or "Other" in a window that is mostly sitting,
   lying or sleep have no estimate of their own. From version 2026.11.7 they get the value of the `posture`
   algorithm for their activity type (walking and "Other" by cadence) as energy expenditure; before, they had
   no intensity class (about 0.3-0.5% of the awake time was missing from the intensity-class times).

The result is an energy expenditure per 10 s window in kJ/kg/min, called `paee` in the outputs (saved per
participant in `<ID> - PAEE.bin`, see [Actipass project folder structure](Actipass-project-folder-structure)). Each
second gets the PAEE of the 10 s window it lies in (before version 2026.11.7, the PAEE of the nearest window start,
so that intensity times can differ slightly from earlier versions). The per-second values can be smoothed with the TAI filter, and is put into the intensity classes with the same MET cut-offs
as above, using 1 MET = 1 kcal/kg/h = 0.0697 kJ/kg/min: sleep 0.86, sedentary 0.95, light 1.5, moderate 3 and
vigorous 6 MET. `INT2_Amb` is not a separate class with this algorithm. With
[Individual RMR for raw+posture](Desktop-App-Manual-Settings#individual-rmr-for-rawposture), 1 MET is each person's
own resting metabolic rate instead.

`raw+posture (M)` adds about 1-2 s of processing time for a 7-day recording. `raw+posture (R)` needs a 64-bit
installation of R and takes longer. See
[Intensity algorithm](Desktop-App-Manual-Settings#intensity-algorithm).

## Where the per-second values are saved

The MET value (`posture`) or `paee` value (`raw+posture`) of each second is not in the result tables, but it is in
the epoch-level time series saved with **Save epoch level time series** when the statistics are generated (column
`MET` or `paee`). See [Statistics](Desktop-App-Manual-Statistics#run).
