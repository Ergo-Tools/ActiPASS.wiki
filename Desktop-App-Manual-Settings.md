# Settings

The **Settings** page sets how Actipass processes the accelerometer data and how it generates statistics. The
processing is the same as in the classic Actipass GUI: the settings on this page are the settings of the classic
**Edit -> Advanced Settings** dialogs, grouped into sections.

<img width="850" alt="image" src="https://github.com/user-attachments/assets/505c0028-c210-47cf-9792-cdd4c87c3c92" />

 **Header:** the page title, the tabs, the licence and the ProPASS mode check box; under them the project line

The header at the top of the page stays in view while you scroll. Its first row has the page title, the tabs, the
licence and the **ProPASS mode** check box (see [Mode](#mode)); the line under it shows the open project, a link to
its settings file and **Save as defaults for new projects** (see [Project settings](#project-settings)). The
sections are in five tabs:

| Tab | Sections |
|---|---|
| **Processing** | [Processing](#processing), [Auto trimming and non-wear](#auto-trimming-and-non-wear), [Automatic time-in-bed](#automatic-time-in-bed) |
| **Trunk & calf** | [Trunk processing](#trunk-processing), [Calf processing](#calf-processing) |
| **Quality & figures** | [Quality check thresholds](#quality-check-thresholds), [Figures and output](#figures-and-output) |
| **Statistics** | [Statistics options](#statistics-options), [Bouts](#bouts) |
| **Parameters** | [Algorithm parameters](#algorithm-parameters) |


A number next to a tab name is how many settings of that tab differ from the Actipass defaults and are in use.
Settings that are not used now (for example the trunk settings while the trunk accelerometer is off, or a setting
that is hidden by another one) are not counted: they keep their values in the project and apply again when they
are used. A tab with only such changes shows a dot instead of a number; hover over the tab to see the counts, and
the section of a turned-off accelerometer says how many of its settings differ from the defaults. The tab bar stays
at the top while you scroll, and the arrow keys move between the tabs when one has the focus. The app opens the
tab you used last; links from other pages (for example **Statistics options…** on the Statistics page) open the
right tab.

**Contents** (by tab, section and setting)

- **Page header**
  - [Project settings](#project-settings): [Save as defaults for new projects](#save-as-defaults-for-new-projects)
  - [Mode](#mode): [Licence](#licence) · [ProPASS mode](#propass-mode)
- **Processing** tab
  - [Processing](#processing): [Auto flip/rotation](#auto-fliprotation) · [Auto trim](#auto-trim) · [Calibration method](#calibration-method) · [Add autocalibration data to the calibration file](#add-autocalibration-data-to-the-calibration-file) · [Thigh reference position](#thigh-reference-position) · [Lying algorithm](#lying-algorithm) · [Sleep algorithm](#sleep-algorithm) · [Time-in-bed algorithm](#time-in-bed-algorithm) · [Cadence algorithm](#cadence-algorithm) · [Seated transport detection](#seated-transport-detection) · [Intensity algorithm](#intensity-algorithm)
  - [Auto trimming and non-wear](#auto-trimming-and-non-wear): [Trim filter: ignore non-wear shorter than](#trim-filter-ignore-non-wear-shorter-than) · [Trim filter: minimum active period](#trim-filter-minimum-active-period) · [Trim filter: buffer](#trim-filter-buffer) · [Non-wear correction for time-in-bed](#non-wear-correction-for-time-in-bed)
  - [Automatic time-in-bed](#automatic-time-in-bed): [Max upright time within time-in-bed](#max-upright-time-within-time-in-bed) · [Minimum time in bed](#minimum-time-in-bed) · [Very long sit time in time-in-bed](#very-long-sit-time-in-time-in-bed)
- **Trunk & calf** tab
  - [Trunk processing](#trunk-processing): [Trunk reference position](#trunk-reference-position) · [ForceSync (skip trunk data if synchronisation fails)](#forcesync-skip-trunk-data-if-synchronisation-fails) · [Merge non-wear with thigh](#merge-non-wear-with-thigh) · [Save trunk angle data](#save-trunk-angle-data) · [Try to correct orientation](#try-to-correct-orientation)
  - [Calf processing](#calf-processing): [Calf reference position](#calf-reference-position) · [ForceSync (skip calf data if synchronisation fails)](#forcesync-skip-calf-data-if-synchronisation-fails) · [Merge non-wear with thigh](#merge-non-wear-with-thigh-1) · [Try to correct orientation](#try-to-correct-orientation-1) · [Too much kneeling warning above](#too-much-kneeling-warning-above)
- **Quality & figures** tab
  - [Quality check thresholds](#quality-check-thresholds): [Valid duration](#valid-duration) · [Minimum walking](#minimum-walking) · [Maximum 'other'](#maximum-other) · [Maximum stair walking](#maximum-stair-walking) · [Sleep interval check](#sleep-interval-check)
  - [Figures and output](#figures-and-output): [Visualizations](#visualizations) · [Generate pie charts](#generate-pie-charts) · [Show diary comments in figures](#show-diary-comments-in-figures) · [Histogram: minimum day duration](#histogram-minimum-day-duration) · [Histogram bin size](#histogram-bin-size)
- **Statistics** tab
  - [Statistics options](#statistics-options): [Treat diary time-in-bed as leisure](#treat-diary-time-in-bed-as-leisure) · [TAI filter](#tai-filter) · [Walk MET](#walk-met) · [Use personal data](#use-personal-data) · [Individual RMR for raw+posture](#individual-rmr-for-rawposture)
  - [Bouts](#bouts): [Bouts](#bouts-1) · [Bout variables](#bout-variables) · [Bout threshold](#bout-threshold) · [Bout break](#bout-break)
- **Parameters** tab
  - [Algorithm parameters](#algorithm-parameters): [Resampling and filter](#resampling-and-filter) · [Reference positions](#reference-positions) · [Minimum bout lengths](#minimum-bout-lengths) · [Thresholds](#thresholds) · [MET values](#met-values)

Each setting shows its label, its control and a one-line help text; its **?** opens the setting's full description on
this page. When a setting differs from the Actipass default, a coloured bar appears next to it with **changed (default: …)**. Each section has a
**Restore defaults (n)** link that sets the changed settings of that section that are shown back to the Actipass
defaults.

Some sections only appear when they are used:

- **Automatic time-in-bed** appears only when **Time-in-bed algorithm** is `auto1` or `auto2`.
- **Trunk processing** and **Calf processing** appear only when the trunk or calf accelerometer is turned on, on
  the [Data page](Desktop-App-Manual-Data#trunk-and-calf-accelerometers); otherwise the **Trunk & calf** tab says
  that they are off.

The settings of the [Data page](Desktop-App-Manual-Data) (ID format, orientation, trunk and calf files) and the
choices made for each statistics run ([Statistics page](Desktop-App-Manual-Statistics#statistics-generation)) are
described on those pages.

> 
<img width="813" alt="image" src="https://github.com/user-attachments/assets/2ad42777-17bc-45ba-8c32-6b555dbf6995" />

 **Settings:** the Processing tab with two changed settings (coloured bar and "changed (default: …)" text), counted on the tab and in **Restore defaults (2)**

## Project settings

Settings belong to the project. Each project keeps its own settings, and every batch uses the settings of its
project. The line under the page header shows the project's name; its **settings file** link opens the folder
where the settings are saved (hover over it to see the full path):

- `<project folder>\ProjectSettings\Actipass_UI.conf`: the settings on this page and the Data page.
- `<project folder>\ProjectSettings\AktDetect_UI.conf`: the [algorithm parameters](#algorithm-parameters).

Both are the same JSON files that the classic Actipass GUI uses. Change them through this page only: it is
strongly recommended not to modify, delete, rename or move files and folders within the project folder. See also
[Actipass project folder structure](Actipass-project-folder-structure).

What you see depends on the state of the project:

- **No project open:** the page shows your default settings for new projects, read only. Open a project on the
  [Project page](Desktop-App-Manual-Project#open-a-project) to change settings.
- **A project without settings of its own** (for example a new project, or a project made with an older version):
  the project starts with your defaults for new projects. The first change you make, or the first batch, saves
  them to the project.
- **A project with its own settings:** every change is saved to the project at once. There is no separate
  save button.
- **A batch is running:** the settings are read only until the batch has finished (a warning under the header
  says so).

### Save as defaults for new projects

**Save as defaults for new projects** (in the line under the page header) makes the settings and algorithm parameters of the open project your
defaults. New projects start with them. They are saved in your user settings folder
(`%APPDATA%\Actipass\Actipass_UI.conf` and `AktDetect_UI.conf`), so they also become the settings of the classic
Actipass GUI. Actipass asks you to confirm first.

> **Note:** **Restore defaults** always restores the built-in Actipass defaults, not your own defaults for new
> projects.

## Mode

The licence and the **ProPASS mode** check box are at the right of the page header. More details about the licence are on the
[About page](Desktop-App-Manual-About#licence). How to get a licence is described in
[Actipass User Guide: Licensing](Actipass-User-Guide#licensing). See also [License agreement](License-agreement) and
[Renew an existing license](Renew-an-existing-license).

Actipass has a functionality-limited evaluation mode, and two licensed modes of operation. The recommended
"ProPASS" mode is where all algorithm options are set to ProPASS defaults. An "Advanced" mode also exists where
algorithm options can be altered. Run Actipass in ProPASS mode unless the developers advise otherwise.

> 
<img width="589" alt="image" src="https://github.com/user-attachments/assets/a5c4434f-1f49-40be-9584-ebb49f1fdf64" />

 **Mode:** the licence and the ProPASS mode check box at the right of the page header

### Licence

The licence decides which modes you can use:

| Licence shown | What it means |
|---|---|
| **Evaluation mode (not licensed)** | No valid licence was found (no licence, wrong computer or an expired licence). ProPASS mode is always on, and a batch can have at most 10 files. |
| **ProPASS licence** | ProPASS mode is always on. The check box is greyed out (its tooltip starts with **Always on with a ProPASS licence.**). |
| **Advanced licence** | You can turn ProPASS mode on and off for each project. |

A licence is valid for two years. It is the same licence as for the classic Actipass GUI.

### ProPASS mode

The **ProPASS mode** check box shows whether Actipass runs in ProPASS mode (as the **"ProPASS Mode"** check box of
the classic GUI, see [Start new Actipass project](Actipass-User-Guide#start-new-actipass-project)). In ProPASS mode
all settings and algorithm parameters are the ProPASS defaults. The defaults of a new installation have ProPASS
mode on.

In ProPASS mode most settings are locked (greyed out, with the text **Locked in ProPASS mode.**), and a line under
the page header says which settings can still be changed (the same text is the check box's tooltip). The following
settings stay editable (marked `propass` in the app's settings list):

- **ID format** and **ID length** ([Data page](Desktop-App-Manual-Data#subject-ids-and-orientation))
- **Inside-out (flipped)** and **Upside-down (rotated)** of the thigh accelerometer
  ([Data page](Desktop-App-Manual-Data#subject-ids-and-orientation))
- **Visualizations** ([Figures and output](#figures-and-output))
- **Intensity algorithm** ([Processing](#processing))
- all choices of the [Statistics page](Desktop-App-Manual-Statistics#statistics-generation): **Table format**,
  **Valid day criteria**, **Days to generate stats for**, **Day selection**, **Stat domains**, **Diary matching**
  and **File exclusion**

The chosen files and folders (thigh, trunk and calf accelerometer folders, diary, calibration file) are also kept.

**Turning ProPASS mode on** (Advanced licence only): Actipass asks you to confirm. It then sets all other
settings and all algorithm parameters of the project back to the Actipass defaults and locks them. Before it
does so, it keeps a copy of the project's own settings in the `ProjectSettings` folder:

- `Actipass_UI.beforeProPASS.conf` (settings)
- `AktDetect_UI.beforeProPASS.conf` (algorithm parameters)

**Turning ProPASS mode off** restores the project's own settings from these files and then deletes the files.
Changes you made in ProPASS mode to the settings that stay editable (listed above) are kept.

> **Note:** The trunk and calf settings on the Data page are not in the list above, so ProPASS mode sets them back
> to the defaults (trunk and calf accelerometers off).

## Processing

General processing options of the thigh accelerometer data. They apply when a batch is processed: to apply a
change to files that were already processed, process them again.

### Auto flip/rotation

Lets Actipass find and correct orientation problems of the thigh accelerometer: a device worn inside-out
(flipped) or upside-down (rotated) compared to the
[default orientation](Actipass-accelerometer-default-orientations).

| Choice | Meaning |
|---|---|
| `force` | Actipass finds the orientation for each worn period (from walking for upside-down, from sitting for inside-out) and corrects the data. |
| `warn` | Actipass finds the orientation and reports it in the QC table and the warnings, but processes the whole file with the orientation set on the Data page (**Inside-out (flipped)**, **Upside-down (rotated)**). It warns when the found orientation does not match. |

Default: `force`.

In both modes, a 90 degree rotation of the device is always corrected (only in worn periods of at least one day
with more than 2 minutes of walking). When Actipass cannot decide (no walking or sitting, or a tie), it uses the
orientation set on the Data page. Even though Actipass has in-built orientation detection, setting the orientation
on the Data page helps in cases where orientation detection is difficult (for example too short measurements); see
[Adding accelerometer files](Actipass-User-Guide#adding-accelerometer-files). The time found flipped and rotated is listed in the QC table (`TimeFlip`, `TimeRot`,
`TimeRot90`).

### Auto trim

How non-wear time at the beginning and end of a measurement is trimmed (cut away) before the data are analysed.

| Choice | Meaning |
|---|---|
| `nodiary` | Trim the beginning and the end, except an end that the diary fixes with a `Start` or `Stop` event. Without a diary, both ends are trimmed. |
| `force` | Always trim both ends, also when the diary has `Start`/`Stop` events. |
| `off` | Never trim. |

Default: `nodiary`.

How the trimming works is set in the [Auto trimming and non-wear](#auto-trimming-and-non-wear) section. The trimmed time is listed in the QC table
(`TimeTrim(h,h)`, `trimStart`, `trimEnd`).

### Calibration method

How the accelerometer data are calibrated (scale and offset of each axis).

| Choice | Meaning |
|---|---|
| `auto` | Auto-calibration of each file, with the [auto-calibration algorithm by van Hees et al.](https://doi.org/10.1152/japplphysiol.00421.2014) If auto-calibration fails and the [device calibration file](Desktop-App-Manual-Diary-and-calibration#device-calibration-file) has values for the device, those are used instead. |
| `file` | Use the values for the device (by device ID) from the device calibration file. When the file has no values for the device, auto-calibration is used. |
| `off` | No calibration. |

Default: `auto`.

WAV files are assumed to be calibrated already: auto-calibration is skipped for them.

### Add autocalibration data to the calibration file

When on, the auto-calibration results of the batch (scale and offset per device) are written to the device
calibration file. When no calibration file was chosen, they are saved as `Autocal_data.csv` in the batch folder.

Default: on.

Even though the device calibration file is optional, it is strongly recommended that you specify one. If the file
does not exist, Actipass creates it and adds the device specific calibration data found by auto-calibration. Use the
same device calibration file for all batches: it then collects calibration values for all your devices, which helps
when auto-calibration of a short or inactive measurement fails. See
[Actipass diary and device calibration](Actipass-User-Guide#actipass-diary-and-device-calibration).

### Thigh reference position

How the individual reference position (the orientation of the thigh accelerometer during upright standing, used as
the zero-reference of the thigh anterior-posterior angle) is found. It is found for each day automatically or via a special "Ref" diary events. Read original [Skotte et al. article](https://doi.org/10.1123/jpah.2011-0347) for how individual reference positions are used to distinguish between walking, stair-walking and cycling.

| Choice | Meaning |
|---|---|
| `auto1` | Actipass detects activities with the default (first day) or previous day's reference position using Acti4 algorithm, finds walking, and takes the reference position from the walking periods. If none is found, it falls back to `auto2`. |
| `auto2` | Takes the reference position from the walking periods found by the orientation check ([Auto flip/rotation](#auto-fliprotation)). If none is found, it keeps the previous day's reference position, or falls back to `auto1` when there is none. |
| `diary` | Uses the standing reference times given with `Ref` events in the [diary](Actipass-diary-file-format): Actipass looks for a still standing period near each time. If none is found, it falls back to `auto1` or to the previous day's value. |
| `default` | Always uses the default reference position (algorithm parameter `VrefThighDef`). |

Default: `auto1`.

The `auto1` method uses the activity detection (Acti4 algorithm itself) to find the walking that
gives the reference position (hence has a cyclic dependency). To start, the activity detection assumes the default reference 
position on the first day and the previous day's reference position on later days. This starting value has little effect on 
finding the walking for most cases. However, if a participant's true reference-position differs significantly from the defaults, 
the `auto1` method can lead to a non-detection or a misclassification of walking. The `auto2` method finds the walking based on periodicity detection of VM (frequency spectrum (FFT) in the orientation check), without the activity detection (albeit with less accuracy). Then based on such walking segments, an individual zero-reference-position is estimated (based on the median anterior-posterior thigh angle). `auto1` is the established method, taken from the original Acti4 software. If it gives implausible reference positions for some participants, or the QC shows too much `Stair`, `Other` or similar activity, try reprocessing with `auto2`as the default. Both methods, when no walking is found on a day, keep the previous day's reference position (a valid one is better than a new estimate), and fall back to the other method when there is no previous position (and a warning is given). A reference position outside the expected limits (`VrefThighMin`, `VrefThighMax`) gives an "abnormal" warning. The reference position used for each day is listed in the daily QC table (`refPosInfo`, for example `a1:[12.30, 4.50]`; a1 refers to `auto1`).

### Lying algorithm

How lying is told apart from sitting. A thigh accelerometer alone cannot tell lying from sitting directly: `algA`
and `algB` look for rotations of the thigh (lying on the side) within sitting periods. The thigh-rotation method
and its validation are described in Hettiarachchi et al. (2021),
[Validity of a Non-Proprietary Algorithm for Identifying Lying Down Using Raw Data from Thigh-Worn Triaxial
Accelerometers](https://doi.org/10.3390/s21030904) (see [Actipass References](Actipass-References)).

| Choice | Meaning |
|---|---|
| `auto` | `algA` for ActivPAL and ActiGraph files, `algB` for all other files. |
| `algA` | A sitting period is lying if the thigh rotation angle (20 s moving average) rises above 65° and falls back below 64° at least once in it. |
| `algB` | As `algA`, with extra checks against false positives: only sitting periods longer than 30 s; a rotation counts when the angle rises above 65° and falls back below 66° no sooner than 5 s later; the period is lying if at least one rotation happens with little movement (75th percentile of the acceleration SD below 0.01 g), or if there are more than 5 rotations. A sitting period longer than 20 min without rotation but with very little movement (75th percentile of SD below 0.004 g) is also lying. |
| `trunk` | Uses the trunk accelerometer to decide lying (needs a trunk accelerometer, see [Trunk processing](#trunk-processing)). |
| `diary` | All sitting during diary `Night`, `Bed` or `bedtime` events is classified as lying. The **Time-in-bed algorithm** is then also `diary`. |
| `off` | No lying detection: sitting and lying are reported together as `SitLie` (shown as "Sit/Lie" in figures); `Lie` and `Sit` are empty (NaN) in the daily QC table and the statistics (since 2026.12.5). `auto1` and `auto2` time-in-bed and the `InOut-Bed` sleep algorithm are not available. |

Default: `auto`.

### Sleep algorithm

How sleep is found. Sleep is always found within times-in-bed, so it needs a **Time-in-bed algorithm** other than `off` (with `off`, the sleep algorithm is `off` too). Sleep is found using the algorithm [described in the article by Johansson et al](https://doi.org/10.1111/jsr.13725).

| Choice | Meaning |
|---|---|
| `In-Bed` | Runs the sleep algorithm on sitting and lying within each time-in-bed. |
| `InOut-Bed` | As `In-Bed`, and also finds sleep in lying periods outside time-in-bed (reported as "LieStill"). Needs a lying algorithm (`auto`, `algA`, `algB` or `trunk`): with diary lying all lying is in the time-in-bed. |
| `diary` | The whole diary time-in-bed counts as sleep. Choosing it sets the **Time-in-bed algorithm** to `diary` too. |
| `off` | No sleep detection. |

Default: `In-Bed`.

The sleep interval (from the first to the last sleep in a time-in-bed) is used in the
[ProPASS daily validity criteria](ProPASS-daily-validity-criteria) and in the **Sleep interval check**
([Quality check thresholds](#quality-check-thresholds)).

### Time-in-bed algorithm

How times-in-bed are found. In Actipass, **time-in-bed** (earlier called "bedtime") is the time spent in bed, the
period from going to bed to getting up, comparable to the
["primary lying container" of ActivPAL](https://kb.palt.com/articles/crea/). Sleep is detected within it.

| Choice | Meaning |
|---|---|
| `auto1` | Simple filtering of lying: lying periods with short upright breaks are joined, and periods long enough are times-in-bed. |
| `auto2` | Improved algorithm. It also uses very long sitting periods, finds missing times-in-bed and separates primary times-in-bed from extra times-in-bed (such as naps) using a 48 h window. |
| `diary` | Times-in-bed are the diary `Night`, `Bed` or `bedtime` events. |
| `off` | No time-in-bed detection (and therefore no sleep detection). |

Default: `auto2` (the default since Actipass 1.50).

With `auto1` and `auto2`, the [Automatic time-in-bed](#automatic-time-in-bed) section appears. When a diary has times-in-bed,
the automatic times-in-bed are compared with them (start, end and duration differences) in the time-in-bed table.

#### How lying, time-in-bed and sleep work together

After activity detection, sitting and lying are one posture; only a lying algorithm tells them apart. The
automatic time-in-bed filters lying, and sleep is found within the time-in-bed. So some combinations do not
work, and Actipass changes them (with a message) when a setting is changed, when settings are loaded and
before a batch runs:

| Lying algorithm | Time-in-bed algorithm | Sleep algorithm |
|---|---|---|
| `auto`, `algA`, `algB` | any | any (`diary` only with diary time-in-bed) |
| `trunk` (with a trunk accelerometer) | any | any (`diary` only with diary time-in-bed) |
| `diary` | `diary` only | `In-Bed`, `diary` or `off` |
| `off` | `diary` or `off` | `In-Bed` or `diary` with diary time-in-bed, otherwise `off` |

With **Time-in-bed algorithm** `off`, the sleep algorithm is `off`. Choices that are not available are greyed out,
with what they need.

The [non-wear correction for time-in-bed](#non-wear-correction-for-time-in-bed) `lying` also needs a thigh lying algorithm (`auto`, `algA` or `algB`); with any other lying
algorithm it is changed to `fixed`. This does not switch off the reduced non-wear sensitivity at night for the trunk
accelerometer: that always uses the diary night/bed periods, or 22:00-08:00 without a diary.

### Cadence algorithm

How steps and cadence are found.

| Choice | Meaning |
|---|---|
| `FFT` | Frequency analysis (FFT) of the thigh acceleration, as in Acti4. Cadence is found for walking, running and stair walking, and for "Other" when it is periodic. Validated against counted steps in walking and running ([Ingebrigtsen et al. 2013](https://doi.org/10.4172/2165-7556.1000119)). |
| `Wavelet1` | **Experimental.** Wavelet based walking recognition on the vector magnitude of the thigh acceleration (continuous wavelet transform); step frequency range 1.4-2.3 Hz (84-138 steps/min). Shown as "Wavelet1 (experimental)". |
| `Wavelet2` | **Experimental.** As `Wavelet1` with the step frequency range 1.35-2.9 Hz (81-174 steps/min), so it also finds running. Shown as "Wavelet2 (experimental)". |
| `Motus` | **Experimental.** Cadence from the swing of the thigh (harmonic sum of the thigh angle), ported from ActiMotus. Shown as "Motus (experimental)". |

Default: `FFT`. A comparison of the four algorithms on free-living data is in
[Cadence algorithms in Actipass](Cadence-algorithms-in-Actipass).

The wavelet algorithms use a modified version of the walking recognition method of
[Straczkiewicz et al. 2023](https://doi.org/10.1038/s41746-022-00745-z) ("one-size-fits-most" walking recognition).
Its original MATLAB code is available from the author at
[github.com/MStraczkiewicz/find_walking](https://github.com/MStraczkiewicz/find_walking); it is not part of the
public Actipass source code.

The wavelet algorithms are **experimental**. They need at least 3 s of walking above an amplitude threshold, and
in free-living tests (32 week-long recordings) they found no cadence in 21-25% of the walking seconds and in
41-45% of stair walking; `Wavelet1` finds none in running. They gave 14-21% fewer steps per day than `FFT`.
Where they found a cadence, it was within 10% of `FFT` in about 95% of the walking seconds. The app shows a
warning in the checks when one of them is chosen.

`Motus` (**experimental**) is a MATLAB port of the cadence algorithm of the sister project
[ActiMotus](https://github.com/actimotus/actimotus) (BSD 3-Clause licence). It reads the thigh's angle from
vertical, which rises and falls once per stride. For each second it looks at the 4 s around it, scores every
stride rate by the sum of its first four harmonics, checks the best one for an octave error (half or double) and
doubles it (one stride is two steps). It searches 48-216 steps/min for walking, stair walking and periodic
"Other", and 120-264 steps/min for running. Unlike `FFT`, it can find cadences below about 85 steps/min.

In a free-living test (16 week-long recordings) `Motus` and `FFT` agreed within 10% on 72% of the walking
seconds and on 98% of the running seconds. In short, irregular walking `Motus` often gave a lower cadence
(sometimes half of it), and 8-23% fewer steps per day. Check its results (cadence, steps, slow/fast walking)
before you use them; `FFT` stays the default. The app shows a warning in the checks when `Motus` is chosen.

### Seated transport detection

When `on`, Actipass looks for seated transport (for example travelling in a car or bus) in sitting periods, from
the high-frequency energy and the vibration of the thigh acceleration. The sitting segments are saved in
`<ID> - seated_segments.csv` in the subject's output folder; segments above the thresholds
(`Threshold_HF_energy`, `Threshold_SDMax_Acc`) are marked as transport. The activities themselves are not changed.

Choices: `off`, `on`. Default: `off`.

Transport detection needs data recorded at 25 Hz or more.

### Intensity algorithm

How the intensity (energy expenditure) of each second is found. The algorithms are explained in
[How intensity (MET) is calculated by Actipass](How-intensity-is-calculated-by-Actipass).

| Choice | Meaning |
|---|---|
| `posture` | From the activity types (postures and movements) only, using the MET values in the [algorithm parameters](#met-values), based on the 2024 Adult Compendium of Physical Activities. |
| `raw+posture (M)` | Machine-learning regression models (MARS, one for each group of activity types: stand/move, walk/run, stairs, cycling) estimate the energy expenditure (PAEE) from features of the raw thigh acceleration, per 10 s. Computed in Actipass; no R needed. |
| `raw+posture (R) (needs R)` | The same features and models, computed by an R module (kept for model development). Gives the same PAEE as `raw+posture (M)`. Needs a working R installation. |

Default: `posture`. This setting stays editable in ProPASS mode. Projects saved with `raw+posture` (before
version 2026.11.7) use `raw+posture (R)`.

> **Experimental:** the `raw+posture` algorithm (both versions) is experimental. Check its results before you use
> them, and report them as results of an experimental method. The Process page lists it under **Please check**.

`raw+posture (M)` adds about 1-2 s of processing time for a 7-day recording. `raw+posture (R)` takes longer (about
17 s for a 7-day recording at 25 Hz) and needs a 64-bit installation of [R](https://www.r-project.org/) on Windows.
When a `raw+posture (R)` batch starts, Actipass looks for R and installs the R packages it needs (data.table and
earth) if they are missing. If R cannot be found, or the packages cannot be installed, the batch stops with an
error that says so. The large temporary input files of the R module are written to the local temp folder, not to
the project, and deleted after the R call.

## Auto trimming and non-wear

The first three settings (**Trim filter: …**) are used only for the non-wear trimming of the quality check
([Auto trim](#auto-trim)): they decide where the start and end of a recording are trimmed off. They do not change
the non-wear in the results. The last setting, **Non-wear correction for time-in-bed**, is used both for the
non-wear of the quality check and for the actual non-wear in the final output.

### Trim filter: ignore non-wear shorter than

Non-wear periods shorter than this, between worn periods, are treated as worn when deciding where to trim. Short
breaks (for example a shower) therefore do not cause trimming.

Range: 1 to 12 h. Default: 3 h.

### Trim filter: minimum active period

Worn periods shorter than this are treated as non-wear when deciding where to trim. The data are trimmed before
the first and after the last worn period of at least this length. Short wear at the start or end (for example
when the device is tested or carried before it is attached) is therefore trimmed.

Range: 24 to 120 h. Default: 24 h.

### Trim filter: buffer

Time kept before the first and after the last worn period when trimming. The buffer never reaches into the
calendar day before or after.

Range: 0 to 24 h. Default: 1 h.

### Non-wear correction for time-in-bed

Adjusts how sensitive non-wear detection is during the night or time-in-bed, when people lie still for a long time and
still wear the device.

| Choice | Meaning |
|---|---|
| `lying` | Night periods are the diary `Night`/`Bed` events. For the rest of the time (other diary events, or no diary), long lying periods (filtered with the [Automatic time-in-bed](#automatic-time-in-bed) limits) are night periods. Needs **Lying algorithm** `auto`, `algA` or `algB` (thigh lying); with other lying algorithms it is changed to `fixed`. Non-wear found in a night period is ignored unless it covers at least half of that period. |
| `fixed` | Night periods are the diary `Night`/`Bed` events; without them, 22:00 to 08:00. The same 50% rule applies. |
| `extra` | As `lying` (or as `fixed` without a thigh lying algorithm), but all non-wear found in night periods is ignored. Added in Actipass 2024.06.2. |

Default: `lying`.

> **Note:** before Actipass 2026.12.5, `lying` (and `extra`) used lying-based night periods only with **Lying
> algorithm** `algA` or `algB`; with the default `auto` it behaved as `fixed` (22:00 to 08:00), and `extra` with
> `algA` or `algB` stopped with an error.

Diary non-wear events (`NW`, `MNW`, `FNW`, `ForcedNW`) always count as non-wear. Diary forced-wear events
(`FW`, `ForceW`, `ForcedW`, `MW`) always count as worn: non-wear found automatically in them is ignored (applied
last, after the night correction; also in the non-wear trimming at the start and end of the data). Added in
Actipass 2026.12.7.

## Automatic time-in-bed

Options of the automatic time-in-bed algorithms. This section appears only when **Time-in-bed algorithm** is `auto1` or
`auto2`. **Max upright time within time-in-bed** and **Minimum time in bed** are also used by the `lying` and `extra`
choices of [Non-wear correction for time-in-bed](#non-wear-correction-for-time-in-bed).

### Max upright time within time-in-bed

Upright periods (standing, walking etc.) shorter than this do not end a time-in-bed; for example a short visit to the
bathroom at night.

Range: 1 to 60 min. Default: 20 min.

### Minimum time in bed

A time-in-bed must last at least this long. Shorter lying periods are not times-in-bed.

Range: 60 to 720 min. Default: 180 min.

### Very long sit time in time-in-bed

Sitting periods longer than this can be part of a time-in-bed (`auto2` only), for example sleeping semi-upright or
watching TV in bed. It is also the minimum time-in-bed length when a time-in-bed does not start or end with lying.

Range: 120 to 720 min. Default: 240 min.

## Trunk processing

Options for the trunk (back or chest) accelerometer. This section appears only when the trunk accelerometer is turned
on, on the [Data page](Desktop-App-Manual-Data#trunk-and-calf-accelerometers).

Actipass generates the same trunk variables as [Acti4](https://github.com/motus-nfa/Acti4) (trunk reference angles,
forward trunk inclination above 20/30/60/90° in total and per posture, and the trunk inclination during walking).
See [Actipass trunk variables](Actipass-trunk-variables) for the list. Turn on
[Save trunk angle data](#save-trunk-angle-data) to get them with the statistics.

### Trunk reference position

How the reference position (upright standing) of the trunk accelerometer is found.

| Choice | Meaning |
|---|---|
| `auto1` | Estimated from the periods with walking in each analysis interval (the mean anterior/posterior trunk angle during walking is about 6°), as in Acti4. The individual reference angles are then used (no median over the measurement). |
| `diary` | From the standing reference times (`Ref` events) in the diary. |
| `default` | The default reference position: `VrefBackDef` for a back accelerometer, `VrefChestDef` for a chest (front) accelerometer. |

Default: `auto1`.

### ForceSync (skip trunk data if synchronisation fails)

Actipass synchronises the trunk data with the thigh data. When on and the synchronisation fails, the trunk data
of that file are not used (the error is listed in the QC table). When off, Actipass continues without
synchronisation if the start and end times of the trunk and thigh data differ by less than a minute, with a
warning that lying detection may be faulty; otherwise the trunk data are still discarded.

Default: on.

### Merge non-wear with thigh

When on, trunk non-wear is merged with the thigh non-wear: no activity is produced while the trunk accelerometer
is removed or off, and that time becomes non-wear in the results.

This setting only takes effect when **Lying algorithm** is `trunk` (lying detected with the trunk accelerometer).
With the other lying algorithms the trunk non-wear is not merged, whatever this setting is. (The calf version of
this setting always takes effect.)

Default: on.

### Save trunk angle data

Saves the trunk inclination data in daily and interval based formats, so that trunk variables can be generated
with the statistics. Trunk variables cannot be made with the `Hourly` [table format](Desktop-App-Manual-Statistics#table-format).

Default: off.

### Try to correct orientation

When on, Actipass tries to find and correct an upside-down or inside-out trunk accelerometer automatically, from
the walking found in the thigh data. When off (or when the thigh orientation check failed), the orientation set on
the Data page (**Inside-out**, **Upside-down**) is used.

Default: off.

## Calf processing

Options for the calf accelerometer, used to detect kneeling. This section appears only when the calf accelerometer is
turned on, on the [Data page](Desktop-App-Manual-Data#trunk-and-calf-accelerometers).

Actipass detects kneeling with the thigh and calf accelerometers using the algorithm described in
[this article](https://pubmed.ncbi.nlm.nih.gov/32100646/). Actipass reports one combined activity, **kneeling**,
which denotes both kneeling and squatting.

> **Warning:** read the article before you use the kneeling results, and be aware of the limitations of the
> algorithm described there. Interpret kneeling times with care.

### Calf reference position

| Choice | Meaning |
|---|---|
| `default` | The default calf reference position (`VrefCalfDef`). |
| `diary` | From the standing reference times (`Ref` events) in the diary. Falls back to the default or the previous day's value when none is found. |

Default: `default`.

### ForceSync (skip calf data if synchronisation fails)

As for the trunk: when on and the synchronisation of the calf data with the thigh data fails, the calf data of
that file are not used. When off, Actipass continues without synchronisation if the start and end times differ by
less than a minute.

Default: on.

### Merge non-wear with thigh

When on, no activity is produced while the calf accelerometer is removed or off: calf non-wear becomes non-wear in
the results.

Default: on.

### Try to correct orientation

When on, Actipass tries to find and correct an upside-down or inside-out calf accelerometer automatically, from the
walking found in the thigh data.

Default: off.

### Too much kneeling warning above

Days with more kneeling than this are flagged (`TooMuchKneel`). The flag sets the QC status to `Check`.

Range: 0 to 600 min per day. Default: 60 min.

## Quality check thresholds

Limits for the automatic quality check of each file and day. Days and files outside the limits are flagged, and the
flags decide the QC status (`OK`, `Check` or `NotOK`) shown on the
[Quality check page](Desktop-App-Manual-Quality-check#flags). They are applied when a batch is processed; to
apply changed limits to files already processed, process them again.

These are the outlier cut-offs of the classic GUI (**Edit -> Advanced Settings**). The project summary shows the
automatically detected problematic cases ("Manual QC suggested") and the number of cases in the most common outlier
categories; see [Project and batch level quick quality-check](Actipass-User-Guide#project-and-batch-level-quick-quality-check)
and [Detailed quality checks](Actipass-User-Guide#detailed-quality-checks).

The defaults are the limits of the [ProPASS daily validity criteria](ProPASS-daily-validity-criteria). Keep them
when you want results comparable with other ProPASS data.

### Valid duration

The minimum wear time of a valid day. Days with less wear time are flagged `NotEnoughWear`; a file where no day
reaches it gets the QC status `NotOK`. The other daily flags below are only checked on valid days. The same limit is
used for daily validity when statistics are generated: it is the wear-time threshold of the "only wear-time" valid
day criteria, and of the "ProPASS" criteria (see [Stat generation steps](Actipass-User-Guide#stat-generation-steps)).

Range: 2 to 24 h. Default: 20 h.

### Minimum walking

Valid days with less walking than this are flagged `NoWalking` (QC status `Check`).

Range: 5 to 600 s. Default: 30 s.

### Maximum 'other'

Valid days with more "Other" activity than this are flagged `TooMuchOther` (QC status `Check`).

Range: 2 to 120 min. Default: 30 min.

A day with both too little walking and too much "Other" is excluded by the ProPASS daily validity criteria: this
usually means an orientation or reference position problem on that day.

### Maximum stair walking

Valid days with more stair walking than this are flagged `TooMuchStair` (QC status `Check`).

Range: 10 to 300 min. Default: 120 min.

### Sleep interval check

When `on`, the no-sleep-interval flag (`NotEnoughSI`: two or more days in a row without a sleep interval) is
taken into account in the final QC status, and such files get the status `Check`. When `off`, the flag is still
reported but does not change the QC status.

Choices: `off`, `on`. Default: `on`.

## Figures and output

Figures and extra output files of the batch.

### Visualizations

| Choice | Meaning |
|---|---|
| `off` | No figures. |
| `QC` | A single [quality-check figure](Actipass-project-folder-structure#batchout) for each file, and the QC files of the batch. Recommended for batch processing large amounts of files. |
| `full` | As `QC`, and also more individual level figures (weekly figures, activity histograms and pie charts) and group level distributions and histograms. These can be used for participant feedback or to gain a quick overview of the results. |
| `extra` | As `full`, and also time-in-bed figures for checking the time-in-bed algorithm. |

Default: `QC`. This setting stays editable in ProPASS mode. It can also be changed on the
[Process page](Desktop-App-Manual-Process#batch). See [Actipass project folder structure](Actipass-project-folder-structure)
for where the figures are saved.

The level of visualizations is for quality checks, participant feedback and group level overview (see
[Start new Actipass project](Actipass-User-Guide#start-new-actipass-project)). The group level histograms and
distributions are generated for all cases including outliers and problematic cases: use them only to get a sneak
peek into the study, not for final results (see [Detailed quality checks](Actipass-User-Guide#detailed-quality-checks)
and [QC_Distributions](Actipass-project-folder-structure#qc_distributions)).

### Generate pie charts

Makes daily and domain (diary event) specific activity pie charts. The pie charts are saved only with
**Visualizations** `full` or `extra`.

Default: on.

### Show diary comments in figures

Shows the diary comments in the QC figures next to the event markers.

Default: on.

### Histogram: minimum day duration

Days with less wear time than this are left out of the activity histograms.

Range: 16 to 24 h. Default: 22 h.

### Histogram bin size

Bin size of the daily activity histograms.

Range: 15 to 120 min. Default: 60 min.

## Statistics options

Options used whenever statistics are generated (the **Statistics** tab of the Settings page). The
choices made for each statistics run (table format, days, day selection, domains, diary matching, file exclusion,
valid days) are on the [Statistics page](Desktop-App-Manual-Statistics#statistics-generation). These options are read when the
statistics are generated, so you do not need to process the files again after a change.

For the variables in the tables, see [Actipass variable definitions](Actipass-variable-definitions).

### Treat diary time-in-bed as leisure

When on, diary times-in-bed (`Bed`, `bedtime`, `Night`) count as leisure in the domain statistics. This applies only
when `Leisure` is one of the stat domains and no time-in-bed domain (`Bed`, `bedtime`, `Night`) is given. When the
day has a `Sick` event, the time-in-bed counts as sick time instead.

Default: on.

### TAI filter

Smooths the Thigh Activity Index (TAI, the intensity in MET of each second) before it is divided into intensity
classes (sedentary, light, moderate, vigorous). The filter is an exponential filter with the chosen time constant:
`TC10` = 10 s, `TC20` = 20 s, and so on up to `TC120` = 120 s. With the `raw+posture` intensity algorithm, the
estimated energy expenditure is smoothed instead.

The idea comes from O'Brien et al. (2023), who showed that oxygen uptake takes 1 to 2 min to rise to a steady
state and to return to baseline, instead of changing as a square wave: see
[Smoothing the thigh activity index, TAI](How-intensity-is-calculated-by-Actipass#smoothing-the-thigh-activity-index-tai).

Choices: `off`, `TC10`, `TC20`, `TC30`, `TC60`, `TC90`, `TC120`. Default: `off`.

### Walk MET

How the MET value of walking is found.

| Choice | Meaning |
|---|---|
| `fixed` | Fixed MET values by cadence: below 100 steps/min (`Threshold_slowfastwalk`) 2 MET, from 100 to 135 steps/min (`Threshold_veryfastwalk`) 4 MET, from 135 steps/min 7 MET (`Wlk_Low_MET`, `Wlk_Fast_MET`, `Wlk_VFast_MET`). |
| `regression` | The height-adjusted curvilinear cadence-MET equation of O'Brien et al. (2020): MET = 15.49 − 0.55·c + 0.00482·c² − 0.0000119·c³ + 0.0348·h, with c the cadence in steps/min and h the body height in cm: 170 cm, or each person's height with [Use personal data](#use-personal-data). |

Default: `fixed`. The same rule is used for "Other" activity with a cadence.

Reference: O'Brien, M. W., Johns, J. A., Fowles, J. R., & Kimmerly, D. S. (2020). Validity of the activPAL and
Height-Adjusted Curvilinear Cadence-METs Equations in Healthy Adults. *Measurement in Physical Education and Exercise
Science, 24*(2), 147–156. https://doi.org/10.1080/1091367X.2020.1724112

### Use personal data

When on, the statistics use a personal data table with the columns `SubjectID`, `Age` (years), `Sex` (M/F), `Height`
(cm) and `Weight` (kg), chosen on the [Statistics](Desktop-App-Manual-Statistics#personal-data) page. Each person's
height replaces the default 170 cm in the cadence-MET equation (**Walk MET** `regression`, also for "Other" activity
with a cadence). With **Walk MET** `fixed` and the `posture` intensity algorithm, the height is not used.

Persons not in the table, or without a usable height, keep the defaults; a warning after the run lists them. The
personal values are not written to the statistics tables. Not available in ProPASS mode.

Default: off.

### Individual RMR for raw+posture

Shown when **Use personal data** is on. With the `raw+posture` [intensity algorithm](#intensity-algorithm), the PAEE
of each second (kJ/kg/min) is put into the intensity classes with cut-offs in METs: sleep 0.86, sedentary 0.95, light
1.5, moderate 3 and vigorous 6 MET. By default 1 MET is 1 kcal/kg/h (0.0697 kJ/kg/min). When this option is on, 1 MET
is the person's own resting metabolic rate (RMR) from the Mifflin-St Jeor equation:

- men: RMR (kcal/day) = 10·weight + 6.25·height − 5·age + 5
- women: RMR (kcal/day) = 10·weight + 6.25·height − 5·age − 161

so the cut-offs (and the fixed values of sleep, lying and sitting) are multiplied by RMR / (24·weight). A person
with a low RMR per kg (for example an older or heavier person) gets lower cut-offs. Persons without complete age, sex,
height and weight keep the fixed cut-offs.

Reference: Mifflin, M. D., St Jeor, S. T., Hill, L. A., Scott, B. J., Daugherty, S. A., & Koh, Y. O. (1990). A new
predictive equation for resting energy expenditure in healthy individuals. *The American Journal of Clinical
Nutrition, 51*(2), 241–247. https://doi.org/10.1093/ajcn/51.2.241

Default: off.

## Bouts

Bout variables: time in, and number of, bouts of postures and intensity classes. How bouts are found is explained
in [How bout variables are derived by Actipass](How-bout-variables-are-derived-by-Actipass). On the app's Settings
page this section is in the **Statistics** tab. Like the statistics options, these settings are read when the
statistics are generated.

### Bouts

When `on`, the statistics include bout variables for 1, 2, 3, 4, 5, 10, 30 and 60 min bouts (the actual time of
the behaviour in bouts at least that long and below it, not the bout length, and their number; suffixes `_bouts_TH`, `_freq_H`, `_bouts_TL`, `_freq_L`), and
time percentile variables (`P50`, `T50`, `P10`, `P90`, `T30min`, `N30min`, `Tmax`, `NBreaks`), for each
selected bout variable.

Choices: `off`, `on`. Default: `off`.

### Bout variables

The behaviours and intensity classes for which bout and percentile variables are made: `Lie`, `Sit`, `SitLie`,
`Stand`, `Move`, `StandMove`, `Walk`, `Walk_Slow`, `Walk_Fast`, `Run`, `Stair`, `Cycle`, `Upright`, `Other`,
`INT1`, `INT2`, `INT2_Amb`, `INT3`, `INT4`, `INT34`. Choose at least one. Shown only when **Bouts** is `on`.

Default: `SitLie`, `Upright`, `INT34`.

Each selected variable adds many columns to the tables; select only the ones you need.

### Bout threshold

The minimum share of the bout's length that must be spent in the behaviour itself. For example, a 309 s walking bout
with 200 s of actual walking has 200/309 = 65% walking: with a bout threshold of 0.8 it is not counted. `0`
disables the bout threshold. Shown only when **Bouts** is `on`.

Range: 0 to 0.99. Default: 0 (off).

### Bout break

The longest break (time in other behaviours) allowed within a bout. A longer break ends the bout. `0` disables
bout breaks. Shown only when **Bouts** is `on`. The bout break applies to all bout lengths, including the 1-min
bouts, but is at most half the bout length (30 s for the 1-min bouts).

Range: 0 to 180 s. Default: 20 s.

## Algorithm parameters

The **Algorithm parameters** card (the **Parameters** tab) shows the expert parameters of the
activity detection and the statistics. The number on the tab shows how many parameters differ from the defaults. Changed
parameters are marked with a coloured bar; hover over one to see its default. **Restore defaults (n)** sets all
changed parameters back to the defaults. Parameters with three values (reference positions) have three boxes.

The parameters are saved in the project's `ProjectSettings\AktDetect_UI.conf`. They are locked in ProPASS mode.

> **Warning:** If algorithm parameters are changed, the output of Actipass cannot be considered validated. Change
> them only to explore, or when you know what they do. See
> [Adjusting algorithm parameters, and options which are not exposed via GUI](Adjusting-algorithm-parameters,-and-options-which-are-not-exposed-via-GUI),
> for example for extra cadence cut-offs for children.

> 
<img width="797" alt="image" src="https://github.com/user-attachments/assets/d26abd35-fdef-4dd4-b6de-a744a80f0d0f" />

 **Parameters:** the Algorithm parameters card (Parameters tab) with its groups

### Resampling and filter

| Parameter | Default | Meaning |
|---|---|---|
| `Fs` | 25 | Sample rate (Hz) the raw data are resampled to. |
| `Fc` | 2 | Cut-off frequency (Hz) of the low-pass filter used for the angles and the vector magnitude. |

### Reference positions

Angles in degrees, three values each.

| Parameter | Default | Meaning |
|---|---|---|
| `VrefThighMin`, `VrefThighMax` | [0, −32, −15], [32, 0, 15] | Expected limits of the thigh reference position. Outside them, an "abnormal" warning is given. |
| `VrefThighDef` | [16, −16, 0] | Default thigh reference position. |
| `VrefTrunkMin`, `VrefTrunkMax` | [0, 5, −15], [53, 50, 15] | Expected limits of the trunk reference position. |
| `VrefBackDef` | [27, 27, 0] | Default reference position of a back accelerometer. |
| `VrefChestDef` | [10, 10, 0] | Default reference position of a chest (front) accelerometer. |
| `VrefCalfMin`, `VrefCalfMax` | [0, −15, −15], [15, 15, 15] | Expected limits of the calf reference position. |
| `VrefCalfDef` | [0, 0, 0] | Default calf reference position. |

### Minimum bout lengths

`Bout_cycle` (15), `Bout_lie` (5), `Bout_move` (2), `Bout_row` (15), `Bout_run` (2), `Bout_sit` (5), `Bout_stair`
(5), `Bout_stand` (2), `Bout_walk` (2), in seconds.

These are internal filters of the Acti4 activity detection (median filter lengths), **not** the Actipass bouts of
the [Bouts](#bouts) section. Changing them changes the Actipass output a lot.

### Thresholds

| Parameter | Default | Meaning |
|---|---|---|
| `Threshold_sitstand` | 45 | Thigh inclination (degrees) between sitting and standing. |
| `Threshold_staircycle` | 40 | Forward/backward thigh angle (degrees) separating stair walking and cycling. |
| `Threshold_standmove` | 0.1 | Acceleration threshold (g) for moving activities (standing vs moving). |
| `Threshold_walkrun` | 0.72 | Acceleration threshold (g) between walking and running. |
| `Threshold_slowfastwalk` | 100 | Cadence (steps/min) between slow and fast walking. Also used by the `fixed` [Walk MET](#walk-met). |
| `Threshold_veryfastwalk` | 135 | Cadence (steps/min) between fast and very fast walking (130 before Actipass 1.42). |
| `Threshold_kneel` | 75 | Calf angle (degrees) used in kneeling detection. |
| `Threshold_HF_energy` | 0.1 | High-frequency energy threshold of [seated transport detection](#seated-transport-detection). |
| `Threshold_SDMax_Acc` | 0.015 | Vibration (acceleration SD) threshold of seated transport detection. |

### MET values

MET values of the activity types (used with the `posture` intensity algorithm): `MET_SI` 0.90 (sleep interval),
`MET_LieStill` 0.95, `MET_Lie` 1.0, `MET_Sit` 1.3, `MET_Stand` 1.55, `MET_Move` 2.0, `Wlk_Low_MET` 2,
`Wlk_Fast_MET` 4, `Wlk_VFast_MET` 7 (slow, fast and very fast walking), `MET_Running` 10, `MET_Stairs` 8,
`MET_Cycle` 7, `MET_Other` 2 ("Other" without a cadence), `MET_Kneel` 1.55 (kneeling without a cadence, with the
calf accelerometer). The values are based on the
[2024 Adult Compendium of Physical Activities](https://doi.org/10.1016/j.jshs.2023.10.010); see
[How intensity (MET) is calculated by Actipass](How-intensity-is-calculated-by-Actipass).

Lower limits (MET) of the intensity classes: `MET_INT_Slp` 0.0 (sleep), `MET_INT_SED` 0.95 (sedentary),
`MET_INT_LPA` 1.5 (light), `MET_INT_LPA_Amb` 1.6 (light ambulatory, separates standing from other light
activity), `MET_INT_MPA` 3.0 (moderate), `MET_INT_VPA` 6.0 (vigorous).

Since 2022-07-05, standing (1.55 MET) falls into the light intensity class.
