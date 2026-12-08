# Actipass user manual

This manual describes the **Actipass desktop app**: every page, field and button. For a step-by-step
walk through a typical project, see the [Actipass user guide](Actipass-User-Guide).

**Contents**

- [Installation](#installation)
  - [System requirements](#system-requirements)
  - [Run the setup](#run-the-setup)
  - [First start and licence](#first-start-and-licence)
- [Workflow overview](#workflow-overview)
  - [Top bar](#top-bar)
  - [Help buttons](#help-buttons)
- [Log](#log)
- [Pages](#pages)
  - [Project](Desktop-App-Manual-Project)
  - [Data](Desktop-App-Manual-Data)
  - [Diary & calibration](Desktop-App-Manual-Diary-and-calibration)
  - [Settings](Desktop-App-Manual-Settings)
  - [Process](Desktop-App-Manual-Process)
  - [Quality check](Desktop-App-Manual-Quality-check)
  - [Statistics](Desktop-App-Manual-Statistics)
  - [Tools](Desktop-App-Manual-Tools)
  - [Engine](Desktop-App-Manual-Engine)
  - [About](Desktop-App-Manual-About)

The desktop app is a new user interface for Actipass. It replaces the classic Actipass GUI (the MATLAB
App Designer window described in the [user guide](Actipass-User-Guide)). Both are released together
and carry the same version number. Both are released as beta: the title bar says **Actipass &lt;version&gt; Beta**
(the desktop app's version itself ends in **-beta**).
They run the same processing code, so a batch processed with the desktop app gives the same results as
the same batch processed with the classic GUI.

The desktop app has two parts:

- **Actipass**, the window you work in. It shows the pages, the settings and the results.
- **Actipass Engine**, a separate program that does the analysis (reading accelerometer files,
  processing, statistics, tools). The app starts the engine and talks to it over a local connection on
  your own computer. Only file paths and small results are exchanged; all output files are written to
  the project folder. See [Engine](Desktop-App-Manual-Engine).

Both user interfaces use the same [project folder structure](Actipass-project-folder-structure), so you
can open a project made with the classic GUI in the desktop app.
<!-- TODO check: projects processed with the desktop app keep their settings in the ProjectSettings folder; confirm the classic GUI opens them without problems -->

> 
<img width="1052" alt="image" src="https://github.com/user-attachments/assets/bfced898-d4ba-4017-80cf-f08c2f6bd496" />

 **Actipass Desktop app:** the main window with a project open: sidebar on the left, a page in the middle, the top bar and the log strip at the bottom

## Installation

### System requirements

The desktop app is available for Windows. macOS and Linux versions are planned. The system requirements
are the same as for the classic GUI:

1. Operating system: Windows 11 64-bit 23H2 or later recommended
2. x64 CPU (also known as x86_64, AMD64 and Intel 64)
3. RAM: 16 GB or more recommended
4. 15 GiB or more free disk space
5. Full HD (1920 x 1080) or higher screen resolution

You do **not** need a MATLAB licence or a MATLAB installation. The engine runs on the free MATLAB
Runtime, which the setup installs for you.

You need **R** only if you use the **raw+posture (R)** intensity algorithm (see
[Settings](Desktop-App-Manual-Settings#intensity-algorithm)); **raw+posture (M)** gives the same result without R.
Install 64-bit R for Windows first. Actipass finds R through the Windows registry and, when a
**raw+posture (R)** batch starts, installs the R packages it needs (data.table and earth) into your R user library
when they are missing.

### Run the setup

Actipass installation is fairly simple. As with the classic GUI (see [Installation of
Actipass](Actipass-User-Guide#installation-of-actipass)), Actipass depends on the **MATLAB Runtime**, and
the setup downloads and installs the correct version for you. Both apps are installed in **Program
Files** (older classic GUI versions went to the roaming AppData folder). The difference: in the desktop
app, the analysis part is installed as a separate program, **Actipass Engine**.

1. Run the setup file **Actipass_&lt;version&gt;-beta_x64-setup.exe**. <!-- TODO check: administrator rights needed for Program Files? -->
2. Choose the installation folder. The default is **C:\Program Files\Ergo-Tools\Actipass**. If you
   update an earlier installation, the setup keeps that folder.
3. When the app is installed, a message tells you that Actipass needs the **Actipass Engine**. Click
   **OK** to start the engine setup.
4. The engine setup is a separate installer made with MATLAB Compiler. It installs the engine to
   **C:\Program Files\Ergo-Tools\Actipass Engine** and downloads the **MATLAB Runtime R2026b** from the
   internet if it is not already on your computer.
   - **Please be patient.** After its splash screen it can take several minutes (on some computers much
     longer) before the engine setup window appears. Do not start it again meanwhile.
   - Downloading and installing the MATLAB Runtime takes a long time as well. You need an internet
     connection.
   - The classic Actipass app uses the MATLAB Runtime R2024b. If you use both apps, both Runtimes are
     installed; each app uses its own.
5. When the engine setup has finished, the Actipass setup continues and completes.

If the same engine version is already installed (for example when you install the app again), the
setup skips the engine setup. A silent (unattended) install of Actipass does not run the engine setup;
run it afterwards as described below.

After installation you see two programs in Windows **Settings > Apps**: **Actipass** and **Actipass
Engine**. Uninstalling Actipass leaves the engine installed, because other Actipass versions may use it.
Uninstall the engine separately if you no longer need it.

If the engine was not installed (you closed its setup, or the download failed), the setup tells you so.
Actipass cannot process data without the engine. Run the engine setup again later from the Actipass
installation folder: **engine\Actipass_Engine_Installer.exe** (for example
`C:\Program Files\Ergo-Tools\Actipass\engine\Actipass_Engine_Installer.exe`).

> 

<img width="313" alt="image" src="https://github.com/user-attachments/assets/7a0d8108-f705-44d3-842b-b0fb2677f08e" /> 
<img width="381" alt="image" src="https://github.com/user-attachments/assets/e6dd5c5c-7c55-4ca2-8e39-d85b7f6e2387" />

**Actipass engine setup:** the Actipass setup message "Actipass needs the Actipass Engine…" and the engine setup window

### First start and licence

Start **Actipass** from the Windows start menu. The window opens at once, and the app starts the engine
automatically. Even though the engine itself has a small footprint, loading the MATLAB Runtime takes some
time, so please be patient (and avoid starting Actipass several times). The top bar shows **Engine
starting…** and then **Engine ready**.

Actipass has a functionality-limited evaluation mode, and two licensed modes of operation. The
recommended **ProPASS** mode is where all algorithm options are set to ProPASS defaults. An **Advanced**
mode also exists where algorithm options can be altered. It is recommended to run Actipass in ProPASS
mode unless instructed by the developers. Without a licence, Actipass runs in evaluation mode (at most
10 files per batch, ProPASS settings, no statistics generation). The licence is the same as for the
classic GUI (files in `%APPDATA%\Actipass`). Request, renew and install a licence in the desktop app's
licence dialog: see [Request, renew and install a licence](Desktop-App-Manual-About#request-renew-and-install-a-licence).

## Workflow overview

The workflow is the one of the [user guide](Actipass-User-Guide): create a project, run one or more
batch analyses, quality check the project and generate the final statistics. In order to process
accelerometer files, a project is needed first: a folder that holds the outputs of one or more batch
processes, extra individual quality check information, intermediate files for the statistics and the
final statistics. It is strongly **recommended not to modify, delete, rename or move files and folders
within this folder**; otherwise Actipass will not work properly. See
[Start new Actipass project](Actipass-User-Guide#start-new-actipass-project).

The sidebar on the left lists the pages. The numbered pages follow the workflow of a project:

1. **[Project](Desktop-App-Manual-Project)**: open or create a project folder; summary of the project and
   its batches.
2. **[Data](Desktop-App-Manual-Data)**: choose the accelerometer files; subject IDs, orientation, trunk
   and calf accelerometers.
3. **[Diary & calibration](Desktop-App-Manual-Diary-and-calibration)**: the diary and the device
   calibration file of the next batch.
4. **[Settings](Desktop-App-Manual-Settings)**: the processing settings of the project.
5. **[Process](Desktop-App-Manual-Process)**: start the batch, follow its progress, see the results.
6. **[Quality check](Desktop-App-Manual-Quality-check)**: the QC table and figures; change the QC status.
7. **[Statistics](Desktop-App-Manual-Statistics)**: generate the statistics tables.

Below them are pages outside the workflow:

- **[Tools](Desktop-App-Manual-Tools)**: additional analyses of a processed project.
- **[Engine](Desktop-App-Manual-Engine)**: the state of the engine and how it is started.
- **[About](Desktop-App-Manual-About)**: versions, licence and credits.

Unlike the classic GUI, the workflow is not locked: you can go to any page at any time and change
anything until you start a batch. The app checks whether everything you have chosen fits together and
shows the result next to the page names:

| Mark | Meaning |
|---|---|
| **✓** | The step is done and nothing blocks it (for example a project is open, accelerometer files are chosen, the last batch finished). |
| **!** | There are warnings: you can go on, but the result may not be what you meant. Open the page to see them. |
| spinning ring | A job (batch, statistics run, tool) runs on this page. |
| lock | The page is read only while a job runs. |

The engine does one job at a time. While a batch, a statistics run or a tool runs, every other
workflow page and the **Tools** page are read only (lock mark). The **Engine** and **About** pages stay
available. When the job has finished or you cancel it, the pages are editable again.

> 
<img width="574" alt="image" src="https://github.com/user-attachments/assets/a73da115-fefc-4853-a59c-1f36cf1e1d4b" />

 **Batch processing:** the sidebar during a batch: spinning ring on Process, lock marks on the other workflow pages

### Top bar

The top bar shows:

- The name of the open project (click it to go to **Project**), or **No project open**.
- **Last batch** or **Selected batch**: a list of the project's batches; the chosen batch is used by
  other pages (for example preselected on **Statistics**). While a batch runs, **Running batch** and its
  name are shown instead.
- While a job runs: its progress message, a progress bar and **Cancel**.
- The engine state: **Engine ready**, **Engine starting…**, **Engine busy**, **Engine stopped**,
  **Engine disconnected** or **Engine failed**. Click it to open the [Engine](Desktop-App-Manual-Engine) page.

### Help buttons

Small **?** buttons next to page titles, sections and settings open the matching place in this manual
in your web browser.

## Log

The log strip at the bottom of the window shows messages from the app and the engine. It takes the
place of the classic GUI's **Status** bar (see [Actipass status bar](Actipass-User-Guide#actipass-status-bar)):
it is updated with the current state of the workflow and gives hints about what went wrong in case of
errors. Unlike the status bar, it keeps the earlier messages too. The possible next steps are shown on
the pages themselves (the ✓ and ! marks and the messages on each page).

- Closed, it shows one line: **▸ Log**, the number of errors (if any) and the newest message.
- Click **▸ Log** to open it (**▾ Log**). The open log shows all messages with their time, newest at
  the bottom. Click it again to close it. The app remembers whether the log was open.
- **Clear** (open log only) empties the log.

The messages are coloured by kind:

| Kind | Shown as |
|---|---|
| Information | normal text |
| Warnings | orange; the MATLAB code location lines under a warning in fainter orange |
| Errors | red |
| Engine and connection events (start, stop, connected) | accent colour |
| Other output of the engine program | grey |
| Lines of the batch log | marked **batch**: the lines of `Actipass_BatchLog.txt`, sent while the batch runs |
| Lines of a tool | marked **tool**: one line per subject; the tool also writes them to `Actipass_ToolLog.txt` (see [Tools](Desktop-App-Manual-Tools)) |

The log keeps the last 3000 lines. The app does not save it: the batch log and the tool logs are the
files to keep in the project folder.
<!-- TODO check: the log strip is not written to a file anywhere -->

> 
<img width="501" alt="image" src="https://github.com/user-attachments/assets/2f5e764a-2d87-45b9-9a75-479c2d7f2442" />

 **The log-strip:** the open log strip during a batch, with batch lines, a warning and an error

## Pages

- [Project](Desktop-App-Manual-Project): open a project, recent projects, project summary, batches, clean
  unfinished batches, close a project
- [Data](Desktop-App-Manual-Data): subject IDs and orientation, accelerometer files, trunk and calf
  accelerometers
- [Diary & calibration](Desktop-App-Manual-Diary-and-calibration): diary, device calibration file, diary
  quality check
- [Settings](Desktop-App-Manual-Settings): project settings, mode, processing, non-wear, automatic
  time-in-bed, trunk and calf processing, quality check thresholds, figures and output, statistics options,
  bouts
- [Process](Desktop-App-Manual-Process): batch, start processing, results
- [Quality check](Desktop-App-Manual-Quality-check): QC table, views and browsing, QC status, flags
- [Statistics](Desktop-App-Manual-Statistics): statistics generation, run, result, long-format ProPASS
  table, export 1 s data as CSV
- [Tools](Desktop-App-Manual-Tools): merge sleep data, sit-to-stand angular velocity, clinical
  sit-to-stand counts, WBV prediction for sitting segments
- [Engine](Desktop-App-Manual-Engine): connection, start options, attach command, troubleshooting
- [About](Desktop-App-Manual-About): versions, licence, credits

See also: [Actipass variable definitions](Actipass-variable-definitions),
[project folder structure](Actipass-project-folder-structure),
[FAQ and troubleshooting](Actipass-FAQ-and-troubleshooting).
