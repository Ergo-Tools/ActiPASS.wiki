# Process

On the **Process** page you check what the next batch will do, start it, follow its progress and see its result. A batch processes the chosen accelerometer files with the project's settings and adds its results to the project. It is the **Process Start** step of the classic GUI (step 6 of [ActiPASS diary and device calibration](ActiPASS-User-Guide#actipass-diary-and-device-calibration) in the User Guide): Actipass processes the accelerometer files, shows a progress bar, and fills the project folder with the results of the batch. You can cancel the batch at any time.

If the engine is not ready, the page says **Waiting for the engine (see Engine)**; see [Engine](ActiPASS-Manual-Engine#connection).

> 🖼️ **Image placeholder:** the Process page before a start: the batch overview, the Intensity algorithm and Visualizations boxes, a "Please check" list and the Start batch button

## Batch

The **Batch** card summarises the inputs of the next batch, so you can check them in one place before you start:

| Line | Shows | Set on |
|---|---|---|
| **Project** | The project folder. | [Project](ActiPASS-Manual-Project#open-a-project) |
| **Files** | The number of files and the device type, for example `25 Axivity CWA`. | [Data](ActiPASS-Manual-Data#accelerometer-files) |
| **ID format** | The ID format, and for **start** or **end** the ID length. | [Data](ActiPASS-Manual-Data#subject-ids-and-orientation) |
| **Orientation** | Flipped or not flipped, rotated or not rotated. | [Data](ActiPASS-Manual-Data#subject-ids-and-orientation) |
| **Diary** | The diary file, or **none**. | [Diary & calibration](ActiPASS-Manual-Diary-and-calibration#diary) |
| **Calibration** | The device calibration file, or **none**. | [Diary & calibration](ActiPASS-Manual-Diary-and-calibration#device-calibration-file) |
| **Trunk / calf** | The trunk setting (off, back, front) and the calf setting (off, on). | [Data](ActiPASS-Manual-Data#trunk-and-calf-accelerometers) |
| **Mode** | **ProPASS** or **Advanced**, **(evaluation)** in evaluation mode, and the licence type. | [Settings](ActiPASS-Manual-Settings#mode) |

A **—** means that nothing is chosen yet.

Two settings can also be changed here. Like all settings, they are saved with the project.

### Intensity algorithm

How activity intensity is calculated. Default: **posture**.

- **posture**: from the detected postures and activities only.
- **raw+posture**: from the raw accelerometer data and the postures, with an R module. This needs a 64-bit installation of [R](https://www.r-project.org/) on Windows. When the batch starts, Actipass looks for R and installs the R libraries it needs if they are missing. If R cannot be found, or the libraries cannot be installed, the batch stops with an error that says so.

This setting can be changed in ProPASS mode. It is also on the [Settings](ActiPASS-Manual-Settings#processing) page.

### Visualizations

Which figures are made. Default: **QC**.

- **off**: no figures.
- **QC**: one [quality check figure](ActiPASS-project-folder-structure#1-batchout) per subject and the batch's quality check files. Recommended when you process many files.
- **full**: also individual figures, histograms and pie charts, which can be used for participant feedback or a quick overview of the results.

The quality check figures are shown on the [Quality check](ActiPASS-Manual-Quality-check) page, so with **off** there is nothing to look at there. A fourth choice, **extra**, is on the [Settings](ActiPASS-Manual-Settings#figures-and-output) page. This setting can be changed in ProPASS mode.

## Start processing

### Needed before Start

The card lists everything that is still missing under **Needed before Start**, each with the page where you fix it in brackets, for example **Choose a diary or 'No diary'. (Diary & calibration)**. The **Start batch** button stays disabled until the list is empty. The checks are:

- **The engine is not connected.** (Engine)
- **Open a project folder.** (Project)
- **Choose accelerometer files.**, **Choose the sensor placement.**, **Choose the trunk accelerometer folder.**, **Choose the calf accelerometer folder.**, and the reading and ID update messages (Data)
- **Choose a diary or 'No diary'.** and **Choose a calibration file or 'No calibration file'.** (Diary & calibration)

### Please check

Warnings are listed under **Please check**. They do not stop the batch, but the result may not be what you meant. Examples are a message about the chosen files, trunk or calf files that will not be used, subjects without a trunk or calf file, and a trunk/calf setup that differs from the earlier batches of the project. See [Checks on this page](ActiPASS-Manual-Data#checks-on-this-page) on the Data page for the full list. Warnings about the project itself, such as a master QC table that cannot be read, are listed too.

The sidebar shows the same checks: a **!** next to a page means that it has warnings, and a **✓** that it is complete.

### Start batch

Click **Start batch**.

1. If there are warnings, Actipass lists them and asks **Start the batch anyway?** Click **Start** to go on or **Cancel** to fix them first.
2. With more than ten files, Actipass reminds you that the batch can take a long time and that all settings should be correct. Click **Proceed** to start.

When the batch starts, Actipass:

- saves the project's settings in its `ProjectSettings` folder,
- creates the project folders `crashLogs`, `IndividualOut` and `Backups` if they do not exist,
- creates the batch folder `BatchOut/<yyyy-MM-dd HH.mm.ss>` with the batch log `Actipass_BatchLog.txt`,
- reads the diary and the calibration file,
- for **raw+posture**, checks R and its libraries,
- processes the files one by one.

In evaluation mode, Actipass also writes a `ReadMe.txt` into the project folder. <!-- TODO check: what the evaluation ReadMe says -->

See [ActiPASS project folder structure](ActiPASS-project-folder-structure) for the files a batch writes.

### Progress

While the batch runs:

- the **Processing** card shows a progress bar and what is being done, for example the file being processed,
- the top bar shows **Running batch** with the batch name, the progress and a **Cancel** button,
- the lines of the batch log appear in the [log](ActiPASS-User-Manual#log) as they are written,
- the **Process** entry in the sidebar shows a spinner, and the other workflow pages show a lock: you can look at them, but not change anything. The [Quality check](ActiPASS-Manual-Quality-check) page shows only a notice until the batch has finished.
- the project cannot be changed or closed.

You can keep using other parts of the app, but the engine processes one job at a time, so other jobs (statistics, tools) must wait.

### Cancel

Click **Cancel** on this page or in the top bar to stop the batch. Actipass stops after the step it is working on. The page then says **Batch canceled** (or shows the result heading **Canceled**), the log has a warning, and the **Process** entry in the sidebar shows **!**. A canceled batch is not added to the master QC table. Its folder stays in `BatchOut` and is listed as unfinished on the Project page, where you can delete it (see [Clean unfinished batches](ActiPASS-Manual-Project#clean-unfinished-batches)).

<!-- TODO check: whether files finished before the cancel keep their outputs in IndividualOut -->

### Errors

If the batch stops with an error, the page shows the error with the note **Details are in the log and in the project's crashLogs folder.** A crash log (`<time>_CrashLog.txt`) is written to the project's `crashLogs` folder. Errors in single files do not stop the batch: they are recorded in the QC table of that subject (see [Flags](ActiPASS-Manual-Quality-check#flags)).

If you need help, see [ActiPASS FAQ and troubleshooting](ActiPASS-FAQ-and-troubleshooting) and include the crash log when you report a problem.

## Results

When the batch has finished, a card shows the result:

- The heading says how it went: **ActiPASS execution successfully completed**, or **ActiPASS execution completed. But N files could not be processed.**
- A status line, normally **Batch: <name>: Processing finished. Proceed to quality check and then stats generation**.
- A summary of the batch: **Files in batch**, **Manual QC recommended** (QC_Status `Check`), **File errors**, **not enough wear**, **No walking**, **too much other**, **Too much stair** and **not enough sleep intervals**. These are the same counts as in the [Project summary](ActiPASS-Manual-Project#project-summary), for this batch only.
- **Completed in** the time the batch took.
- **Show batch folder** opens the batch folder in File Explorer.

> 🖼️ **Image placeholder:** the result card of a finished batch with its summary

### Orientation warning

After each batch, Actipass compares the default orientation you set on the [Data](ActiPASS-Manual-Data#flipped-inside-out) page with the orientation it detected in the files. If most files (the median) were detected the other way, the card shows a warning such as **Selected default orientations for the batch does not match orientations detected. … Detected orientations: Rotated (upside-down) = 85 %; Flipped (inside-out) = 0 %**, and the status line says **finished with orientations warning. A re-run is recommended with correct default orientations.** The **Process** entry in the sidebar then shows **!**.

Change **Flipped (inside-out)** and **Rotated (upside-down)** on the Data page to match the detected orientations and process the files again in a new batch. Results of a later batch replace those of an earlier batch for the same subjects.

### What happens with the results

The batch's QC table (`Actipass_BatchQC.csv` in the batch folder) is merged into the project's master QC table `Actipass_QC_MasterFile.xlsx`. If the files of the new batch overlap with earlier batches, the newest batch has priority and replaces the earlier results for those subjects. The project summary and the list of batches on the [Project](ActiPASS-Manual-Project#batches) page are updated, and the new batch is selected in the top bar.

Next steps:

1. Check the results on the [Quality check](ActiPASS-Manual-Quality-check) page.
2. Generate the final variables on the [Statistics](ActiPASS-Manual-Statistics) page.

### New batch

Click **New batch** to prepare another batch in the same project. This clears the chosen files, the sensor placement, the diary and calibration choices and the result shown, so you can choose them again. The project's settings and the trunk/calf folders are kept.
