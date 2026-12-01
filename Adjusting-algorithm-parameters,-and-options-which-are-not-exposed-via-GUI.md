### Changing Actipass algorithm parameters

Actipass has algorithm parameters, such as the thresholds of the activity detection, the cadence thresholds of
walking and the MET values of the activity types. Their defaults are the validated ProPASS values. They can be
changed, but **if algorithm parameters are changed, the output of Actipass cannot be considered validated**. Change
them only to explore, or when there is a good reason, as in the example below.

## When to change? Example: a children cohort

The defaults are validated in adults. Children need different parameters, for example different walking cadence
thresholds. Younger children (especially under 12 years) reach 3 MET at a higher cadence than adolescents and
adults, so with the adult thresholds Actipass overestimates their moderate-to-vigorous physical activity (MVPA).
Tudor-Locke et al. give age-specific heuristic cadence thresholds for children and adolescents:

> Tudor-Locke C, Schuna JM Jr, Han H, et al. Cadence (steps/min) and intensity during ambulation in 6–20 year olds:
> the CADENCE-kids study. *Int J Behav Nutr Phys Act* 2018;15:20. https://doi.org/10.1186/s12966-018-0651-y

To use such thresholds, change these parameters:

| Parameter | Default | Meaning |
|---|---|---|
| `Threshold_slowfastwalk` | 100 | Cadence (steps/min) between slow walking (light) and fast walking (moderate). Also sets `Walk_Slow` / `Walk_Fast`. |
| `Threshold_veryfastwalk` | 135 | Cadence (steps/min) between fast walking (moderate) and very fast walking (vigorous). |

Only the walking-related variables (`Walk_Slow`, `Walk_Fast`) and the intensity classes (`INT2`, `INT3`, `INT4`, ...)
change. The MET values of other activities may also differ in children (for example cycling, see the
[Youth Compendium of Physical Activities](https://doi.org/10.1249/MSS.0000000000001430)), and they can be changed in
the same way (`MET_Cycle`, `MET_Stairs`, ...; see [MET values](Desktop-App-Manual-Settings#met-values)). How the
parameters are used is explained in [How intensity (MET) is calculated](How-intensity-is-calculated-by-Actipass).
This use case was discussed in
[Adding additional cadence cut-offs to use Actipass results for children](https://github.com/Ergo-Tools/ActiPASS/discussions/114).

To process participants of different ages with different thresholds, process (or generate the statistics of) each
age group with its own parameters, for example in separate batches or projects.

## Desktop app

All algorithm parameters are on the Settings page, in the
[Algorithm parameters](Desktop-App-Manual-Settings#algorithm-parameters) card (advanced mode; they are locked in
ProPASS mode). They are saved with the project, in `<project>\ProjectSettings\AktDetect_UI.conf`. No file needs to be
edited by hand.

## Classic app

The classic app does not show its algorithm parameters in the GUI. A parameters file **"AktDetect_UI.conf"** (JSON
format) in the folder **"%APPDATA%\Actipass"** (for example `C:\Users\<user>\AppData\Roaming\Actipass`) is loaded when
it exists. To change parameters:

1. Download the example file [conf/AktDetect_UI.conf](https://github.com/Ergo-Tools/ActiPASS/blob/main/conf/AktDetect_UI.conf),
   which has all parameters with their default values.
2. Change the values you need with a text editor such as Notepad++, VS Code or Notepad.
3. Save it in the folder **"%APPDATA%\Actipass"**, and restart Actipass.

The parameters then apply to all projects you process with the classic app. Remove the file (or restore the default
values) to return to the defaults. The parameters a batch used are saved in its
`Actipass_BatchParameters.txt` (see [BatchOut](Actipass-project-folder-structure#batchout)).

### Remarks

1. The behaviours for which bout and percentile variables are made (**Bout variables**, `varsBout`) are a normal
   setting now, in the options of both apps (see [Bouts](Desktop-App-Manual-Settings#bouts)), not an algorithm
   parameter.
2. The parameters like `Bout_cycle` and `Bout_move` are **not** related to the bouts in the statistics (see
   [How bout variables are derived](How-bout-variables-are-derived-by-Actipass)). They are **internal** filtering
   parameters of the activity detection (Acti4 algorithm), and changing them can change the output of Actipass
   drastically.
