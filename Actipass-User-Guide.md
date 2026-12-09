- [Actipass GUI](#actipass-gui)
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
    - [System requirements](#system-requirements)
  - [Installation of Actipass](#installation-of-actipass)
- [First time use and licensing](#first-time-use-and-licensing)
  - [First use](#first-use)
  - [Licensing](#licensing)
- [Processing accelerometer files](#processing-accelerometer-files)
  - [Actipass status bar](#actipass-status-bar)
  - [Start new Actipass project](#start-new-actipass-project)
  - [Start a new batch analysis](#start-a-new-batch-analysis)
    - [Adding accelerometer files](#adding-accelerometer-files)
    - [Actipass diary and device calibration](#actipass-diary-and-device-calibration)
  - [Start a subsequent batch analysis (for the same project)](#start-a-subsequent-batch-analysis-for-the-same-project)
- [Quality checking a project](#quality-checking-a-project)
  - [Project and batch level quick quality-check](#project-and-batch-level-quick-quality-check)
  - [Detailed quality checks](#detailed-quality-checks)
    - [Visualizations and changing auto-detected QC_Status](#visualizations-and-changing-auto-detected-qc_status)
- [Generating final statistics](#generating-final-statistics)
  - [Stat generation steps](#stat-generation-steps)
  - [Per-second data as CSV](#per-second-data-as-csv)

# Actipass GUI

Actipass has a user friendly GUI where processing accelerometer data files, and generating statistics can be done in few simple steps (see the numbers in red corresponding to these steps in the screenshot below). Actipass also has a convenient status bar (see screenshot below) and blue (❔) icons which will guide you through these steps.

This user guide walks you through installation, licensing, a typical batch process, quality-check and stats generation steps. For the new desktop app, see the [Actipass desktop app user manual](Desktop-App-User-Manual). This user guide corresponds to Actipass versions 1.50 or later unless superseded by a newer version.

![main_gui_v1 55](https://user-images.githubusercontent.com/26480941/230112571-0baca0d0-957a-4974-b3c9-58d21b1d4678.PNG)

# Installation

## Prerequisites

### System requirements

1. Operating system: Windows 11 64bit 23H2 or later recommended
2. X64 CPU (also known as x64, x86_64, AMD64, and Intel 64)
3. RAM: 16 GB or higher recommended
4. 15 GiB or more free disk space
5. Full HD (1920 x 1080) or higher screen resolution


## Installation of Actipass

Actipass installation is fairly simple. After you receive a compiled executable version of Actipass, execute the file "Actipass_####.##_Installer.exe" to start the Actipass installation process. Actipass depends on "MATLAB Runtime" to function and the installer will download and install the correct version of MATLAB Runtime in your system. Actipass is installed in Program Files by default (C:\Program Files\Ergo-Tools\Actipass_UI_Beta), so the installer may ask for administrator rights. Older versions were installed in the roaming "AppData" folder (e.g. C:\Users\\**JaneDoe**\\AppData\Roaming\Ergo-Tools\Actipass_UI_Beta); you can uninstall such an older version in Windows **Settings > Apps**.

   ![image](https://github.com/user-attachments/assets/faaad8ce-8817-4a56-8547-de67e7cca8d5)


# First time use and licensing

## First use

1. Execute Actipass by clicking "Actipass_UI_Beta" in Windows start menu. 

   ![image](https://github.com/user-attachments/assets/e12439fe-e95d-4e32-a657-30ddb2b3f4f1)

2. You will see the following splash window for a short time and then Actipass software will be loaded afterwards. Actipass startup will take some time and please be patient (and avoid executing "Actipass_UI_Beta" multiple times). Even though Actipass itself has a small footprint, loading Matlab Runtime takes some time.

   ![Actipass-Splash-Image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/97ccd8e8-6218-474a-8ed5-d960c8dc8479)

3. Then you will see the Actipass about dialog as shown below. Actipass now runs in unlicensed evaluation mode with limited functionality. Licensing will be discussed next.

   ![Actipass-about-dialog](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/29f7ef09-e878-433c-bf5f-f7f268581fb9)

## Licensing

Actipass has a functionality-limited evaluation mode (at most 10 files per batch, ProPASS settings, no statistics generation), and two licensed modes of operation. The recommended "ProPASS" mode is where all algorithm options are set to ProPASS defaults. An "Advanced" mode also exists where algorithm options can be altered. It's recommended to run Actipass in "ProPASS" mode unless instructed by developers.

1. Click **"Help->Activate License"** to open-up the licensing dialog box shown below.
![licensing](https://user-images.githubusercontent.com/26480941/171000742-9784d61f-18db-405c-b7ab-d3e0ca9c4793.png)
2. Read license terms, enter your details and press **Accept and Request License** if you agree to the license terms.
3. Send the generated "Host-Details.txt" file back to developers. This file contains the user details you have specified and the identification of your computer (encrypted).
4. You will then receive two license files "ActiPASS.key" and "ActiPASS.lic" back from developers. Click **"Help->Activate License"** one more time to continue the licensing process.
5. Copy the two license files "ActiPASS.lic" and "ActiPASS.key" which you received from developers in to the folder opened.

A license is for one computer and valid for two years. Licenses made for Actipass 2026.12.9 or later keep working after a Windows reinstall or a change of network adapters; they need Actipass 2026.12.9 or later. Older licenses stay valid.

# Processing accelerometer files

## Actipass status bar

During a typical Actipass workflow, The **Status** bar (see screenshot below) will be updated with current status of the workflow, possible next steps and some hints about what went wrong in case of errors.

![actipass_status_bar](https://user-images.githubusercontent.com/26480941/225305882-96c7bf03-c22d-47f4-93df-1d117efb72c6.PNG)

## Start new Actipass project

In order to process accelerometer files by Actipass, a new Actipass project should be created first. Actipass project is simply a folder initialized by Actipass (no separate project file). A project folder contains outputs from one or more batch processes. It also contains extra individual quality check information, intermediate files needed for Actipass final statistics generation and also final statistics. It's strongly **recommended not to modify, delete, rename or move files and folders within this directory**. Otherwise Actipass will not function properly. Also see [Actipass project folder structure](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure).

1. Start Actipass and make sure it is not running in evaluation mode. Actipass status will display **_"Actipass ready. Choose project directory.."_**. You can also click "Reset Application" button to initialize Actipass if a project is already initialized.

   ![initialization](https://user-images.githubusercontent.com/26480941/171008344-de247c7c-8692-497a-9a54-dbe46299426b.png)

2. Choose **an empty directory** to create a new Actipass project by clicking **"Choose Project Dir"** button. This [**Actipass Project**](Actipass-project-folder-structure) directory/folder will be populated with analysis results, quality check information and final output tables. Please note that **you should not select a directory with accelerometer files** as the Project folder.

   ![choose-project](https://user-images.githubusercontent.com/26480941/171012467-c6b767e0-91d5-4aa4-ab83-55878968302f.png)
3. The checkbox **"ProPASS Mode"** indicate whether Actipass runs in ProPASS mode or not.
4. The level of visualizations (for quality-checks, participant feedback and group level overview) can be selected with **"Visualizations"** combo-box. The option "QC", which creates a single [**quality-check figure**](Actipass-project-folder-structure#batchout), is recommended for batch processing large amount of files. The option "full" creates more individual level figures and also group level distributions and histograms which can be used for participant feedback or to gain quick overview of the results.

## Start a new batch analysis

Once a new Actipass project folder is initialized, the next step is to start a batch analysis. Actipass supports Axivity AX3/AX6 CWA or WAV files, ActivPAL3 datx files, ActivPAL3 or ActivPAL4 CSV files, ActiGraph .gt3x files (from version 2026.11.5) and ActiGraph CSV files exported by ActiLife, SENS Motion hex and bin files and CSV files formatted according to [Actipass generic format](https://github.com/Ergo-Tools/ActiPASS/blob/main/utils/readGenericCSV.m).

### Adding accelerometer files

![opening_files_new](https://user-images.githubusercontent.com/26480941/234252480-3a27f907-2d5e-4cb9-a957-26393e919d8c.png)

1. Before adding accelerometer files for a batch analysis, we can help Actipass by indicating if accelerometer placement orientation is different from [**default Actipass orientation**](Actipass-accelerometer-default-orientations) by setting **"Flipped"** and **"Rotated"** check-boxes. Even though Actipass has in-built orientation detection, setting those check-boxes helps Actipass in cases where orientation detection is difficult (ex. too short measurements).

2. The next step is to indicate how participant IDs can be found from accelerometer filenames. The **"ID format"** combo-box sets whether IDs can be found at the start or end of the filename or in unique ActivPAL format. The **"ID Length"** indicates how many digits or characters are in IDs.

3. Then add accelerometer files to the batch process by pressing the **"Choose Acc Files:"** button. The type of accelerometer files can be selected in the windows file opening dialog box as shown below.

   ![opening files-dialog](https://user-images.githubusercontent.com/26480941/171117081-40c3f677-c720-4784-8323-d250d3bcabf7.png)

   Instead of choosing accelerometer files directly it is also possible to open a list of accelerometer files. This method is recommended if accelerometer files are in different locations or when participant IDs are not embedded in accelerometer filenames. See [Actipass accelerometer file lists](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-accelerometer-file-lists) for more info.

   ![selecting-list-of-files](https://user-images.githubusercontent.com/26480941/227263833-058dcc72-b6b5-4fe0-aae6-6c29a9d43ec9.PNG)

### Actipass diary and device calibration

4. Before starting the batch process we can first specify the optional **diary which separates measurement periods into several domains/intervals** (like work, leisure etc). Please see [Actipass diary file format](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-diary-file-format) for more information.

    - If no diary exists, you should still press the button **"Load Diary"** and then press cancel in file opening dialog box.

    - It's a good idea to conduct a quality check of the diary via built-in tool ["Quality check Actipass formatted diary"](Actipass-diary-file-format#actipass-diary-quality-checker) located under "Project -> Tools"

![diary-cal-file_and_start_process](https://user-images.githubusercontent.com/26480941/171165903-7a182a24-d0b9-4ccf-b28d-82543136654b.png)

5. The other optional file is the **device specific calibration file**. Even though this file is also optional, it's strongly recommended that a device specific calibration file is specified. If the file does not exist Actipass will create the file and add device specific calibration data (found using [auto-calibration algorithm by Vincent van Hees](https://doi.org/10.1152/japplphysiol.00421.2014)). It's also recommended to use the same device specific calibration file for all batch-processes.

6. Finally press **"Process Start"** to start the new batch process. Actipass will then process accelerometer files and display a progress-bar. You can cancel the batch process anytime by pressing the cancel button in the progress-bar. Actipass will populate the chosen project folder with results of the batch process. See [Actipass project folder structure](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure) for more info.

## Start a subsequent batch analysis (for the same project)

1. Press **"Reset Application"** button if Actipass is already open. Otherwise start Actipass

2. Click **"Choose Project Dir"** button and choose existing project directory. Actipass status bar will look like below.
![status-message](https://user-images.githubusercontent.com/26480941/171150460-f887f0e0-53ff-498a-99c7-088ebfc6fb6a.png)

3. Do all steps specified in previous topic [**"Start a new batch analysis"**](#start-a-new-batch-analysis). Actipass will then merge the output of the new batch-process with previous batches. If chosen accelerometer files for a subsequent batch overlap with previous batches, then Actipass will always give priority to subsequent batches and overwrite results from previous batches.

# Quality checking a project

After one or several batch processes are completed, it's time to do a quality check of the analysis. Actipass supports this quality check procedure by providing an automated quality-check summary indicating possible outliers and other problematic cases. Then cases flagged for manual quality check can be investigated using Actipass quality-check visualizations.

[![actiPASS qc figure](https://user-images.githubusercontent.com/26480941/224732071-aa7220bb-e79e-417e-b4de-e35b083574f1.png)](https://user-images.githubusercontent.com/26480941/224732071-aa7220bb-e79e-417e-b4de-e35b083574f1.png)
[**Figure: Actipass quality-check visualization showing weekly activity**](https://user-images.githubusercontent.com/26480941/224732071-aa7220bb-e79e-417e-b4de-e35b083574f1.png)

## Project and batch level quick quality-check

![project and batch summary](https://user-images.githubusercontent.com/26480941/230113901-5e387f43-475d-4862-8c5d-36532e126126.png)

1. After one or several batch-processes are completed, Actipass displays a project summary as shown in above screenshot (left). It shows the automatically detected problematic cases ("Manual QC suggested") and also number of cases fall into most common outlier categories. For more info about outlier cut-offs see **"Edit->Advanced Settings"**.

2. The batch-level summary can be seen by selecting a batch from the combo-box (right in above screenshot).

3. To do a more thorough quality check, press the **"Show QC Info"** button.  

## Detailed quality checks

When you press the **"Show QC Info"** button, a separate window is opened containing the project quality-check table and shortcuts for several aspects of individual and group-level quality checks.

  ![Show-QC-table](https://github.com/user-attachments/assets/d020ac69-3e41-4bb0-b3fb-e659e8b969c9)

1. The table shown in the screenshot above shows individual level quality check summary for the whole project or the selected batch.
   - The cases highlighted in dark-orange indicate cases with file loading/processing errors or cases where all days have not enough wear time (indicated by **"QC_Status" = "NotOK"**). By default this table is sorted such that it shows the problematic cases first.
   - The cases highlighted in yellow fall into one of the quality-check or outlier flags or fall into other technical issues (indicated by **"QC_Status" = "Check"**).
   - In addition to columns corresponding to outliers and other problems, there are columns corresponding to auto-detected orientation, non-wear, device-specific-calibration and other aspect of the batch-processing in this table.
   - Double-clicking on any row of this table will open the corresponding QC-visualization.

2. Use the "Batch" dropdown combo-box to choose another batch. Selecting **"Master-QC-table"** from the combo-box loads the quality check data for the whole project.
3. Press **"Open Batch QC-Dir"** to open a directory containing visualizations ([see example](https://user-images.githubusercontent.com/26480941/224732071-aa7220bb-e79e-417e-b4de-e35b083574f1.png)) and tables for thorough individual quality checks. When feasible it's recommended to do an individual quality check for cases highlighted yellow or orange ("QC_Status" set to "Check" or "NotOK"). For more information about this folder and files contained, see: [**BatchOut**](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure#batchout)
4. Press **"Open Batch QC Table"** to open the same table above in Excel (or default CSV viewer in your system). See see: [**BatchOut**](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure#batchout) for more info.
5. **"Open Project Dir"** opens up the Actipass project directory in Windows File Explorer. See see: [**Actipass project folder structure**](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure) for more info.
6. **"Show Master Distributions"** button opens up a directory containing group level histograms and distributions for the whole project (all batches). These should not be used for final results and should only be used to get a sneak-peak into the study. The histograms and distributions are generated for all cases including outliers and problematic cases. See [**QC_Distributions**](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure#qc_distributions) for more info.
7. The **"Open Master QC-Table"** buttons opens up the master QC-Table (which is the merge of all batch-level QC tables) as a Microsoft Excel file. If needed make changes to "QC_Status" column of this master QC-Table (after going through quality-check visualizations). This column will be considered for the final stats generation discussed next. See [**Actipass_QC_MasterFile**](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure#actipass_qc_masterfilexlsx) for more info.

### Visualizations and changing auto-detected QC_Status

8. Press the "QC Visualization" tab to browse the quality-check visualizations (see below).
   - Auto detected QC flags are shown in the "Flags" field 
   - Use the "Previous" and "Next" buttons to browse QC images
   - Use the "Search" box to search a specific ID
   - It is possible to right click on visualization and open the corresponding PNG file in windows File Explorer.

9. Finally if auto detected QC_Status should be changed after manual inspection, it can be done using the "QC_Status" drop-down as seen below.

  ![Show-QC-Visualizations](https://github.com/user-attachments/assets/1f416e5b-8563-4f1f-b806-d51c769b25ae)



# Generating final statistics

During processing of each batch, Actipass saves an intermediate file containing epoch-level (for each second) information for each individual. These epoch-level data is saved within "IndividualOut" folder inside an Actipass project (see [Actipass project folder structure](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure)). The last step is to read these 1s-epoch data and generate final variables. By default (in ProPASS mode) Actipass generates a wide-format table where each row represent a participant and a long format table where each row represent a 24h day (multiple rows per participant). Please read [**Actipass Variable Definitions**](Actipass-variable-definitions) for definitions of each variable.

## Stat generation steps

![stats-generation_v1 55](https://user-images.githubusercontent.com/26480941/230115266-9463c9f0-2eb8-4555-be9d-4a2dce9edc71.png)

Note: from version 2026.12.8 all these options can be changed in ProPASS mode too.

1. Set a valid day criteria. The default is the ["ProPASS"](https://github.com/Ergo-Tools/ActiPASS/wiki/ProPASS-daily-validity-criteria) option which excludes days less than 20hrs of wear time and also auto-detected problematic days. The "only-wear-time" option considers only a wear-time threshold which can be set in Actipass settings.

2. Select for how many valid-days statistics are generated. For participants whose measurements contain lower number of valid days than this value, the variables for remaining days will be filled with NaN or NA values. This settings is applicable only to wide-format table "ProPASS_WideFormat_MasterFile.csv". The long format table "Actipass_Daily_LongFormat_MasterFile.csv" contains data from all days.

3. Select how the valid days are selected when participants have more valid days than the specified value. It's possible to select the first valid days or when an the additional diary containing "Work" and "Leisure" information is present, we can select days to achieve the optimal number of work:leisure days ratio. This settings is applicable only to wide-format table "ProPASS_WideFormat_MasterFile.csv". The long format table "Actipass_Daily_LongFormat_MasterFile.csv" contains data from all days.

4. When the additional diary containing times of different domains/intervals such as work or leisure  exists, write the domains for which variables are generated by specifying each domain separated by a space in **"Stat Domains"** edit-box. By default it is empty (no domains). Typical values are "Work Leisure", or for example "Work Leisure WorkFromHome Driving", with the event names used in your diaries (see the [diary example](https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx)). Diary time in bed (`Bed`, `bedtime`, `Night`) can also be a stat domain (for example "Work Leisure Night"); then it is not counted as leisure (see [Stat domains](Desktop-App-Manual-Statistics#stat-domains) in the desktop manual)

5. When **"Stat Domains"** are defined, choose how those domains are matched against diary in the **"Diary matching mode"** combo-box. For an example the stat-domain "Work" will match the diary domain "WorkFromHome" when "Diary matching mode" is set to "Inclusive".

6. Set the participant exclusion criteria based on **"QC_Status"**. See ["Detailed quality checks"](#detailed-quality-checks) section above). The default **"NotOK"** options only excludes cases with file loading/processing errors or cases where all days do not have enough wear time. The option **"NotOK+Check"** additionally excludes cases where a manual quality check is suggested. The option **"None"** will try to process all files regardless of **"QC_Status"**.

7. Choose which tables are generated in **"Table Format"** (before version 2026.12.8 it was under **"Stat. Gen options"** in the options dialog): **"Daily"** (the wide-format and long-format daily tables, the default), **"Events"** or **"EventsNoBreak"** (one row per diary event), **"Daily+Events"** or **"Hourly"** (one row per clock hour). See [Table format](Desktop-App-Manual-Statistics#table-format) in the desktop app manual for the details, which are the same in both apps.

8. If statistics should only be generated for the selected batch (see ["Project and batch level quick quality-check"](#project-and-batch-level-quick-quality-check) above), then check **"Selected batch only"** checkbox.

9. Optional, from version 2026.11.3: when **"Use personal data"** is checked under **"Stat. Gen options"** in the options dialog, Actipass asks for a personal data table (CSV or Excel with the columns SubjectID, Age, Sex, Height, Weight) when you press **"Generate Stats"**. Each person's height is then used in the cadence-MET equation (Walk MET "regression"), and with **"Individual RMR for raw+posture"** the person's resting metabolic rate sets the PAEE intensity cut-offs (the raw+posture intensity algorithm is experimental: check its results before you use them). See [Use personal data](Desktop-App-Manual-Settings#use-personal-data) in the desktop app manual for the details, which are the same in both apps.

10. Finally press **"Generate Stats"** button to generate the Actipass wide-format master results table. Results will be saved into a CSV files named **"ProPASS_WideFormat_MasterFile.csv"** and **"Actipass_Daily_LongFormat_MasterFile.csv"** inside Actipass project folder. For variable definitions see: [**Actipass Variable Definitions**](Actipass-variable-definitions).

How the intensity classes (sedentary, light, moderate, vigorous) are found from the MET values of the activity types, or with the experimental raw+posture algorithm, is explained in [How intensity (MET) is calculated by Actipass](How-intensity-is-calculated-by-Actipass).

The algorithm is chosen with **"Intensity Alg"** in the options dialog: **"posture"**, **"raw+posture (M)"** (computed in Actipass, no R needed) or **"raw+posture (R)"** (the same features and models computed in R; needs a 64-bit R installation). Both raw+posture versions give the same PAEE and are experimental: check their results before you use them. Settings saved with **"raw+posture"** (before version 2026.11.7) are read as **"raw+posture (R)"**. See [Intensity algorithm](Desktop-App-Manual-Settings#intensity-algorithm) in the desktop app manual for the details, which are the same in both apps.

## Per-second data as CSV

There are two ways to get the per-second (epoch-level) data as CSV files:

- **"Save epoch level time series"**: after **"Generate Stats"**, Actipass asks whether to save the time series of every participant, at 1 s, 10 s or 60 s epochs, to `epoch_data/<ID> - epoch_data.csv` in the project folder. Besides the activity data, these files have the **intensity of each epoch**: a `MET` column (posture intensity algorithm) or a `paee` column (raw+posture), calculated with the statistics options. Only the participants included in the statistics are saved, and only with the Daily and Daily+Events table formats.
- **"Export 1s data as CSV"** (menu): converts the per-second activity data saved during processing to `1S_CSV_Export/<ID> - Activity_per_s.csv`, for all participants of the master QC table. These files have no intensity (MET or PAEE) values.

See [Export 1 s data or save the epoch level time series?](Desktop-App-Manual-Statistics#export-1-s-data-or-save-the-epoch-level-time-series) in the desktop app manual; both apps write the same files.
