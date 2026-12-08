# Quality check

After one or several batch processes are completed, it is time to do a quality check of the analysis. Actipass supports this with an automated quality check summary that indicates possible outliers and other problematic cases: every subject gets a **QC_Status** (`OK`, `Check` or `NotOK`) and flags. The cases flagged for a manual quality check can then be investigated with the quality check visualizations. A quick overview of the whole project is in the [Project summary](Desktop-App-Manual-Project#project-summary) (see [Project and batch level quick quality-check](Actipass-User-Guide#project-and-batch-level-quick-quality-check)), and a batch's own summary is shown on the [Process](Desktop-App-Manual-Process#results) page when it finishes. On the **Quality check** page you go through the QC table, look at each subject's quality check figure and, where needed, change the QC_Status. The QC_Status in the master QC table decides which subjects are left out of the statistics (**File exclusion** on the [Statistics](Desktop-App-Manual-Statistics#statistics-generation) page).

This page replaces the classic GUI's **Show QC Info** window (see [Detailed quality checks](Actipass-User-Guide#detailed-quality-checks)).

The page needs an open project with at least one finished batch. Otherwise it says **Open a project first.** or **No processed data in this project yet: run a batch first (Process).** While a batch or another job runs, the page shows only a notice (**A job is running … the quality check is not available until it has finished or is canceled.**).

> 
<img width="841" alt="image" src="https://github.com/user-attachments/assets/fa5400f5-61a7-468e-a199-6b6dcc68130f" />

 **Quality check:** the Quality check page in split view: the toolbar, the QC table with yellow and orange rows, and the subject bar with flags and the QC figure below

## QC table

### Toolbar

The bar at the top of the page:

- **Table** chooses the table: **Master QC table**, which holds all subjects of all batches of the project, or one of the batches listed under **Batches** for the QC table of that batch (newest batch first). QC_Status can only be changed in the master QC table. The page starts with the master QC table. Choosing a batch table selects that batch for the whole app, and while a batch table is shown it follows the [selected batch](Desktop-App-Manual-Project#selected-batch) (top bar, Project page, Statistics).
- **Sort**: **Table order** keeps the order of the file, **NotOK first** shows `NotOK` subjects first, then `Check`, then `OK`, each sorted by subject ID.
- The search box (**Search ID or file**) shows only the subjects whose ID or file name contains the text you type.
- **Split**, **Table** and **Figure** switch the view (see [Views and browsing](#views-and-browsing)).
- **Reload** reads the table again from the project folder.
- At the right of the bar, **QC table file** shows the table's file in File Explorer: `Actipass_QC_MasterFile.xlsx` in the project folder, or `Actipass_BatchQC.csv` in the batch folder. You can open it in Excel from there.
- **QC distributions** opens the project's `QC_Distributions` folder with group level histograms and distributions of all batches. Use them only to get a first impression of the study: they include outliers and problematic cases. See [QC_Distributions](Actipass-project-folder-structure#qc_distributions).

When you choose another table, the search is cleared and the first subject is selected.

### The table

The table shows one row per subject with all columns of the QC table: the subject ID, the QC_Status, start and end of the measurement and of the wear time, detected orientation, device calibration, reference positions, the flags and other information on the processing. See [Actipass project folder structure](Actipass-project-folder-structure#actipass_qc_masterfilexlsx) and [Actipass project folder structure](Actipass-project-folder-structure#batchout). Hover over a cell to see its whole text.

The colours show the QC_Status:

- **orange** rows: `NotOK`. File loading or processing errors, or no day with enough wear time.
- **yellow** rows: `Check`. One of the quality check or outlier flags is set, or there is another technical issue. These are the subjects for which a manual check is suggested.
- rows without colour: `OK`.

In the [flag](#flags) columns, a `Yes` is shown in red. A QC_Status you changed but have not saved yet is shown in bold and underlined.

Click a row to select the subject. The selected row has a frame. Under the table, a line says how many subjects are shown (for example **120 of 450 subject(s) matching "10"**), which one is selected, and which keys you can use. In figure view, where the table is hidden, the [subject bar](#subject-bar) shows this instead.

The table and the figures are read straight from the project folder. If you changed the QC table outside Actipass, click **Reload**.

## Views and browsing

### Views

- **Split**: the table at the top and the selected subject's figure below. Drag the lower edge of the table to make it taller or shorter.
- **Table**: only the table, using the whole window height.
- **Figure**: only the figure, as large as the window allows (the page does not scroll). The table is hidden; choose the subject from the drop-down list in the subject bar instead (it follows the current sort and search).

Double-click a row to open that subject in figure view. The view you chose is remembered the next time.

### Subject bar

Below the table (in split and figure view) a bar shows the selected subject, in one row:

- **◀ Previous** and **Next ▶** move to the previous or next subject in the current sort order and search.
- The subject ID (in figure view a drop-down list of all shown subjects).
- In figure view, the position of the subject among the shown subjects, for example **10 / 11**. Hover over it to see the details and which keys you can use.
- **QC_Status**, to change the subject's status (see [QC status](#qc-status)). A **changed** tag appears when the status differs from the saved one.
- **Flags**: the flags set for this subject, or **No flags** (see [Flags](#flags)).
- **Batch**: the batch of the subject. Hover over it to see the file name, which is also in the title of the QC figure.
- At the right: **Page N of M** and **Show in folder** for the [QC figure](#qc-figures).

### QC figures

Under the subject bar, the quality check figure of the subject is shown (`<SubjectID>-QC-#.png` in the batch folder; see [BatchOut](Actipass-project-folder-structure#batchout) and the [example figure](https://user-images.githubusercontent.com/26480941/224732071-aa7220bb-e79e-417e-b4de-e35b083574f1.png)). It sums up settings, warnings, activities, postures and diary events in one figure.

- A subject with several figures (for example a long measurement) has several pages. **Page N of M** in the subject bar shows where you are. Click the figure to go to the next page.
- **Show in folder** in the subject bar shows the figure file in File Explorer.
- Without a figure the page says **No QC figure for this subject (visualizations off, or the batch folder was removed).** with the subject's file name. Figures are only made when [Visualizations](Desktop-App-Manual-Process#visualizations) is **QC** or more.

When you browse quickly (for example by holding down a key), the table moves on at once and the figure follows when you stop. Until then the previous figure is shown faded.

> 
<img width="841"  alt="image" src="https://github.com/user-attachments/assets/cf6df1fe-86bf-4602-9e91-23deb452f1df" />

 _**Figure view:** the subject bar (subject drop-down list, position, QC_Status, flags and batch) and a QC figure filling the window_

### Keys

| Key | Split and table view | Figure view |
|---|---|---|
| **↑** / **↓** | Previous / next subject | Previous / next subject |
| **←** / **→** | Previous / next figure page | Previous / next subject |
| **PgUp** / **PgDn** | — | Previous / next figure page |

The keys do not work while you type in the search box or a drop-down list has the focus. Click the table or the figure first.

## QC status

Each subject gets a QC_Status automatically during processing:

| QC_Status | When |
|---|---|
| `NotOK` | `DataFile_Errs` or `NotEnoughWear` is set (with the calf accelerometer also `Calf_Errs`). |
| `Check` | `Sensor_Errs`, `NoWalking`, `TooMuchOther`, `TooMuchStair`, `AutoFlipRotTrimErrs` or `BedAlg_Errs` is set; also `NotEnoughSI` when **Sleep interval check** is on ([Settings](Desktop-App-Manual-Settings#quality-check-thresholds)), and `TooMuchKneel` with the calf accelerometer. |
| `OK` | None of these flags is set. |

When feasible, it is recommended to do an individual quality check of the cases highlighted yellow or orange (QC_Status `Check` or `NotOK`) by looking at their figures. If the automatic status is wrong after your check, change it:

1. Choose **Master QC table** under **Table**.
2. Select the subject and choose **OK**, **Check** or **NotOK** under **QC_Status**.
3. A bar above the table counts the changes: **QC_Status of N subject(s) changed, not saved yet.**
4. Click **Save to master QC table** to save them, or **Discard** to drop them.

When you save, Actipass first copies the current master QC table to the project's `Backups` folder (`Actipass_QC_MasterFile_backup_<date and time>.xlsx`) and then writes the new QC_Status values to `Actipass_QC_MasterFile.xlsx`. Close the master QC table in Excel before you save. The log shows how many subjects were saved and where the backup is.

Unsaved changes are kept when you go to other pages. Actipass asks whether to **Save** or **Discard** them before you switch to a batch table, open another project or close the project. If you open another project from the Project page and come back, the page shows **QC_Status changes of N subject(s) in project … are not saved.** with **Save them** and **Discard**.

In a batch table, the **QC_Status** box is disabled and the line under the table says **QC_Status can be changed in the master QC table.**

The QC_Status is used for **File exclusion** when you generate statistics: subjects can be left out when they are `NotOK`, or `NotOK` and `Check`. See [Statistics generation](Desktop-App-Manual-Statistics#statistics-generation).

## Flags

Flags are columns of the QC table with the value `Yes` when a problem was found. The subject bar shows the flags set for the selected subject as orange tags, or a green **No flags**. The outlier flags use the thresholds under [Quality check thresholds](Desktop-App-Manual-Settings#quality-check-thresholds) on the Settings page. Only days with enough wear time (**Valid duration**) are tested for outliers.

| Flag | Set when |
|---|---|
| `NoWalking` | On at least one valid day, there is less walking than **Minimum walking**. |
| `TooMuchOther` | On at least one valid day, there is more 'other' activity than **Maximum 'other'**. |
| `TooMuchStair` | On at least one valid day, there is more stair walking than **Maximum stair walking**. |
| `NotEnoughWear` | No day has enough wear time (**Valid duration**). The subject gets `NotOK`. |
| `NotEnoughSI` | No sleep interval was found on two or more valid days in a row (only when the sleep algorithm is not off). |
| `TooMuchKneel` | With the calf accelerometer: on at least one valid day, there is more kneeling than **Too much kneeling warning above** ([Calf processing](Desktop-App-Manual-Settings#calf-processing)). |
| `DataFile_Errs` | The data file could not be read or processed. The subject gets `NotOK`. |
| `AutoFlipRotTrimErrs` | The automatic orientation correction and non-wear trimming failed. The data were used without these corrections. |
| `RefPos_Errs` | The individual reference position (calibration of the thigh angle) could not be found. |
| `AutoCal_Errs` | The automatic device calibration failed. The calibration columns then say `cal-error`. |
| `Sensor_Errs` | The automatic calibration indicates a sensor problem. |
| `Vis_Errs` | The visualizations (figures) could not be made. |
| `BedAlg_Errs` | The time-in-bed algorithm failed. |
| `Calf_Errs` | With the calf accelerometer: an error with the calf data, for example no matching calf file. The subject gets `NotOK`. |
| `Other_Exceptions` | Another error occurred while processing the subject. |

Details about the warnings and errors of a subject are in the warnings file in its folder in `IndividualOut` and in the batch log (see [Actipass project folder structure](Actipass-project-folder-structure)).

