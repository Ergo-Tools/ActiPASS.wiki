# Diary and calibration

Before starting a batch, you first specify the optional diary and the optional device calibration file. On the **Diary & calibration** page you choose both for the next batch, and you can check a diary for errors before you use it. This is the step [Actipass diary and device calibration](Actipass-User-Guide#actipass-diary-and-device-calibration) of the User Guide. In the classic GUI you pressed **Load Diary** and then cancel to go on without a diary; here you click **No diary**.

[![diary-file-format](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/a8a10394-2b84-4720-98cb-9c42faed0426)](https://view.officeapps.live.com/op/view.aspx?src=https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx)

Both choices are needed before a batch can start: either a file, or **No diary** / **No calibration file**. Until then the **Diary & calibration** entry in the sidebar has no **✓** and the [Process](Desktop-App-Manual-Process#start-processing) page lists the missing choice. The choices belong to the next batch only: after [New batch](Desktop-App-Manual-Process#results), or when you open another project, you choose again. The files used last in the project are offered as a shortcut.

The buttons are disabled while a batch runs.

> 
<img width="758" alt="image" src="https://github.com/user-attachments/assets/dc31e5e2-0810-44a4-956a-f15b215f972f" />

 **Diary:** the Diary & calibration page with a diary and a calibration file chosen, and the Diary quality check card below

## Diary

The optional diary separates the measurement periods into several domains or intervals, like work and leisure, and physical activity and sedentary behaviour variables can then be generated for each interval. Actipass uses a sequential diary format: an interval (an "event" in Actipass terminology) lasts until the beginning of the next interval or until the end of the data. The diary can also give manual periods for trimming, lying, bed, sleep, non-wear and forced wear. See [Actipass diary file format](Actipass-diary-file-format) and the [example diary with instructions](https://view.officeapps.live.com/op/view.aspx?src=https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx).

The diary is optional. Its controls:

- **Choose diary…** opens a file dialog for an Excel file (`.xlsx` or `.xls`).
- **Last used in this project** chooses the diary of the project's last batch. Hover over the button to see the file. In a new project that has no settings of its own yet, the button says **Last used in another project**: it offers the diary from your default settings, which usually belongs to another study, so check it before you use it.
- **No diary** processes the batch without a diary.

The line under the buttons shows the choice: the diary's path, **No diary**, or **not chosen**. When nothing is chosen yet but a last-used diary exists, it is shown underneath.

The **Last used** button is only offered when that file still exists. If it was moved or deleted, or the project folder comes from another PC, the page shows **Last used in this project (not found):** and the path instead: choose the diary again with **Choose diary…**. If a chosen diary is missing when you start (for example after it was moved), the page shows **The chosen diary was not found: …** and **Start batch** is blocked until you choose it again or choose **No diary**. A batch never runs without the diary you chose.

The diary is read when the batch starts. Only the rows of the subjects in the batch are used. If the diary cannot be read, the batch stops with **Diary opening error:** and the reason. The diary's status is written to the [log](Desktop-App-User-Manual#log) and to the batch log.

Several settings decide what the diary is used for, for example **Auto trim**, **Thigh reference position**, **Lying algorithm**, **Sleep algorithm** and **Time-in-bed algorithm** (choice **diary**) on the [Settings](Desktop-App-Manual-Settings#processing) page, and the stat domains on the [Statistics](Desktop-App-Manual-Statistics#statistics-generation) page.

It is a good idea to check the diary with the [Diary quality check](#diary-quality-check) before you process the data.

## Device calibration file

The device calibration file holds device-specific calibration values (scale and offset of each axis) per device ID. Even though this file is optional, it is **strongly recommended** that you specify one. It is also recommended to use the **same calibration file for all batches**.

When **Add autocalibration data to the calibration file** is on ([Settings](Desktop-App-Manual-Settings#processing), on by default), Actipass runs the [auto-calibration algorithm by Vincent van Hees](https://doi.org/10.1152/japplphysiol.00421.2014) and adds the results of the processed devices to the file at the end of the batch. If the file does not exist, it is created. With **No calibration file**, the results are saved as `Autocal_data.csv` in the batch folder instead. When the setting is off, the file is only read. The page says which of the two applies. How the calibration values are used is set with **Calibration method** on the [Settings](Desktop-App-Manual-Settings#processing) page.

The controls:

- **Choose file…** opens a file dialog for an existing calibration file (`.csv` or `.xlsx`).
- **New file…** (only when adding autocalibration data is on) lets you name a new file. It is created during the batch with the autocalibration results.
- **Last used in this project** (or **Last used in another project** in a new project) chooses the calibration file used last. Hover over the button to see the file.
- **No calibration file** processes the batch without a calibration file.

The line under the buttons shows the choice: the file's path, **No calibration file**, or **not chosen**.

As for the diary, the **Last used** button is only offered when the file still exists, and a chosen calibration file that does not exist blocks **Start batch** (**The chosen calibration file was not found: …**). The exception is a file named with **New file…**: it is created during the batch, as long as adding autocalibration data is on. If you turn that setting off, the page asks you to turn it on again or to choose an existing file.

## Diary quality check

A built-in check of an Actipass diary (in the classic GUI: **Tools → Quality check Actipass formatted diary**). It finds invalid dates and times and events that never finish, and it lists the duration of every event, sorted by duration, so that implausibly long or short events stand out. See also [Actipass diary quality checker](Actipass-diary-file-format#actipass-diary-quality-checker).

The check does not change the diary and does not need a batch. You can run it on any Actipass diary.

1. Click **Diary…** and choose the diary. If you already chose a diary for the batch, you can click **Use the chosen diary** instead.
2. Click **Save in…** and choose the folder where the results are saved. When you choose a diary, its folder is suggested.
3. Click **Check diary**. Until both are chosen, the card says **Choose a diary.** or **Choose where to save the check.**

While the check runs, a progress bar is shown and you can click **Cancel**. The **Diary & calibration** entry in the sidebar shows a spinner, and the other workflow pages are locked until it has finished.

The diary's first columns must be **ID**, **Date**, **Time**, **Event** and, optionally, **Comments**. Otherwise the check stops with **Not a valid Actipass diary file. Quality check aborted.**

The results are saved in a folder `Diary_quality_checks` inside the chosen folder:

| File | Content |
|---|---|
| `Diary_date_time_errors.xlsx` | Rows whose date or time cannot be read (only when there are any). |
| `<Event>_Durations_Table.xlsx` | One table per event type: subject ID, start, stop, duration and comment of each event, sorted by duration. |
| `Diary_unfinished_events.xlsx` | Events that are the last entry of a subject, so they have no end (only when there are any). |

The events `Start`, `Stop` and `ND` get no durations table. Existing files with the same names are overwritten. A log of each check is added to `Actipass_ToolLog.txt` in the same folder.

When the check has finished, the card shows a message with the number of tables and of date/time errors and unfinished events. It is green when nothing was found and orange when there is something to look at. Click **Show in folder** to open the results folder.
