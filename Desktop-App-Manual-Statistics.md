# Statistics

[← Actipass user manual](Desktop-App-User-Manual)

During each batch, Actipass saves the per-second (1 s epoch) data of every subject in the
**IndividualOut** folder of the project (see [project folder structure](Actipass-project-folder-structure)).
The **Statistics** page reads these data and generates the final variables: the statistics tables in the
project folder. You can generate them again at any time with other choices, for example after you have
changed QC statuses on the [Quality check](Desktop-App-Manual-Quality-check) page or processed another batch.

By default (in ProPASS mode) Actipass generates a wide-format table where each row represents a
participant and a long-format table where each row represents a 24 h day (several rows per participant).
For the definitions of the variables, see [Actipass variable definitions](Actipass-variable-definitions).
This page does what the [Generating final statistics](Actipass-User-Guide#generating-final-statistics)
section of the user guide describes for the classic GUI; the differences are noted below.

The page has these parts:

- **Statistics generation**: the choices for the statistics run.
- **Run**: which batches, the epoch data export, and **Generate statistics**.
- **Result**: shown after a run.
- **More outputs**: two tools that convert or export data of the project (**Long-format ProPASS table**
  and **Export 1 s data as CSV**).

Until the engine is connected, the page shows **Waiting for the engine (see Engine).**

> 
<img width="631" alt="image" src="https://github.com/user-attachments/assets/e46417c4-f6f6-46ae-88cd-2bda79b5dc5e" />

 **Statistics:** the Statistics page with the Statistics generation card, the Run card and the More outputs cards

## Statistics generation

These choices correspond to the statistics panel of the classic GUI (see
[Stat generation steps](Actipass-User-Guide#stat-generation-steps)). Unlike in the classic GUI, they are saved with the project
settings (in the **ProjectSettings** folder of the project) as soon as you change them, so the next run
uses them again.

Other options that affect the statistics are on the [Settings](Desktop-App-Manual-Settings) page:
[Statistics options](Desktop-App-Manual-Settings#statistics-options) (TAI filter, walk MET,
treat diary time-in-bed as leisure), [Bouts](Desktop-App-Manual-Settings#bouts), and the **Valid duration** of
the [Quality check thresholds](Desktop-App-Manual-Settings#quality-check-thresholds).

- **Restore defaults (n)** (top right of the card) sets the *n* changed settings of this section back to
  the Actipass defaults.
- All settings of this section can be changed in **ProPASS mode** too (see [Mode](Desktop-App-Manual-Settings#mode)).
  Turning ProPASS mode on or off keeps their values.
- The settings are read only while a batch or a statistics run is in progress, and when no project is open.

### Table format

Which statistics tables are generated.

| Choice | Meaning |
|---|---|
| `Daily` | Daily tables: the wide-format ProPASS table (one row per subject) and the long-format daily table (one row per day). |
| `Events` | A table with one row per diary event (interval). Events are split at midnight. |
| `EventsNoBreak` | As `Events`, but an event that continues past midnight stays one row. |
| `Daily+Events` | Both the daily tables and the events table. |
| `Hourly` | A table with one row per clock hour (the diary is not used for the intervals). |

Default: `Daily`. See [Actipass project folder structure](Actipass-project-folder-structure) for the file names.

### File exclusion

Which participants (files) are left out, based on the **QC_Status** column of the master QC table
`Actipass_QC_MasterFile.xlsx`. You can change the QC status on the [Quality check](Desktop-App-Manual-Quality-check#qc-status) page.

| Choice | Files used |
|---|---|
| **NotOK** (default) | Files with QC status **OK** or **Check**. Only files with file loading or processing errors, or where no day has enough wear time, (status **NotOK**) are left out. |
| **NotOK+Check** | Only files with QC status **OK**. Files where a manual quality check is suggested (**Check**) are left out as well. |
| **None** | All files that have a QC status, whatever it is. |

If no file is left after the exclusion, the run stops with **No valid data found for stats generation**.

### Valid day criteria

How valid days are defined.

| Choice | Meaning |
|---|---|
| **ProPASS** (default) | Days that pass the [ProPASS daily validity criteria](ProPASS-daily-validity-criteria): at least 20 hours of wear time and no auto-detected problems (for example no walking together with too much "other" activity, sensor errors, missing sleep intervals). These are the days whose **Day_QC** is not **NotOK**. |
| **only wear-time** | Only the wear time counts: days with at least the **Valid duration** set on the [Settings](Desktop-App-Manual-Settings#quality-check-thresholds) page (default 20 h). |

### Days to generate stats for

The number of days *N* (1 to 31, default **7**) for which statistics are generated in the wide-format
ProPASS table `ProPASS_WideFormat_MasterFile.csv`. When a participant has more than *N* valid days,
the days are picked as set in **Day selection**. When a participant has fewer valid days, the variables
of the remaining days are filled with NaN (empty) values.

This setting applies only to the wide-format table. The long-format daily table
`Actipass_Daily_LongFormat_MasterFile.csv` contains all days.

### Day selection

How the days are picked when a participant has more valid days than **Days to generate stats for**.
Like that setting, it applies only to the wide-format ProPASS table.

| Choice | Meaning |
|---|---|
| **first valid days** (default) | The first *N* valid days. |
| **pick window: optimal work/leisure** | *N* consecutive valid days (a continuous window) whose ratio of work days to leisure days is closest to 5:2. If there are only work days or only leisure days, the window with the most of them. |
| **pick days: optimal work/leisure** | Separate valid days: first up to 5/7 of *N* work days (rounded up), then leisure days, then other valid days to fill up to *N*, in date order. |

Work days and leisure days come from the diary: a day is a work day when it has time in a stat domain
whose name contains "Work", and a leisure day when it has time in a stat domain whose name contains
"Leisure" (and it is not a work or sick day). The work/leisure options therefore need a diary with such
events and matching **Stat domains**. Without them, the first valid days are used.

### Stat domains

The domains (diary-defined intervals such as work or leisure) for which variables are generated,
separated by spaces. The names must match the events of the [diary](Actipass-diary-file-format); how they
are matched is set in **Diary matching**. The default is empty (no domains).

Typical values are `Work Leisure`, or for example `Work Leisure WorkFromHome Driving`, with the event names your
diaries use (see the [diary example](https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx),
which uses `Work`, `Leisure` and `Night`). The special diary events `NE`, `X`, `MNW`, `Start`/`Stop` and `Ref` are
not stat domains.

Use stat domains only when a diary containing the times of the different domains or intervals exists.

**Time in bed (`Bed`, `bedtime`, `Night`)** can be a stat domain like any other event, for example
`Work Leisure Night`: its variables then describe the diary time in bed (prefix `Night_`). These events are also
special in processing, whatever the stat domains are: depending on the settings they are used as times-in-bed
([Time-in-bed algorithm](Desktop-App-Manual-Settings#time-in-bed-algorithm) `diary`), all sitting in them is lying
([Lying algorithm](Desktop-App-Manual-Settings#lying-algorithm) `diary`), and they are the night periods of the
[Non-wear correction for time-in-bed](Desktop-App-Manual-Settings#non-wear-correction-for-time-in-bed).

When no time-in-bed domain is given, the diary time in bed counts as leisure if **Treat diary time-in-bed as
leisure** is on and `Leisure` is a stat domain (see [Statistics options](Desktop-App-Manual-Settings#statistics-options)).
When a time-in-bed domain is given, it is not counted as leisure. With **Diary matching** `Inclusive`, the domain
`Bed` also matches `bedtime` events (and `Night` any event whose name contains "night"); use `Strict` to keep them
apart.

### Diary matching

How the **Stat domains** are matched against the diary events.

| Choice | Meaning |
|---|---|
| **Inclusive** (default) | Events that contain the domain name match. For example the domain `Work` matches the events `Work`, `WorkFromHome` and `WorkCommute`. Upper and lower case do not matter. |
| **Strict** | Only events with exactly the domain name match (upper and lower case do not matter). |

## Run

> 
<img width="905" alt="image" src="https://github.com/user-attachments/assets/eb7145d2-7976-4aff-a691-20e8531832bf" />

 **Statistics options:** the Run card with "Selected batch only" chosen and the epoch export set to 10 s

Which files the run uses:

- **All batches of the project**: all files of the master QC table (after **File exclusion**).
- **Selected batch only**: only the files of the batch chosen in the list next to it. The list holds the
  project's batches and shows the [selected batch](Desktop-App-Manual-Project#selected-batch) of the app: choosing
  another batch here selects it in the top bar, on the Project page and, when it shows a batch table, on Quality check too. If the batch has no batch QC table
  (for example the batch did not finish), the run stops with **No data found for batch …**.

**Save epoch level time series (CSV, folder epoch_data)**: the classic GUI asks this in a dialog after
**Generate Stats**; here you choose it beforehand. It also saves the time series of every
participant as a CSV file `epoch_data/<ID> - epoch_data.csv` in the project folder.

| Choice | Meaning |
|---|---|
| **No** (default) | No epoch data. |
| **1 s** | The per-second data. |
| **10 s**, **60 s** | The data at 10 s or 60 s epochs: the mean of the numeric columns (steps, temperature, SVM, MET or paee) and the most frequent value of the others (activity, event, bedtime, sleep interval). |

Besides the per-second activity data of processing, the epoch time series has the **intensity of each
epoch**: a `MET` column with the `posture` intensity algorithm, or a `paee` column (energy expenditure in
kJ/kg/min) with `raw+posture`. These values are calculated during statistics generation, with the statistics
options (TAI filter, Walk MET, personal data), so they are the values the intensity classes of the result tables
come from. Non-wear and excluded seconds are set to −1 (before the TAI filter). See
[How intensity (MET) is calculated by Actipass](How-intensity-is-calculated-by-Actipass). For the per-second
activity data alone, without statistics, use [Export 1 s data as CSV](#export-1-s-data-as-csv).

The epoch data are saved only with the **Daily** and **Daily+Events** table formats, and only for the participants
included in the statistics (after the QC exclusion and **Selected batch only**).

Below the options, the card lists the options of the [Settings](Desktop-App-Manual-Settings#statistics-options)
page that the run uses as well: TAI filter, walk MET, bouts and valid duration. The link
**Statistics options…** at the end of that line opens the Settings page at its Statistics options section.

**Generate statistics** starts the run. It is not available, and the card says why, when:

- no project is open (**Open a project (Project).**);
- the project has no processed data yet (**This project has no processed data yet: run a batch first (Process).**);
- Actipass runs in evaluation mode (**Actipass is running in evaluation mode: statistics generation is disabled.**);
- **Selected batch only** is chosen but no batch (**Choose a batch.**);
- another job runs (**Another job is running (…)**).

While the run is in progress, a progress bar and the current step are shown, and the other workflow pages
are read only. **Cancel** stops the run; the result then says **Statistics generation canceled**.

Before it processes any ID, the run checks the project (since Actipass 2026.12.5; the checks run when you
click **Generate statistics**, and also in the classic app). If something stops the run, a message says what
to change and nothing is generated:

- the master QC table is missing, the selected batch has no IDs in it (its IDs were processed again in a
  later batch, or the batch did not finish), or no ID is left after the [File exclusion](#file-exclusion);
- the trunk or calf accelerometer is on, but the project has no trunk or calf data;
- trunk event variables of a batch do not match the table format (**EventsNoBreak**);
- a statistics table that will be written is open in another program, for example Excel: close it and try again.

Warnings are listed, and you choose **Generate** or **Cancel**:

- with the **raw+posture** intensity algorithm: batches processed with **posture** (their IDs are left out;
  process them again with raw+posture);
- the selected batches were processed with different settings (Actipass version, lying, time-in-bed or sleep
  algorithm, non-wear correction, intensity or cadence algorithm), or a batch has no settings file;
- batches were processed with the trunk or calf accelerometer, but it is off in the statistics;
- an existing statistics table was made with other settings that change its columns (table format, days,
  stat domains, bouts, trunk variables, calf). If its columns differ, it is backed up and replaced (see
  [Result](#result)), and then holds only the IDs of this run. Actipass remembers these settings for each
  table in `ProjectSettings\Actipass_StatsTables.json` in the project folder.

When the run starts, Actipass checks the files of every ID once (the progress says **Checking the files of
the *n* IDs**; this can take some seconds for a large project on a network drive). IDs whose processed files
are missing (for example deleted) are left out, and the warnings of the run list them. With **Lie** or **Sit**
bout variables or [stat domains](#stat-domains), the metadata of each ID are read here too, and the warnings
list the IDs processed without lying detection and the IDs without matching diary events.

Statistics options that do not work together are changed when you set them, with a message in the log:
**Individual RMR for raw+posture** needs **Use personal data** and the raw+posture intensity algorithm, and
bouts need at least one bout variable.

## Personal data

When **Use personal data** is on ([Settings > Statistics options](Desktop-App-Manual-Settings#use-personal-data)),
the **Run** card shows **Personal data file…**: choose a CSV or Excel table with one row per person and the
columns

| Column | Contents |
|---|---|
| `SubjectID` | the subject ID, as in the master QC table (compared as text, like the diary IDs) |
| `Age` | age in years |
| `Sex` | `M` or `F` (`Male`/`Female` also accepted) |
| `Height` | body height in cm |
| `Weight` | body weight in kg |

Column names are not case-sensitive and other columns are ignored. The file is remembered with the project, so you
choose it once. Values out of range (age 0–120, height 50–250 cm, weight 10–300 kg) are not used, and for a
duplicate ID the first row is used; a warning says so.

The height is used in the cadence-MET equation (**Walk MET** `regression`) and, with **Individual RMR for
raw+posture**, age, sex, height and weight give the person's resting metabolic rate for the PAEE intensity
cut-offs. Persons without personal data keep the defaults, and the warnings of the run list them. The personal
values are not written to the statistics tables.

## Result

After the run, the **Result** card shows:

- **Statistics generated in *n* s. The tables are in the project folder.**
- Warnings, if any. An existing table that does not fit the new one (for example after you changed the
  table format or the bout variables) is not overwritten silently: it is copied to the **Backups** folder
  of the project as `<table name>_Renamed_Old_<date time>.csv` and a warning tells you so.
- The statistics tables of the chosen table format that exist in the project folder, each with
  **Show** (opens the folder with the file selected):

| Table format | Tables |
|---|---|
| **Daily** | `Actipass_Daily_LongFormat_MasterFile.csv` (one row per participant and day), `ProPASS_WideFormat_MasterFile.csv` (one row per participant) |
| **Events**, **EventsNoBreak**, **Hourly** | `Actipass_Events_LongFormat_MasterFile.csv` (one row per event, i.e. diary-defined interval, or per hour) |
| **Daily+Events** | all three tables |

The new rows are merged into the existing tables: rows of the same participants are replaced, rows of
other participants are kept. So you can generate statistics for one batch without losing the results of
earlier batches. See [Actipass variable definitions](Actipass-variable-definitions) and
[project folder structure](Actipass-project-folder-structure) for the tables.

If the run fails, the card shows the error in red and the log has the details. For unexpected errors a
crash log is written to the **crashLogs** folder of the project.

## Long-format ProPASS table

A card under **More outputs**. **Convert** converts the wide-format ProPASS table
`ProPASS_WideFormat_MasterFile.csv` (one row per participant) to long format with one row per day:
`ProPASS_LongFormat_MasterFile.csv` in the project folder. This is the classic GUI's
**Convert wide format ProPASS master table to long format**.

- Each row has the participant columns (SubjectID, QC_Status, Batch, Sensor_Errs) and the variables of
  one day. Days without a date are left out; the rows are sorted by SubjectID and date; the bout
  variables are placed last.
- An existing `ProPASS_LongFormat_MasterFile.csv` is overwritten.
- There are no options. The tool has no file exclusion of its own: it converts the rows of the
  wide-format table, which already reflect the **File exclusion** of the statistics run.
- Unavailable when no project is open (**Open a project first.**). If the wide-format table does not exist,
  the tool stops with **No wide-format ProPASS master table: generate the statistics (Daily table format) first.**
- Available in ProPASS mode.

When it has finished, the card shows **Long format ProPASS master table saved: …** and
**Show in folder**. The tool log `Actipass_ToolLog.txt` (see [Tools](Desktop-App-Manual-Tools)) is written to
the project folder.

## Export 1 s data as CSV

A card under **More outputs**. **Export** writes the per-second activity data of every processed
participant as CSV files: `1S_CSV_Export/<ID> - Activity_per_s.csv` in the project folder. The data come
from `IndividualOut/<ID>/<ID> - Activity_per_s.mat`. This is the classic GUI's **Export 1s data as CSV**.

- All participants of the master QC table are exported; there is no file exclusion. Participants without
  a per-second data file are skipped.
- Existing CSV files are overwritten.
- There are no options.
- Unavailable when no project is open (**Open a project first.**) or the project has no processed data
  (**No processed data yet.**). Available in ProPASS mode.
- **Cancel** stops the export after the current file; the files already written stay.

When it has finished, the card shows **1s data in csv format exported for *n* of *m* subject(s) to: …**
and **Show in folder**. It is shown as a warning when only some participants could be exported, and as an
error when none could. The tool log `Actipass_ToolLog.txt` is written to the **1S_CSV_Export** folder.

The export only converts the per-second data saved by processing to CSV: the columns `DateTime`, `Activity`,
`Steps`, `Temperature`, `SVM`, `Event`, `Bedtime` and `SleepInterval`. It has **no intensity values** (no MET or
PAEE), because those are calculated only when the statistics are generated.

### Export 1 s data or save the epoch level time series?

| | Export 1 s data as CSV | Save epoch level time series |
|---|---|---|
| Where | **More outputs** card, any time after processing | Option of the [Run](#run) card, saved when the statistics are generated |
| Folder | `1S_CSV_Export/<ID> - Activity_per_s.csv` | `epoch_data/<ID> - epoch_data.csv` |
| Epoch | 1 s | 1 s, 10 s or 60 s |
| Activity, steps, temperature, SVM, event, bedtime, sleep interval | yes | yes |
| Intensity of each epoch (`MET` or `paee`) | no | yes, with the statistics options |
| Participants | all of the master QC table | those included in the statistics |

Use **Save epoch level time series** when you need the intensity (MET or PAEE) of each epoch, or 10 s or 60 s
epochs.
