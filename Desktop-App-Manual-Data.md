# Data

Once a project folder is open, the next step is to start a batch analysis. On the **Data** page you choose the accelerometer files of the next batch, tell Actipass how to find the subject IDs in the file names, and describe how the devices were worn. This is the step [Adding accelerometer files](Actipass-User-Guide#adding-accelerometer-files) of the User Guide.

Actipass supports Axivity AX3/AX6 CWA or WAV files, ActivPAL3 DATX files, ActivPAL3 or ActivPAL4 CSV files, ActiGraph .gt3x files (from version 2026.11.5) and ActiGraph CSV files exported by ActiLife, SENS Motion HEX and BIN files, Movisens files and CSV files in the [Actipass generic format](https://github.com/Ergo-Tools/ActiPASS/blob/main/utils/readGenericCSV.m). See [Supported accelerometers](Supported-accelerometers).

The ID format, the orientation and the trunk/calf options are **project settings**: they are saved in the project's `ProjectSettings` folder as soon as you change them, and the next batch of the same project starts with them again. You therefore need to [open a project](Desktop-App-Manual-Project#open-a-project) first. Without one, the page says **Open a project first** and these options are disabled. The chosen files are not saved: they belong to the next batch only.

All options on this page are disabled while a batch or another job runs. Hover over an option to see a short help text.

> 
<img width="812" alt="image" src="https://github.com/user-attachments/assets/13b89d88-c145-4fbd-842c-202502680849" />

 **Data:** the Data page with files chosen: ID format and orientation at the top, the file table with subject IDs, and the trunk and calf rows

## Subject IDs and orientation

Set these before you choose the files: the subject IDs in the file table are read with the current ID format, and they are read again at once when you change it.

### ID format

How Actipass finds the subject ID in each file name. Default: **full-filename**.

| Choice | Subject ID |
|---|---|
| **full-filename** | The whole file name without its extension. |
| **start** | The first *ID length* characters of the file name. |
| **end** | The last *ID length* characters of the file name (before the extension). |
| **activpal** | The ID part of ActivPAL file names of the form `<ID>-AP######` (`.dat`, `.datx`, `.csv` and `.npy` files). Files whose name does not match keep the whole file name as ID. |

If two or more files get the same ID, Actipass uses their file names as IDs instead and says so (**Filename is used instead of SubjectID for duplicate SubjectIDs**).

If the IDs are not part of the file names, or the files are in different folders, use an [Excel file list](#use-an-excel-file-list) with an ID column instead. The ID format is then not used.

### ID length

The number of characters (digits or letters) of the ID. Used only when the **ID format** is **start** or **end**; disabled otherwise. From 0 to 20, default **5**.

### Flipped (inside-out)

Tick this when the thigh accelerometers were worn inside-out compared to the [Actipass default orientation](Actipass-accelerometer-default-orientations). Default: off.

### Rotated (upside-down)

Tick this when the thigh accelerometers were worn upside-down compared to the [Actipass default orientation](Actipass-accelerometer-default-orientations). Default: off.

Before adding the files, you can help Actipass by indicating whether the placement differs from the [default Actipass orientation](Actipass-accelerometer-default-orientations) with these two boxes. Even though Actipass has built-in orientation detection (and by default corrects flips and rotations automatically, **Auto flip/rotation** on the [Settings](Desktop-App-Manual-Settings#processing) page), setting the boxes helps in cases where orientation detection is difficult, for example in too short measurements. After a batch, Actipass compares these settings with the orientation it detected in most files and warns you when they do not match (see [Results](Desktop-App-Manual-Process#results)).

The ID format, ID length and orientation can be changed in ProPASS mode too.

## Accelerometer files

Choose the files of the thigh accelerometers for the next batch (the **Choose Acc Files** button of the classic GUI). All files of one batch must be of the same device type.

### Choose files…

Opens a file dialog where you select one or more accelerometer files. The dialog has filters for each file type: **Accelerometer files** (all supported types), **Axivity CWA**, **Axivity WAV**, **ActivPAL DATX**, **ActiGraph GT3X**, **CSV (ActivPAL, ActiGraph, generic)** and **SENS Motion**. Movisens `.xml` files are included in **Accelerometer files**.

The device type comes from the file extension. For CSV files, Actipass reads the first line of the first file to tell ActivPAL, ActiGraph and [generic CSV](https://github.com/Ergo-Tools/ActiPASS/blob/main/utils/readGenericCSV.m) files apart. You cannot mix device types, or CSV files from different brands, in one batch.

The dialog opens in the folder you last chose files from in this project.

### Use an Excel file list…

Instead of choosing accelerometer files directly, it is also possible to open a list of accelerometer files: one Excel file (`.xlsx` or `.xls`). This method is recommended if the accelerometer files are in different locations or when participant IDs are not embedded in the file names. All files in the list must come from the same device type; for CSV files, the header of the first file is used to find the type, so CSV files of several brands cannot be mixed. See [Actipass accelerometer file lists](Actipass-accelerometer-file-lists).

The list needs a column **Filenames** with the full path of each file. With a column **ID**, the IDs are taken from the list instead of the file names. With an ID column, the list may also have the columns **TrunkFilenames** and **CalfFilenames** with the full paths of the trunk and calf files of each subject (see [Trunk and calf accelerometers](#trunk-and-calf-accelerometers)).

- Rows whose file does not exist are left out.
- If an ID appears more than once, only one row per ID is kept (**Duplicate IDs found. Only N unique IDs selected**).
- A list without a **Filenames** column (or **ID** and **Filenames**) is refused with **Invalid table of list of Acc filenames**.

### The file table

After you choose the files, Actipass reads them (the page shows **Reading…**) and shows how many files of which type were found, for example **25 file(s), Axivity CWA**. A table lists each file with its number, the **Subject ID** Actipass will use and the **File** name. Hover over a file name to see its full path. With an Excel file list that has trunk or calf files, the table also has **Trunk file** and **Calf file** columns (**—** where a subject has none).

Check the subject IDs in this table before you start the batch: they are the IDs used in all outputs.

A batch has a maximum number of files (5000; 10 in evaluation mode). When you choose more, only the first files are used, and the count shows **(maximum N)**.

Messages that can appear under the count:

| Message | What to do |
|---|---|
| **Too many files selected. Only the first N will be loaded.** | Split the files into several batches. |
| **Different types of accelerometer files given** | Choose files of one type only. |
| **Unknown filetype. Only CWA, WAV, DAT, DATX, CSV, GT3X, NPY, BIN or XML files supported** | Choose supported files. |
| **Unknown CSV filetype. Only ActivPAL, ActiGraph or Generic CSV files supported** | The first CSV file is not of a supported kind. |
| **Filename is used instead of SubjectID for duplicate SubjectIDs** | Check the **ID format** and **ID length**. |
| **No valid file(s) defined** | None of the files in the Excel list exists. Check the paths. |

### Sensor placement

For SENS Motion (`.bin`, `.hex`) and Movisens (`.xml`) files, choose how the sensor was worn: **Front-thigh**, **Right-thigh-side** or **Left-thigh-side**. Actipass transforms the axes so that the data look as if they came from a front-thigh sensor. You must choose a placement before you can start the batch. See [Actipass default orientations](Actipass-accelerometer-default-orientations#sens-motion-or-motus-system-with-sens-motion-sensor).

The placement is asked for each batch and is not saved with the project.

### Checks on this page

When files are chosen, the page lists the checks that concern them. Errors (red) must be fixed before you can start the batch. Warnings (orange) let the batch run, but you are asked to confirm them on the [Process](Desktop-App-Manual-Process#start-processing) page. The **Data** entry in the sidebar shows **✓** when files are chosen and nothing is missing, and **!** when there are warnings.

| Check | Level |
|---|---|
| **Choose accelerometer files.** | error |
| **Reading the accelerometer files…** / **Subject IDs are being updated for the current project and ID settings…** | error, until reading has finished |
| A message about the chosen files (see the table above) | warning |
| **Choose the sensor placement.** | error |
| **Choose the trunk accelerometer folder.** / **Choose the calf accelerometer folder.** | error |
| **Trunk folder is the thigh folder and no prefix/suffix is set: the thigh files would be found as trunk files.** (same for calf) | warning |
| **The file list has trunk files, but the trunk accelerometer is off: they are not used.** (same for calf) | warning |
| **N subject(s) have no trunk file in the file list.** (same for calf) | warning |
| **The earlier batches of this project were processed with another trunk/calf setup …** | warning |

The last warning appears when you turn the trunk or calf accelerometer on or off compared to the earlier batches of the project. The master QC table then needs other columns: when the batch runs, the current master QC table is moved to the project's `Backups` folder and a new one is started.

## Trunk and calf accelerometers

Besides the thigh accelerometer, Actipass can use an accelerometer on the trunk (for better lying detection and trunk angles) and one on the calf (for kneeling). Only Axivity CWA and WAV files can be used for trunk and calf.

The trunk and calf options are locked in ProPASS mode (the page says **Locked in ProPASS mode (Settings)**); see [Mode](Desktop-App-Manual-Settings#mode). Further processing options for trunk and calf (reference position, synchronisation, kneeling) are on the Settings page under [Trunk processing](Desktop-App-Manual-Settings#trunk-processing) and [Calf processing](Desktop-App-Manual-Settings#calf-processing).

### How trunk and calf files are found

- **From an Excel file list**: when the list has **TrunkFilenames** or **CalfFilenames** columns, those files are used. The row then says **Files from the Excel list.**
- **From a folder**: otherwise Actipass searches the folder you choose with **Folder…** for files named `*<prefix><ID><suffix>` with the same extension as the thigh file. For example, with the prefix empty and the suffix `_T`, the trunk file of subject `1001` is any file ending in `1001_T.cwa`. If several files match, the first one that starts within 2.4 hours of the thigh recording is used, and the QC table notes the extra files.

A subject without a matching trunk or calf file is still processed with the thigh data. The QC table notes the missing file.

### Trunk

The trunk accelerometer and where it was worn. Choices: **off**, **back**, **front**. Default: **off**. The other trunk options appear when it is not off.

### Trunk: Prefix

Text in the trunk file name before the subject ID (see [How trunk and calf files are found](#how-trunk-and-calf-files-are-found)). Default: empty.

### Trunk: Suffix

Text in the trunk file name after the subject ID and before the extension. Default: empty.

If the trunk files are in the same folder as the thigh files, set a prefix or suffix that only the trunk files have. Otherwise the thigh files would be found as trunk files, and the page warns you.

### Trunk: Inside-out

Tick this when the trunk accelerometer was worn inside-out compared to the Actipass defaults. Default: off.

### Trunk: Upside-down

Tick this when the trunk accelerometer was worn upside-down compared to the Actipass defaults. Default: off.

### Trunk: Folder…

Shown when the trunk files are not given by an Excel file list. Choose the folder with the trunk files. The chosen path is shown next to the button (**not chosen** when there is none). If you do not choose one, the folder used for the last batch of the project is used, marked **(last used)**. The batch cannot start without a folder.

### Calf

The calf accelerometer, used for kneeling detection. Choices: **off**, **on**. Default: **off**. The other calf options appear when it is on.

### Calf: Prefix

Text in the calf file name before the subject ID. Default: empty.

### Calf: Suffix

Text in the calf file name after the subject ID and before the extension. Default: empty.

### Calf: Inside-out

Tick this when the calf accelerometer was worn inside-out compared to the Actipass defaults. Default: off.

### Calf: Upside-down

Tick this when the calf accelerometer was worn upside-down compared to the Actipass defaults. Default: off.

### Calf: Folder…

Works as [Trunk: Folder…](#trunk-folder), for the calf files.

<!-- TODO check: default orientation of trunk and calf devices (no wiki page describes it yet) -->
