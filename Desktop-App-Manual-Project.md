# Project

To process accelerometer files with Actipass, you first create an Actipass project. A project is simply a folder initialised by Actipass: there is no separate project file. A project folder contains the outputs of one or more batch processes. It also contains extra individual quality check information, intermediate files needed for the final statistics, the final statistics themselves and, in the desktop app, the project's own settings. See [Actipass project folder structure](Actipass-project-folder-structure) for what each file and folder contains, and [Start new Actipass project](Actipass-User-Guide#start-new-actipass-project) in the User Guide for the same steps in the classic GUI.

It is strongly recommended **not to modify, delete, rename or move files and folders within the project folder**. Otherwise Actipass will not function properly.

The **Project** page is the first page of the workflow in the sidebar. You open, reload and close projects here, see a summary of the processed data and remove batch folders that were never finished.

> 
<img width="816" alt="image" src="https://github.com/user-attachments/assets/f55ff0ac-b7a6-4d42-9908-fb613157b331" />

 **Project:** the Project page with an open project: buttons at the top, the folder path, the summary cards and the list of batches

## Open a project

Click **Open project folder…** and choose a folder.

- To **start a new project**, choose (or create) **an empty folder**. This folder will be filled with analysis results, quality check information and final output tables. Please note that **you should not select a folder with accelerometer files** as the project folder.
- To **continue an existing project** (a subsequent batch), choose its project folder. Actipass merges the output of a new batch with the previous batches. If the files of a new batch overlap with previous batches, Actipass always gives priority to the newer batch and overwrites the earlier results. See [Start a subsequent batch analysis](Actipass-User-Guide#start-a-subsequent-batch-analysis-for-the-same-project). You can also go straight to the quality check or the statistics.

In the classic GUI you had to click **Reset Application** before choosing another project. In the desktop app you simply open the other project.

Actipass does not open a project by itself when it starts. This is on purpose: the files of one study should not end up in another study's project by mistake. Open the project you want each time, or pick it from [Recent projects](#recent-projects).

Opening a folder only reads it: nothing is created or changed. The project subfolders (`crashLogs`, `IndividualOut`, `Backups`, `BatchOut`) are created when you start the first batch.

When a project is open, these buttons appear next to **Open project folder…**:

- **Show in file manager** opens the project folder in Windows File Explorer.
- **Reload** reads the project folder again, for example after a batch was processed with the classic Actipass GUI or after you changed the master QC table yourself.
- **Close project** closes the project (see [Close a project](#close-a-project)).

While the folder is read, the page shows **Reading project…**. If the engine is not connected yet, the page says **The engine is not connected yet. See the Engine page.** and you cannot open a project until it is (see [Engine](Desktop-App-Manual-Engine#connection)).

You cannot open another project while a batch or a statistics run is in progress. The page then says that the project can be changed when the job has finished or is canceled, and the buttons are disabled.

If the current project has QC_Status changes that are not saved yet (on the [Quality check](Desktop-App-Manual-Quality-check#qc-status) page), Actipass asks whether to **Save** them to the master QC table or **Discard** them before it opens another project.

Opening another project clears what belonged to the previous one: the chosen accelerometer files, diary and calibration file, the result of the last batch, the quality check view and the [log](Desktop-App-User-Manual#log).

### Project settings

Each project keeps its own settings in the `ProjectSettings` folder inside the project. The ID format, orientations, trunk/calf options (on the [Data](Desktop-App-Manual-Data) page) and all settings on the [Settings](Desktop-App-Manual-Settings#project-settings) page are saved there as soon as you change them. A new project, which has no settings of its own yet, starts with your default settings. It gets its own settings when you change one, or at the latest when you start its first batch.

## Recent projects

When no project is open, the page lists the projects you opened most recently (up to eight, newest first). Click a folder path to open that project again.

The list is kept for your user account on this computer. It is not stored in the projects.

## Project summary

When a project is open, a card shows the project folder path and its state:

| Message | Meaning |
|---|---|
| **Folder not found.** | The folder does not exist (any more). It may have been moved, renamed, or be on a drive that is not connected. |
| **Empty folder: a new project.** | Nothing processed yet. Continue with **Data** to choose accelerometer files. |
| **No master QC table (Actipass_QC_MasterFile.xlsx) yet.** | The folder is not empty but no batch has finished in it. Continue with **Data** for a first batch. |
| **Existing data found.** | At least one batch has finished. You can go on to the quality check or statistics, or choose files for a new batch. |

If the master QC table exists but cannot be read, a warning says so (**Master QC table cannot be loaded: …**). The **Project** entry in the sidebar then shows a **!** mark. Close the file if it is open in Excel and click **Reload**.

When the project has a master QC table, a row of cards headed **All batches (master QC table)** summarises it. The counts are taken from the master QC table, so they cover all batches of the project (the counts of one batch are in the [Batches](#batch-summary) card). This is the same project summary as in the classic GUI (see [Project and batch level quick quality-check](Actipass-User-Guide#project-and-batch-level-quick-quality-check)).

| Card | What is counted |
|---|---|
| **Files in project** | Rows (subjects) in the master QC table |
| **Manual QC suggested** | Subjects with QC_Status `Check` |
| **File errors** | Subjects with `DataFile_Errs` = Yes |
| **Not enough wear** | Subjects with `NotEnoughWear` = Yes |
| **No walking** | Subjects with `NoWalking` = Yes |
| **Too much 'other'** | Subjects with `TooMuchOther` = Yes |
| **Too much stair** | Subjects with `TooMuchStair` = Yes |
| **Not enough sleep intervals** | Subjects with `NotEnoughSI` = Yes |

All cards except **Files in project** show their number in orange when it is above zero. See [Flags](Desktop-App-Manual-Quality-check#flags) for what each flag means, and the [Quality check](Desktop-App-Manual-Quality-check) page to look at these subjects.

> 
<img width="807" alt="image" src="https://github.com/user-attachments/assets/ccf7a3c4-009c-483b-a100-1370941a4b49" />

 **Project:** the summary cards of a project with some flagged subjects (orange numbers)

## Batches

Every time you process a set of files, Actipass creates a batch. Each batch has its own folder in `BatchOut`, named after the time it was started (`yyyy-MM-dd HH.mm.ss`). See [BatchOut](Actipass-project-folder-structure#batchout).

The **Batches** card lists all batch folders of the project:

- A batch that finished is listed by its name, with a round button to select it. The latest batch is marked **last**.
- A folder that is **not in the master QC table** is marked **not in master QC table (unfinished or empty)**. This is a batch that was canceled, stopped with an error, or did not process any file. It has a tick box, so you can delete it (see [Clean unfinished batches](#clean-unfinished-batches)).
- The selected batch is the same one as in the top bar (see [Selected batch](#selected-batch)): selecting a batch here selects it everywhere.

### Batch summary

Next to the list, the card shows the counts of the selected batch, taken from the batch QC table in its folder (`Actipass_BatchQC.csv`). They are the same counts as the project cards, for this batch only (**Files in batch** instead of **Files in project**), plus the **Processing time** of the batch (the sum of the processing times of its files). This is the batch summary of the classic GUI's **Batch** box (see [Project and batch level quick quality-check](Actipass-User-Guide#project-and-batch-level-quick-quality-check)).

The counts show what the batch produced. QC_Status changes made on the [Quality check](Desktop-App-Manual-Quality-check#qc-status) page are saved to the master QC table only, so they change the project cards, not the batch counts. A file processed again in a later batch is counted in both batches, but only once in the project cards.

If the batch folder has no batch QC table, the card says **No batch QC table (Actipass_BatchQC.csv) in this batch folder.**

### Selected batch

The app has one selected batch, used everywhere, as the **Batch** box of the classic GUI:

- the box in the top bar, next to the name of the open project (click the name to come back to this page);
- the round buttons in the **Batches** card of this page;
- **Selected batch only** on the [Statistics](Desktop-App-Manual-Statistics#run) page;
- a **Batch <name>** table on the [Quality check](Desktop-App-Manual-Quality-check) page. The quality check starts with the master QC table; once you choose a batch table there, it follows the selected batch.

Changing the batch in one of these places changes it in the others. When a project is opened, its latest batch is selected and the top bar box is labelled **Last batch**. If you pick an older batch, the label changes to **Selected batch**. After a batch has finished, the new batch is selected.

While a batch runs, the top bar shows **Running batch** and the name of the batch being processed instead of the box. While a batch or a statistics run is in progress, the selected batch cannot be changed.

## Clean unfinished batches

A canceled or failed batch leaves a folder in `BatchOut` that is not part of the master QC table. You can delete these folders here (in the classic GUI this was **Tools → Clean unfinished or empty batch folders**).

1. Tick the folders you want to delete in the **Batches** list, or click **Select all unfinished**.
2. Click **Delete selected folders (N)**.
3. Actipass lists the folders and asks you to confirm. Click **Delete** to go on or **Cancel** to keep them.

The folders are **deleted permanently**. They do not go to the recycle bin and this cannot be undone. Only folders that are not in the master QC table can be deleted. Finished batches are never offered.

If a folder cannot be deleted, for example because a file in it is open in another program, the log shows **Not deleted (files in use?)** with its name. Close the file and try again.

If the master QC table exists but cannot be read, Actipass cannot tell finished and unfinished batches apart, so nothing is deleted.

You cannot delete folders while a job runs.

## Close a project

Click **Close project** to close the open project. The page shows the list of [recent projects](#recent-projects) again.

- If you changed QC_Status of some subjects on the [Quality check](Desktop-App-Manual-Quality-check#qc-status) page and have not saved the changes, Actipass asks first. Click **Save** to write them to the master QC table, or **Discard** to drop them.
- Closing clears the chosen accelerometer files, diary and calibration file, the quality check view and the [log](Desktop-App-User-Manual#log). The project's settings stay saved in its `ProjectSettings` folder.
- You cannot close a project while a batch or a statistics run is in progress. Wait until it has finished, or cancel it.
