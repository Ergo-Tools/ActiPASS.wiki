# Actipass FAQ

**Some frequently asked questions are answered below. If your question is not here, perhaps it is already discussed in
[Actipass discussions](https://github.com/Ergo-Tools/ActiPASS/discussions). Otherwise ask it there.**

* [General questions](#general-questions)
* [Installing, licence and settings](#installing-licence-and-settings)
* [Processing accelerometer data](#processing-accelerometer-data)
* [Quality checking](#quality-checking)
* [Variables and statistics](#variables-and-statistics)
* [Troubleshooting](#troubleshooting)

## General questions

* #### Which app should I use, the desktop app or the classic app?

   The [desktop app](Desktop-App-User-Manual) is the new interface of Actipass, and the one we recommend. It uses the
   same algorithms and the same project folders as the [classic app](Actipass-User-Guide), so the results are the same
   and a project can be opened in either. The classic app is still available.

* #### How can I get help with processing, quality checking, understanding variables and generating statistics?

   Use [GitHub discussions](https://github.com/Ergo-Tools/ActiPASS/discussions), in the section **"Help and Q&A
   (processing, quality checking or statistics)"**. Be concise and specific. Attach logs and quality-check figures if
   they help. Remove sensitive information from the files you attach.

* #### How can I give feedback or suggest an idea?

   Use [GitHub discussions](https://github.com/Ergo-Tools/ActiPASS/discussions), section **"Ideas"** or **"General"**.

* #### How can I report a bug?

   Use [GitHub discussions](https://github.com/Ergo-Tools/ActiPASS/discussions), section **"Crashes, errors and
   bugs"**. Be concise and specific, and give the Actipass version (on the About page or dialog). Attach the batch log
   (`Actipass_BatchLog.txt`), the crash log (folder `crashLogs` of the project) or the desktop app's log, and
   quality-check figures if they help. Remove sensitive information from the files you attach.

* #### Can I use Actipass with a cohort that is not healthy adults, or has special physical or sedentary behaviours?

   The Actipass algorithms are validated in healthy adults, but Actipass can be used with other populations. Some
   detections may then need to be ignored (for example sleep, stair walking or cycling), and some parameters may need
   to be changed. For example, children need different walking cadence thresholds for the intensity classes: see
   [Changing algorithm parameters](Adjusting-algorithm-parameters,-and-options-which-are-not-exposed-via-GUI#when-to-change-them-children).
   Check the quality-check figures carefully, for example for older adults with slow or shuffling gait.

* #### Is Actipass free software?

   Yes, it's free to use. Please read the [license terms](License-agreement).

* #### Is Actipass open source?

   Mostly. In the [Actipass repository](https://github.com/Ergo-Tools/ActiPASS):

   - the **algorithms**, the processing library, the statistics code and the file readers are open source
     (BSD-3-Clause);
   - the **desktop app** is open source (GPL-3.0-or-later), and so is the Actipass CLI.

   Not open source are the **classic app** and the **processing engine** of the desktop app, which is distributed in
   compiled form under the [End-User License Agreement](License-agreement). The engine runs the open-source algorithms.
   The MATLAB version of the experimental raw+posture intensity algorithm (`raw+posture (M)`) is in the repository
   (`algorithms/intensityPAEE.m`, with the models in `algorithms/IntensityModels.json`); its R version
   (`raw+posture (R)`) will be published separately.

* #### Does Actipass connect to the internet?

   No. All processing is done on your computer. The desktop app and its engine talk to each other only on your
   computer. Only the setup of the desktop app downloads the MATLAB Runtime if it is not installed, and help pages open
   in your web browser.

* #### Does Actipass collect usage statistics or any other information from the user?

   No. No usage statistics are collected.

## Installing, licence and settings

* #### How do I install Actipass?

   Desktop app: run the setup, see [Installation](Desktop-App-User-Manual). Classic app: see
   [Installation of Actipass](Actipass-User-Guide#installation-of-actipass).

* #### How do I uninstall Actipass?

   Desktop app: uninstall **Actipass** and, if no other Actipass version needs it, **Actipass Engine** in Windows
   **Settings > Apps**. Classic app: uninstall the MATLAB Runtime in Windows **Settings > Apps**, then delete the folder
   with the Actipass program files. Your projects and the licence (in `%APPDATA%\Actipass`) are not removed.

* #### How do I get or renew a licence?

   Without a licence, Actipass runs in evaluation mode (at most 10 files per batch, no statistics). Desktop app: use
   the licence dialog on the [About](Desktop-App-Manual-About#request-renew-and-install-a-licence) page. Classic app:
   see [Licensing](Actipass-User-Guide#licensing) and [Renew an existing license](Renew-an-existing-license). Both apps
   use the same licence. Licences made for Actipass 2026.12.9 or later keep working after a Windows reinstall or a
   change of network adapters.

* #### How do I reset the settings to the defaults?

   The Actipass defaults are the ProPASS settings. Desktop app: turn **ProPASS mode** on (Settings page,
   [Mode](Desktop-App-Manual-Settings#propass-mode)), or use **Restore defaults** in a section. Classic app: press
   **Edit > ProPASS mode > Set all settings to ProPASS defaults**.

* #### How do I use the advanced mode?

   The advanced mode needs an Advanced licence. Desktop app: turn **ProPASS mode** off on the Settings page. Classic
   app: press **Edit > ProPASS mode > Disable ProPASS mode**. Run Actipass in ProPASS mode unless you have a good
   reason, because changed settings and parameters are not validated.

* #### Where are the settings saved?

   Desktop app: with each project, in its `ProjectSettings` folder. Classic app: in `%APPDATA%\Actipass`, for all
   projects. The settings each batch used are also saved in its batch folder, see
   [project folder structure](Actipass-project-folder-structure).

## Processing accelerometer data

* #### Which accelerometers are supported?

   See [Supported accelerometers](Supported-accelerometers).

* #### How can I add accelerometer files that are in their own folders, or process only a selected list of files?

   Use an [accelerometer file list](Actipass-accelerometer-file-lists). A file list can also give the trunk and calf
   files of each participant.

* #### If Actipass has automatic orientation detection, why is it necessary to give the orientation?

   See [Adding accelerometer files section 1](Actipass-User-Guide#adding-accelerometer-files) and
   [Default orientations](Actipass-accelerometer-default-orientations).

* #### How does automatic orientation detection work?

   It uses walking detection, based on frequency profiling of the vector magnitude, to detect rotations (upside
   down), and a crude sitting detection to detect flips (inside out).

* #### What is device-specific calibration?

   It corrects small sensor errors using free-living data with the
   [autocalibration algorithm by van Hees et al.](https://pubmed.ncbi.nlm.nih.gov/25103964/). See
   [Diary and calibration](Desktop-App-Manual-Diary-and-calibration).

* #### What is participant-specific calibration (reference positions)?

   This is called reference positions in Actipass. It accounts for individual factors (such as the shape of the thigh
   and the walking gait) and for deviations in the placement of the accelerometer. Actipass uses periods of walking
   for this individual calibration. Days with too little walking (flag `NoWlk`) can therefore be classified less
   accurately.

* #### How can I process data by time of day, for example per hour?

   Choose the table format **Hourly** (one row per clock hour), or use a diary with your own intervals and the table
   format **Events** (one row per diary event). See [Table format](Desktop-App-Manual-Statistics#table-format)
   and [Actipass diary file format](Actipass-diary-file-format).

* #### How can I get the per-second (epoch-level) data?

   Use **Save epoch level time series** (with the intensity of each epoch) or **Export 1 s data as CSV**, see
   [Export 1 s data or save the epoch level time series?](Desktop-App-Manual-Statistics#export-1-s-data-or-save-the-epoch-level-time-series)

## Quality checking

* #### What are the quality-check figures and how do I use them?

   Desktop app: see [Quality check](Desktop-App-Manual-Quality-check). Classic app: see
   [Quality checking a project](Actipass-User-Guide#quality-checking-a-project).

* #### Can you give some hints for efficient quality checking?

   Make full use of the quality-check figures. You can browse through them very fast and still see peculiar patterns
   in the activities. The flags (for example `NoWlk`, `TooMuchOther`, `TooMuchStair`) point to files and days that need
   a look; their meaning is explained under [Flags](Desktop-App-Manual-Quality-check#flags).

* #### Why is there so much stair walking or cycling?

   Stair walking and cycling can be mixed up, for example after an inaccurate individual calibration or with an
   unusual cycling posture. For the intensity this matters little (both are vigorous), but the times of each should be
   checked in the quality-check figures. More than 2 h of stair walking in a day is flagged (`TooMuchStair`).

## Variables and statistics

* #### Where are the variables defined?

   In [Actipass variable definitions](Actipass-variable-definitions). How the intensity classes are found is explained
   in [How intensity (MET) is calculated](How-intensity-is-calculated-by-Actipass), and the bouts in
   [How bout variables are derived](How-bout-variables-are-derived-by-Actipass).

* #### What is the difference between "Move" and "Walk"?

   "Move" is standing with movements above the threshold of standing still (for example a few intermittent steps),
   but no purposeful walking. "Walk" is walking with periodic steps. See the
   [activity variables](Actipass-variable-definitions#activity-and-posture-times).

* #### What is "Other"?

   Time in postures or movements that cannot be classified as one of the known activities. It can be high because of
   real activities (for example gym equipment, rowing or kayaking), or because of calibration problems. "Other" with
   periodic movements gets an intensity like walking at that cadence. More than 30 min in a day is flagged
   (`TooMuchOther`).

* #### Why is the bout time shorter than the bout length?

   The bout variables (`..._bouts_TH`) contain the actual time of the behaviour in the bouts, not the bout length with
   its short breaks. See [How bout variables are derived](How-bout-variables-are-derived-by-Actipass).

* #### What are the exclusion criteria for days?

   In ProPASS mode, days are excluded according to the [ProPASS daily validity criteria](ProPASS-daily-validity-criteria).

* #### How can I exclude certain participants (files) from the statistics?

   The statistics use the **QC_Status** of each file in the
   [master QC table](Actipass-project-folder-structure#actipass_qc_masterfilexlsx). Set it to **NotOK** to exclude a
   file (desktop app: on the [Quality check](Desktop-App-Manual-Quality-check) page).

* #### Why does "Days to Gen. Stats" (number of days) not change the long-format table?

   The number of days and how they are selected apply only to the ProPASS wide-format table. The long-format table
   (`Actipass_Daily_LongFormat_MasterFile.csv`) always has all days.

* #### How can I use my own daily validity criteria?

   The file [Actipass_Daily_LongFormat_MasterFile.csv](Actipass-project-folder-structure#statistics-tables) has all
   days with accelerometer data, with quality-check flags for each day. Use this file and include or exclude days with
   your own criteria.

* #### Can you add variable "X"?

   Ask in [GitHub discussions](https://github.com/Ergo-Tools/ActiPASS/discussions), section **"Ideas"**. Many
   variables can also be derived from the epoch time series.

## Troubleshooting

* #### Actipass crashed, what can I do now?

   Report it in [GitHub discussions](https://github.com/Ergo-Tools/ActiPASS/discussions), section **"Crashes, errors
   and bugs"**, with the crash log from the `crashLogs` folder of the project. Be concise and specific.

* #### The desktop app says the engine is not available.

   See [Engine](Desktop-App-Manual-Engine). The engine is installed separately; if it is missing, run
   `engine\Actipass_Engine_Installer.exe` from the Actipass installation folder.

* #### Actipass produces unrealistic results. What went wrong?

   First check the quality-check figures and the flags: wrong orientation settings and wrong device types are common
   causes. If you cannot find the cause, ask in [GitHub discussions](https://github.com/Ergo-Tools/ActiPASS/discussions),
   section **"Crashes, errors and bugs"**.

* #### Actipass is slow to process data. Can it be made faster?

   Set **Visualizations** to `QC` (the default) instead of `full` or `extra`. `off` is faster still, but not
   recommended, because the quality-check figures are then missing. The `raw+posture (R)` intensity algorithm and
   transport detection also take extra time; `raw+posture (M)` gives the same PAEE as `raw+posture (R)` and is much
   faster (about 1-2 s for a 7-day recording).
