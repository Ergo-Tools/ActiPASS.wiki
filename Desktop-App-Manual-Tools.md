# Tools

[← Actipass user manual](Desktop-App-User-Manual)

The **Tools** page holds additional analyses of a processed project. They are the tools of the classic
GUI's **Project > Tools** menu. Each tool is a card with a short description, its options, a run button
and, after a run, the result. The results are written to the project folder.

The other tools of the classic GUI's Tools menu are on the page they belong to:

| Classic GUI (Project > Tools) | Desktop app |
|---|---|
| Quality check Actipass formatted diary | [Diary & calibration](Desktop-App-Manual-Diary-and-calibration#diary-quality-check) |
| Convert wide format ProPASS master table to long format | [Statistics](Desktop-App-Manual-Statistics#long-format-propass-table) |
| Export 1s data as CSV | [Statistics](Desktop-App-Manual-Statistics#export-1-s-data-as-csv) |
| Clean unfinished or empty batch folders | [Project](Desktop-App-Manual-Project#clean-unfinished-batches) |
| Merge sleep-data from auto times-of-bed | [Merge sleep data](#merge-sleep-data) |
| Generate sit-to-stand angular velocity data | [Sit-to-stand angular velocity](#sit-to-stand-angular-velocity) |
| Generate clinical sit-to-stand counts | [Clinical sit-to-stand counts](#clinical-sit-to-stand-counts) |
| Predict WBV exposure for sitting segments | [WBV prediction for sitting segments](#wbv-prediction-for-sitting-segments) |

In the classic GUI the tools ask their questions in dialogs one after another. Here the same questions
are options on the card, with the same choices and defaults, and you set them before you click **Run**.

> 
<img width="814" height="585" alt="image" src="https://github.com/user-attachments/assets/42c6b982-81ce-4d52-ba4e-f04c94f045db" />

 **Tools:** the Tools page with the four tool cards

**Common to all tools**

- **When a tool is unavailable.** The card shows the reason instead of running:
  - **Waiting for the engine (see Engine).**
  - **Open a project first (Project).**
  - **This project has no processed data yet: run a batch first (Process).** The tools need the master QC
    table `Actipass_QC_MasterFile.xlsx` of at least one completed batch.
  - **Not available in ProPASS mode (Settings > Mode).** All four tools on this page work only in the
    advanced mode of operation. See [Mode](Desktop-App-Manual-Settings#mode).
  - **Older project: choose the folder with the raw accelerometer files.** (the three experimental
    tools; see **Raw data folder** below).
  - **Another job is running (…)**: the engine does one job at a time.
- **Exclude files.** Each tool can leave out files based on the automatic quality check, that is the
  **QC_Status** column of the master QC table (see [QC status](Desktop-App-Manual-Quality-check#qc-status)):

  | Choice | Files used |
  |---|---|
  | **None** | All files. |
  | **NotOK** | Files with QC status **OK** or **Check** (files with status **NotOK** are left out). |
  | **Check and NotOK** | Only files with QC status **OK**. |

  The defaults differ per tool, as in the classic GUI (see each tool).
- **Raw data folder…** The three experimental tools read the raw accelerometer files again. The master QC
  table of newer projects holds the full path of every file. In older projects it does not, and the card
  shows **Raw data folder…**: choose the folder that contains the raw accelerometer files of the project
  (the files are found there by their file names). The chosen folder is shown next to the button.
- **Run and cancel.** While a tool runs, the card shows a progress bar, the current step and **Cancel**,
  and the other workflow pages are read only. The progress also shows in the top bar.
- **Result.** When the tool has finished, the card shows its message, in green when all files were
  processed (**OK**), in orange when some files could not be processed (**Check**), and in red when none
  could (**Error**). **Show in folder** opens the output folder (or the output file) in File Explorer.
  The per-file errors are in the output (see each tool).
- **Tool log.** Each run appends to the tool log **Actipass_ToolLog.txt** in the tool's output folder
  (for WBV prediction, whose output is a single file, in the project folder). The log has a time-stamped
  line when the tool starts (with the options used, including the exclusions and the raw data folder),
  one line per subject, and the final message, warning or error. The same lines appear in the
  [log strip](Desktop-App-User-Manual#log), marked **tool**.
- **Errors.** Unexpected errors are written to a crash log in the **crashLogs** folder of the project.

## Merge sleep data

Merges the sleep data of the automatic times-of-bed of all files into one table. This is the classic
GUI's **Merge sleep-data from auto times-of-bed**.

The tool reads `IndividualOut/<ID>/<ID> - bedtime.csv` of every file and writes, in the folder
**SleepData_Export** of the project:

- `Merged_SleepData.csv`: the sleep data of all files, one table.
- `Processing errors.xlsx`: one row per file with its processing error, or `none`.
- `Actipass_ToolLog.txt`: the tool log.

The time-in-bed files are made when time-in-bed detection (**diary**, **auto1** or **auto2**) was on when the
files were processed (see [Automatic time-in-bed](Desktop-App-Manual-Settings#automatic-time-in-bed)). Files without
one are listed in `Processing errors.xlsx`.
<!-- TODO check: is "<ID> - bedtime.csv" also written with Visualizations off (calcBedtime writes it only if its saveDir exists)? -->

The tool only reads the project files. Run it again after a new batch to include the new files (the
output files are replaced).

Options:

- **Exclude files**: **None**, **NotOK** (default) or **Check and NotOK** (see above).

Unavailable in ProPASS mode and without processed data. Result messages: **Merged sleep data are
generated. Results available at: …**, or **… but some files could not be processed. See results and
processing errors at: …**.

## Sit-to-stand angular velocity

**Experimental.** Calculates the speed (angular velocity of the thigh) of every sit-to-stand
transition from the raw accelerometer data. This is the classic GUI's **Generate sit-to-stand angular
velocity data**.

The algorithm is described in our recent publication
["Estimating Free-Living Sit-to-Stand Angular Velocity Using the ActiPASS Software Algorithm for Thigh-Worn Accelerometry"](https://journals.humankinetics.com/view/journals/jmpb/9/1/article-jmpb.2026-0002.xml)
in the Journal for the Measurement of Physical Behaviour.

A sit-to-stand transition is a second classified as sitting followed by a second classified as
"standing" (what counts as standing is set by **Calibration**). For each transition the tool reads the
raw data around it, filters it and calculates the thigh angle and its velocity.

Output, in the folder **STS_Export_&lt;filter&gt;_&lt;calibration&gt;** of the project (for example
`STS_Export_Löppönen_upright`):

- `Merged_data_sit_to_<calibration>_<filter>.csv`: all transitions of all files (SubjectID, time of the
  transition, mean and peak angular speed and further timing variables).
- `Processing log and errors.xlsx`: one row per file with the time, the processing time and the status or
  error, including why a file was left out.
- A folder per subject with `<ID> - Sit_to_stand_speeds_and_falltimes.xlsx`,
  `<ID> - Sit_to_stand_speed_all_transitions.csv` and the figures `<ID> - Sit_to_stand_angle.png` and
  `<ID> - Sit_to_Stand_merged_speeds.png`.
- `Actipass_ToolLog.txt`: the tool log.

Options:

- **Sample rate**: **25 Hz** (default), **50 Hz** or **100 Hz**. The resampling frequency of the raw
  data. Use the one the project was processed with (the Actipass default is 25 Hz).
- **CWA orientation**: **New** (default) or **Old**. The orientation defaults of Axivity CWA files:
  Actipass changed its default orientations in autumn 2023 (see
  [accelerometer default orientations](ActiPASS-accelerometer-default-orientations)); choose **Old** for
  projects processed before that. For other devices the tool always uses **New**.
  <!-- TODO check: exact wording of when to choose Old -->
- **Filter**: **Löppönen** (default; a 1 Hz low-pass filter on the raw data and a 10 Hz filter on the
  angle) or **Pickford** (a 0.18 Hz low-pass filter).
- **Calibration**: which activities count as standing after sitting. **upright** (default): standing,
  moving and running; **standmove**: standing and moving; **stand**: standing only.
- **Exclude files**: **None**, **NotOK** or **Check and NotOK** (default: only files with QC status OK).
- **Raw data folder…** (older projects only, see above).

Files are also left out when the device orientation changed during the measurement (partly flipped or
rotated), or when a 90 degree rotation was corrected; the processing log says so. Only Axivity CWA files
and activPAL CSV files are supported; other files are reported as not supported.

Unavailable in ProPASS mode, without processed data, and in older projects until you choose the raw data
folder. Result messages: **Sit-to-stand speeds are generated. Results available at: …**, or **… but some
files could not be processed. See results and processing errors at: …**.

## Clinical sit-to-stand counts

**Experimental.** Counts the sit-to-stand transitions of a clinical sit-to-stand test (the number of
sit-to-stands in one minute) from the raw accelerometer data. This is the classic GUI's **Generate
clinical sit-to-stand counts**.

The tool reads the raw data from 3 hours before to 3 hours after the first standing or moving of the
measurement, resamples it to 25 Hz, low-pass filters it and calculates the thigh angle. The peaks of the
angle are sit-to-stand transitions; the tool finds the one-minute window with the most peaks.
<!-- TODO check: the test search window (TestStartBuf/TestEndBuf = 3 h around the first stand/move) -->

Output, in the folder **Clinical_STS_Counts** of the project:

- `Clinical_sit_to_stand_data.xlsx`: one row per file: SubjectID, **test_start**, **test_end**,
  **STS_counts**, **Median_Angle_Change** and **Error_Flags** (`none`, `not-found…` when no test was
  found, or the error).
- `<ID> - Sit_to_stand_clinical_test.png`: the thigh angle with the detected peaks and the test window.
- `Actipass_ToolLog.txt`: the tool log.

Options (the peak detection parameters):

- **Peak prominence**: minimum peak prominence, **40°**, **50°** (default) or **60°**.
- **Peak width**: minimum peak width, **0.1 s**, **0.2 s** (default) or **0.3 s**.
- **Peak separation**: minimum separation between peaks, **0.3 s**, **0.5 s** (default) or **0.7 s**.
- **Exclude files**: **None**, **NotOK** or **Check and NotOK** (default: only files with QC status OK).
- **Raw data folder…** (older projects only, see above).

As with sit-to-stand angular velocity, files whose orientation changed during the measurement or that
had a 90 degree rotation correction are left out, and only Axivity CWA and activPAL CSV files are
supported.

Unavailable in ProPASS mode, without processed data, and in older projects until you choose the raw data
folder. Result messages: **Clinical sit-to-stand counts are generated. Results available at: …**, or
**… but some files could not be processed. See results and processing errors at: …**.

## WBV prediction for sitting segments

**Experimental.** Predicts the whole-body vibration (WBV) exposure according to ISO 2631 for the sitting
segments of every file, from the raw thigh accelerometer data. This is the classic GUI's **Predict WBV
exposure for sitting segments**.

The tool needs **Seated transport detection** to be on when the files are processed (see
[Processing](Desktop-App-Manual-Settings#processing)): it reads `IndividualOut/<ID>/<ID> - seated_segments.csv`.
If that file is missing for any of the files used, the whole tool stops with **Unable to locate
seated_segemets.csv file(s) inside IndividualOut folders(s). Turn on "Transport detection" in advanced
settings and reprocess** (and a crash log is written).

Sitting periods longer than 60 seconds are used (times excluded in the diary with **X** and sleep
intervals are left out). Long periods are split into segments of 5 minutes; a remainder shorter than
60 seconds is added to the previous segment. For each segment the tool reads the raw thigh data and
calculates the ISO 2631 vibration variables and the predicted probability of WBV exposure.

Output: `WBV_DATA_Filled_all_sitting_segments.csv` in the project folder, one row per sitting segment
with ID, Start, Stop, Duration, the Transport flag of seated transport detection, Errors, Messages and
the WBV variables (prefixed `AXT_`: WBV probabilities and predictions, weighted accelerations per axis,
VDV, crest factors and saturation times). The tool log `Actipass_ToolLog.txt` is written to the project
folder.

Only Axivity CWA thigh files are supported.
<!-- TODO check: WBV prediction supports Axivity CWA files only -->

Options:

- **Exclude files**: **None** (default), **NotOK** or **Check and NotOK**. Exclude files based on the
  automatic QC. For short measurements select **None** (short measurements are often flagged because of
  too little wear time).
- **Raw data folder…** (older projects only, see above).

Unavailable in ProPASS mode, without processed data, and in older projects until you choose the raw data
folder. Result messages: **WBV prediction completed for sitting segments. Results available at: …**,
**WBV prediction completed for sitting segments with some errors. …**, or **WBV prediction could not be
completed. See errors shown at: …**.
