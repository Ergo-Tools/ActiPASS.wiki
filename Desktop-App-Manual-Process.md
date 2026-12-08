# Process

On the **Process** page you check what the next batch will do, start it, follow its progress and see its result. A batch processes the chosen accelerometer files with the project's settings and adds its results to the project. It is the **Process Start** step of the classic GUI (step 6 of [Actipass diary and device calibration](Actipass-User-Guide#actipass-diary-and-device-calibration) in the User Guide): Actipass processes the accelerometer files, shows a progress bar, and fills the project folder with the results of the batch. You can cancel the batch at any time.

If the engine is not ready, the page says **Waiting for the engine (see Engine)**; see [Engine](Desktop-App-Manual-Engine#connection).

> 
<img width="972" alt="image" src="https://github.com/user-attachments/assets/d831f459-1ef3-4a9f-82e9-a04b74479a71" />

 **Process:** the Process page before a start: the batch overview, the Visualizations box, a "Please check" list and the Start batch button

## Batch

The **Batch** card summarises the inputs of the next batch, so you can check them in one place before you start:

| Line | Shows | Set on |
|---|---|---|
| **Project** | The project folder. | [Project](Desktop-App-Manual-Project#open-a-project) |
| **Files** | The number of files and the device type, for example `25 Axivity CWA`. | [Data](Desktop-App-Manual-Data#accelerometer-files) |
| **ID format** | The ID format, and for **start** or **end** the ID length. | [Data](Desktop-App-Manual-Data#subject-ids-and-orientation) |
| **Orientation** | Flipped or not flipped, rotated or not rotated. | [Data](Desktop-App-Manual-Data#subject-ids-and-orientation) |
| **Diary** | The diary file, or **none**. | [Diary & calibration](Desktop-App-Manual-Diary-and-calibration#diary) |
| **Calibration** | The device calibration file, or **none**. | [Diary & calibration](Desktop-App-Manual-Diary-and-calibration#device-calibration-file) |
| **Trunk / calf** | The trunk setting (off, back, front) and the calf setting (off, on). | [Data](Desktop-App-Manual-Data#trunk-and-calf-accelerometers) |
| **Intensity** | The intensity algorithm: **posture**, **raw+posture (M)** or **raw+posture (R)**. | [Settings](Desktop-App-Manual-Settings#intensity-algorithm) |
| **Mode** | **ProPASS**, **Advanced** or **Evaluation/ProPASS** (evaluation mode), and the licence type. | [Settings](Desktop-App-Manual-Settings#mode) |

A **—** means that nothing is chosen yet.

One setting can also be changed here. Like all settings, it is saved with the project. The intensity algorithm is
set on the [Settings](Desktop-App-Manual-Settings#intensity-algorithm) page.

### Visualizations

Which figures are made. Default: **QC**.

- **off**: no figures.
- **QC**: one [quality check figure](Actipass-project-folder-structure#batchout) per subject and the batch's quality check files. Recommended when you process many files.
- **full**: also individual figures, histograms and pie charts, which can be used for participant feedback or a quick overview of the results.

The quality check figures are shown on the [Quality check](Desktop-App-Manual-Quality-check) page, so with **off** there is nothing to look at there. A fourth choice, **extra**, is on the [Settings](Desktop-App-Manual-Settings#figures-and-output) page. This setting can be changed in ProPASS mode.

## Start processing

### Needed before Start

The card lists everything that is still missing under **Needed before Start**, each with the page where you fix it in brackets, for example **Choose a diary or 'No diary'. (Diary & calibration)**. The **Start batch** button stays disabled until the list is empty. The checks are:

- **The engine is not connected.** (Engine)
- **Open a project folder.** (Project)
- **Choose accelerometer files.**, **Choose the sensor placement.**, **Choose the trunk accelerometer folder.**, **Choose the calf accelerometer folder.**, and the reading and ID update messages (Data)
- **Choose a diary or 'No diary'.** and **Choose a calibration file or 'No calibration file'.** (Diary & calibration)
- **The chosen diary was not found: …** and **The chosen calibration file was not found: …**, when the chosen file does not exist (any more) (Diary & calibration; see [Diary](Desktop-App-Manual-Diary-and-calibration#diary))

### Please check

Warnings are listed under **Please check**. They do not stop the batch, but the result may not be what you meant. Examples are a message about the chosen files, trunk or calf files that will not be used, subjects without a trunk or calf file, and a trunk/calf setup that differs from the earlier batches of the project, and the **raw+posture** intensity algorithm, which is experimental (Settings). See [Checks on this page](Desktop-App-Manual-Data#checks-on-this-page) on the Data page for the full list. Warnings about the project itself, such as a master QC table that cannot be read, are listed too.

The sidebar shows the same checks: a **!** next to a page means that it has warnings, and a **✓** that it is complete.

### Start batch

Click **Start batch**.

1. If there are warnings, Actipass lists them and asks **Start the batch anyway?** Click **Start** to go on or **Cancel** to fix them first.
2. With 50 files or more, Actipass reminds you that the batch can take a long time and that all settings should be correct. Click **Proceed** to start.

When the batch starts, Actipass:

- saves the project's settings in its `ProjectSettings` folder,
- creates the project folders `crashLogs`, `IndividualOut` and `Backups` if they do not exist,
- creates the batch folder `BatchOut/<yyyy-MM-dd HH.mm.ss>` with the batch log `Actipass_BatchLog.txt`,
- reads the diary and the calibration file,
- for **raw+posture (R)** only, checks R and its packages (**raw+posture (M)** needs no R),
- processes the files one by one.

In evaluation mode, Actipass also writes a `ReadMe.txt` into the project folder.

See [Actipass project folder structure](Actipass-project-folder-structure) for the files a batch writes.

### Progress

While the batch runs:

- the **Processing** card shows a progress bar and what is being done, for example the file being processed,
- the top bar shows **Running batch** with the batch name, the progress and a **Cancel** button,
- the lines of the batch log appear in the [log](Desktop-App-User-Manual#log) as they are written,
- the **Process** entry in the sidebar shows a spinner, and the other workflow pages show a lock: you can look at them, but not change anything. The [Quality check](Desktop-App-Manual-Quality-check) page shows only a notice until the batch has finished.
- the project cannot be changed or closed.

You can keep using other parts of the app, but the engine processes one job at a time, so other jobs (statistics, tools) must wait.

### Cancel

Click **Cancel** on this page or in the top bar to stop the batch. Actipass stops after the step it is working on. The page then says **Batch canceled** (or shows the result heading **Canceled**), the log has a warning, and the **Process** entry in the sidebar shows **!**. A canceled batch is not added to the master QC table. Its folder stays in `BatchOut` and is listed as unfinished on the Project page, where you can delete it (see [Clean unfinished batches](Desktop-App-Manual-Project#clean-unfinished-batches)).

### Errors

If the batch stops with an error, the page shows the error with the note **Details are in the log and in the project's crashLogs folder.** A crash log (`<time>_CrashLog.txt`) is written to the project's `crashLogs` folder. Errors in single files do not stop the batch: they are recorded in the QC table of that subject (see [Flags](Desktop-App-Manual-Quality-check#flags)).

If you need help, see [Actipass FAQ and troubleshooting](Actipass-FAQ-and-troubleshooting) and include the crash log when you report a problem.

## Results

When the batch has finished, a card shows the result:

- The heading says how it went: **Actipass execution successfully completed**, or **Actipass execution completed. But N files could not be processed.**
- A status line, normally **Batch: <name>: Processing finished. Proceed to quality check and then stats generation**.
- A summary of the batch: **Files in batch**, **Manual QC recommended** (QC_Status `Check`), **File errors**, **not enough wear**, **No walking**, **too much other**, **Too much stair** and **not enough sleep intervals**. These are the same counts as in the [Project summary](Desktop-App-Manual-Project#project-summary), for this batch only.
- **Completed in** the time the batch took.
- **Show batch folder** opens the batch folder in File Explorer.

> 
<img width="728" alt="image" src="https://github.com/user-attachments/assets/a12836be-b5a6-4b4e-af9a-34078e699939" />

 **Results:** the result card of a finished batch with its summary

### Orientation warning

After each batch, Actipass compares the default orientation you set on the [Data](Desktop-App-Manual-Data#flipped-inside-out) page with the orientation it detected in the files. If most files (the median) were detected the other way, the card shows a warning such as **Selected default orientations for the batch does not match orientations detected. … Detected orientations: Rotated (upside-down) = 85 %; Flipped (inside-out) = 0 %**, and the status line says **finished with orientations warning. A re-run is recommended with correct default orientations.** The **Process** entry in the sidebar then shows **!**.

Change **Flipped (inside-out)** and **Rotated (upside-down)** on the Data page to match the detected orientations and process the files again in a new batch. Results of a later batch replace those of an earlier batch for the same subjects.

### What happens with the results

The batch's QC table (`Actipass_BatchQC.csv` in the batch folder) is merged into the project's master QC table `Actipass_QC_MasterFile.xlsx`. If the files of the new batch overlap with earlier batches, the newest batch has priority and replaces the earlier results for those subjects. The project summary and the list of batches on the [Project](Desktop-App-Manual-Project#batches) page are updated, and the new batch is selected in the top bar.

Next steps:

1. Check the results on the [Quality check](Desktop-App-Manual-Quality-check) page.
2. Generate the final variables on the [Statistics](Desktop-App-Manual-Statistics) page.

### New batch

Click **New batch** to prepare another batch in the same project. This clears the chosen files, the sensor placement, the diary and calibration choices and the result shown, so you can choose them again. The project's settings and the trunk/calf folders are kept.
