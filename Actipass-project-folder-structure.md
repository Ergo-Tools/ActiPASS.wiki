# Actipass project folder structure

An Actipass project is a folder. Actipass writes all results of the project into it: the results of each batch
process, the quality-check tables and the statistics tables. The desktop app and the classic app use the same folder
structure, so a project can be opened in either. Which files and folders exist depends on the settings (given in
brackets). Click a name to go to its section.

<pre>
MyProject\
├── <a href="#projectsettings">ProjectSettings\</a>                            project settings
├── <a href="#batchout">BatchOut\</a>                                   one folder per batch
├── <a href="#individualout">IndividualOut\</a>                              results per participant
├── <a href="#qc_distributions">QC_Distributions\</a>                           activity distributions
├── <a href="#actipass_qc_masterfilexlsx">Actipass_QC_MasterFile.xlsx</a>                 quality-check table
├── <a href="#statistics-tables">Actipass_Daily_LongFormat_MasterFile.csv</a>    statistics per day
├── <a href="#statistics-tables">ProPASS_WideFormat_MasterFile.csv</a>           statistics per participant
├── <a href="#statistics-tables">Actipass_Events_LongFormat_MasterFile.csv</a>   statistics per event/hour
├── <a href="#statistics-tables">ProPASS_LongFormat_MasterFile.csv</a>           wide table in long format
├── <a href="#epoch_data">epoch_data\</a>                                 epoch time series
├── <a href="#tool-outputs">1S_CSV_Export\</a>, <a href="#tool-outputs">SleepData_Export\</a>, ...      tool outputs
├── <a href="#backups">Backups\</a>                                    replaced tables
└── <a href="#crashlogs">crashLogs\</a>                                  crash logs
</pre>

## ProjectSettings

```text
ProjectSettings\
├── Actipass_UI.conf             settings (desktop app)
├── AktDetect_UI.conf            algorithm parameters (desktop app)
└── Actipass_StatsTables.json    settings that made the statistics tables (both apps)
```

The desktop app keeps the settings of the project here: `Actipass_UI.conf` (the settings you choose in the app) and
`AktDetect_UI.conf` (the [algorithm parameters](Adjusting-algorithm-parameters,-and-options-which-are-not-exposed-via-GUI)).
When you open the project again, the desktop app uses these settings. See [Project](Desktop-App-Manual-Project). The
classic app keeps its settings for all projects in `%APPDATA%\Actipass` instead.

`Actipass_StatsTables.json` (both apps; before 2026.12.8 it was in the project folder itself and is moved here at
the next statistics run): for each [statistics table](#statistics-tables), the settings that change its columns
(table format, days, stat domains, bouts, trunk variables, calf). Before a statistics run, Actipass compares them
with the new settings and warns when a table was made with other settings.

## BatchOut

```text
BatchOut\
├── 2026-11-22 14.16.57\                  one folder per batch, named after its start time
│   ├── Actipass_BatchSettings.txt        settings used by the batch
│   ├── Actipass_BatchParameters.txt      algorithm parameters used by the batch
│   ├── Actipass_BatchQC.csv              batch quality-check table
│   ├── Actipass_BatchLog.txt             batch log
│   ├── P001-QC-1.png                     quality-check figure(s)
│   ├── P001-QC.txt                       quality-check notes of the file
│   ├── P001-DiaryQC.txt                  diary check                  (with a diary)
│   ├── P001-Sync-<trunk file>.png        synchronisation              (with trunk or calf)
│   └── ...                               the same for P002, ...
└── 2026-11-23 09.30.12\
```

Quality-check files and logs of each batch. Within **BatchOut**, each batch has its own folder named after its start
time, **"yyyy-MM-dd HH.mm.ss"**.

1. The quality-check figures (**"SubjectID-QC-#.png"**) summarise the settings, warnings, and the activities,
   postures and diary of each file. They are very useful for a visual quality check of a batch
   ([example quality-check figure](https://user-images.githubusercontent.com/26480941/224732071-aa7220bb-e79e-417e-b4de-e35b083574f1.png)).
   - Tip: browse them on the [Quality check](Desktop-App-Manual-Quality-check) page of the desktop app, or with the
     preview pane of Windows File Explorer.
2. The batch quality-check table **"Actipass_BatchQC.csv"** has the quality-check flags and other metadata of each
   file: start and stop of the measurement and of the wear period, detected orientations, automatic individual
   calibration (reference positions), device calibration, outlier flags and error flags. The flags are explained in
   [Quality check](Desktop-App-Manual-Quality-check#flags).
3. **"Actipass_BatchSettings.txt"** and **"Actipass_BatchParameters.txt"** have all the settings and algorithm
   parameters the batch used. If you have forgotten which settings a batch used, look here.
4. **"Actipass_BatchLog.txt"** is the batch log.
5. For each file, **"SubjectID-QC.txt"** has the quality-check notes, **"SubjectID-DiaryQC.txt"** the result of the
   diary check (with a diary), and **"SubjectID-Sync-….png"** shows the synchronisation of the trunk or calf file with
   the thigh file.

## IndividualOut

```text
IndividualOut\
├── P001\
│   ├── P001 - Activity_per_s.mat         activity, steps, diary events, bedtime per second
│   ├── P001 - Metadata.mat               daily quality-check metadata
│   ├── P001 - DailyActivity.csv          daily activity times
│   ├── P001 - EventAverageTimes.csv      activity times per diary event
│   ├── P001 - bedtime.csv                times in bed and sleep
│   ├── P001 - Activity Histogram-WeekDays.csv, -Weekends.csv
│   ├── P001 - Warnings.txt               warnings and errors of this file
│   ├── *.png                             activity figures, histograms  (Visualizations full)
│   ├── P001 - Daily_TrunkData.csv        trunk variables               (with trunk)
│   ├── P001 - Event_TrunkData.csv
│   ├── P001 - seated_segments.csv        seated transport              (Transport detection on)
│   ├── SitProfiles\
│   ├── P001 - PAEE.bin                   energy expenditure per 10 s   (raw+posture)
│   └── P001 - IntAlgOut.txt              log of the intensity calculation (raw+posture)
└── P002\
```

Intermediate results of the batch processes, in one folder per participant:

- **"SubjectID - Activity_per_s.mat"**: the activity, steps, diary events, times in bed and sleep intervals of every
  second. The statistics are generated from this file. **"SubjectID - Metadata.mat"** has the daily quality-check
  metadata.
- **"SubjectID - DailyActivity.csv"**, **"SubjectID - EventAverageTimes.csv"** and the activity histograms: daily
  activity times, times per diary event, and time-of-day profiles.
- **"SubjectID - bedtime.csv"**: the times in bed and sleep found by the bedtime and sleep algorithms.
- **"SubjectID - Warnings.txt"**: the errors and warnings of processing this file.
- With **Visualizations** `full`: weekly activity figures, histograms and pie charts, which can be used as feedback to
  the participants.
- With a trunk accelerometer: the trunk variables (**"Daily_TrunkData.csv"**, **"Event_TrunkData.csv"**), see
  [Actipass trunk variables](Actipass-trunk-variables).
- With **Transport detection** on: **"seated_segments.csv"** and the **SitProfiles** folder.
- With the `raw+posture` intensity algorithm (`raw+posture (M)` or `raw+posture (R)`): **"PAEE.bin"** (per 10 s
  window: the time, activity, energy expenditure (PAEE) and the features the models use, in an Actipass binary
  table) and **"IntAlgOut.txt"** (the log of the intensity calculation). See
  [How intensity is calculated](How-intensity-is-calculated-by-Actipass). Before version 2026.11.7 the PAEE was
  saved as **"PAEE.csv"**, with the intermediate files "rawAcc.mat", "ActOnly1s.mat" and
  "intensity_calculation.rds"; these are no longer written, and are deleted when an ID is processed again. The
  statistics still read the "PAEE.csv" of projects processed earlier.

These files are for quality checks and preliminary analyses. For final results, generate the statistics (desktop app:
[Statistics](Desktop-App-Manual-Statistics); classic app:
[Generating final statistics](Actipass-User-Guide#generating-final-statistics)).

## QC_Distributions

```text
QC_Distributions\
├── Actipass_Daily_LongFormat_QCFile.xlsx     daily quality-check master table
├── <activity> - Distributions.png            histogram of the daily times of an activity
├── <activity> - SubjectID - Distributions.xlsx
└── Group Activity Histogram-WeekDays.csv, -Weekends.csv
```

Made when **Visualizations** is `full` or `extra`. Histograms (**"<activity> - Distributions.png"**) of the daily
times of each activity type, valuable for an overall quality check and to find outliers. The Excel files
(**"<activity> - SubjectID - Distributions.xlsx"**) show which participants are in each bin. Tip: open one in Excel
and zoom out to see an upside-down histogram with the participant IDs.

**"Actipass_Daily_LongFormat_QCFile.xlsx"** is the daily quality-check master table: one row per file and day, with
the daily quality-check flags.

## Actipass_QC_MasterFile.xlsx

The master quality-check table: the batch quality-check tables of all batches merged ([see above](#batchout)). When a
file is processed again, its row is replaced. You can change the **QC_Status** of a file after a manual check (in the
desktop app on the [Quality check](Desktop-App-Manual-Quality-check) page); the statistics use it to exclude files.

## Statistics tables

```text
MyProject\
├── Actipass_Daily_LongFormat_MasterFile.csv    one row per participant and day   (Daily, Daily+Events)
├── ProPASS_WideFormat_MasterFile.csv           one row per participant           (Daily, Daily+Events)
├── Actipass_Events_LongFormat_MasterFile.csv   one row per event or hour         (Events, EventsNoBreak, Hourly, Daily+Events)
└── ProPASS_LongFormat_MasterFile.csv           the wide table in long format     (tool)
```

Made when the statistics are generated, depending on the table format (in brackets). The variables are defined in
[Actipass variable definitions](Actipass-variable-definitions). New rows are merged into an existing table: rows of the
same participants are replaced, rows of other participants are kept. A table that does not fit the new one (for example
after you changed the bout variables) is moved to [Backups](#backups).

- **Actipass_Daily_LongFormat_MasterFile.csv**: the main result file, with the data of one or several batches by
  calendar day. It is a long-format table (one row per participant and day) with all days, valid and invalid (not
  enough wear time and other exclusions), and the quality-check columns of each day.
- **ProPASS_WideFormat_MasterFile.csv**: the same day-based variables for ProPASS projects, as a wide-format table (one
  row per participant), with only the **valid days**, by default the first 7
  ([ProPASS criteria](ProPASS-daily-validity-criteria)). The variable names get the day number as suffix, for example
  `Sit_1`, followed by the averages over these days (`Sit_Avg`).
- **Actipass_Events_LongFormat_MasterFile.csv**: one row per diary-defined interval (an "event") or per clock hour.
  Unlike days, events are not checked for validity.
- **ProPASS_LongFormat_MasterFile.csv**: the ProPASS wide table converted to long format with a tool.

## epoch_data

```text
epoch_data\
├── P001 - epoch_data.csv
└── P002 - epoch_data.csv
```

The epoch time series of each participant (1 s, 10 s or 60 s), with the intensity (MET or PAEE) of each epoch, made
with **Save epoch level time series** when the statistics are generated. See
[Export 1 s data or save the epoch level time series?](Desktop-App-Manual-Statistics#export-1-s-data-or-save-the-epoch-level-time-series)

## Tool outputs

```text
MyProject\
├── 1S_CSV_Export\                       Export 1 s data as CSV
│   └── P001 - Activity_per_s.csv
├── SleepData_Export\                    Merge sleep data
├── STS_Export_<filter>_<calibration>\   Sit-to-stand angular velocity
├── Clinical_STS_Counts\                 Clinical sit-to-stand counts
└── WBV_DATA_Filled_all_sitting_segments.csv   WBV prediction
```

Outputs of the tools, each with its tool log. See [Tools](Desktop-App-Manual-Tools).

## Backups

```text
Backups\
├── Actipass_QC_MasterFile_Renamed_Old_2026-11-23 09.30.12.xlsx
└── Actipass_Daily_LongFormat_MasterFile_Renamed_Old_20261125 134337.csv
```

Earlier versions of master tables that were replaced because they did not fit the new ones (for example after changing
the table format or the bout variables).

## crashLogs

```text
crashLogs\
└── 2026-11-25 13.37.52_CrashLog.txt
```

Crash logs with information for the developers if something went wrong. Attach the crash log when you report a
problem in [GitHub discussions](https://github.com/Ergo-Tools/ActiPASS/discussions).
