# Actipass CLI

A special CLI version of Actipass can be integrated into Windows system (or Linux/MacOS existing MATLAB installations with some tweaks) for quick batch processing or previewing all supported thigh worn accelerometer files. This feature is helpful to integrate Actipass into an existing CLI workflow, or do a quick quality check of a measurement and to give feedback to a participant. Tool will auto-detect the accelerometer brand. All we have to do is give the accelerometer file as a CLI argument or (right-click on a file and  “Send it to” Actipass in Windows). However, please be aware that full GUI version of Actipass is recommended for generating results for studies** since this tool bypasses some features of Actipass GUI version (see [Limitations](#limitations-and-differences-compared-to-actipass-gui-version)).

## Command line interface (for integrating into existing workflows)
See full functionality (e.g. to generate 1s PA/SB classification) available via command line. See: [CLI Usage](#cli-usage)

## Using Actipass_CLI source in MATLAB
Clone (or download) Actipass GitHub source code. Actipass CLI can be found at "[cli](https://github.com/Ergo-Tools/ActiPASS/tree/main/cli)" sub-directory. Add the folders "[library](https://github.com/Ergo-Tools/ActiPASS/tree/main/library)", "[algorithms](https://github.com/Ergo-Tools/ActiPASS/tree/main/algorithms)" and "[utils](https://github.com/Ergo-Tools/ActiPASS/tree/main/utils)" to MATLAB path and invoke "[actipass_cli.m](https://github.com/Ergo-Tools/ActiPASS/blob/main/cli/actipass_cli.m)". See command line arguments [CLI Usage](#cli-usage) (also given in "Usage_CLI.txt"). To run it in MATLAB or build "actipass_cli.exe" yourself, see the [CLI README](https://github.com/Ergo-Tools/ActiPASS/blob/main/cli/README.md). Builds made from the source do not check a licence.

Actipass_CLI source code is released under GPLV3 license and therefore please make sure any derivative work of Actipass_CLI be published in a similar license with correct attribution. However the rest of Actipass algorithms, library functions and utilities are released under permissive BSD 3-clause license.

## Installation and quick start guide (for windows binary executable)
**Prerequisite for using this version is that you already have a licensed version of Actipass installed in your system.** Usage of this tool falls under the same license agreement. ([See licensing info below](#licensing-for-binary-executable-version)). 

1. Download Actipass_CLI version from the link sent separately via Email: 
2. Start the Actipass_CLI installation by executing the file "Actipass_CLI_####.##_installer.exe" 
    
   ![image](https://github.com/user-attachments/assets/4e04aed8-08ac-4f06-8d1e-29f5796a6968)

3. Actipass_CLI will now be available via Windows start menu.
      
   ![image](https://github.com/user-attachments/assets/4b7d6da1-5e7e-444f-b07a-cee89e6adf0b)

4. Click “actipass_cli.exe” from Windows Start Menu. You will see a windows terminal window for some time and it will then automatically close. Now Actipass is registered as a Windows “Send To” destination.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/10dee269-52a6-483a-a23a-b00d3b29b22c)


5. In order to process any supported accelerometer file, just right click on the accelerometer file and select “Send To” -> “Actipass_CLI” as shown in the screenshot.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/3e44f639-1fee-4d0d-b9c3-aca030f1a047)

6. After the processing is completed, you will see three new files:

   * A daily PA and SB report in XLSX format (see [Daily table](#daily-table))
   * PA/SB visualization in PNG format
   * A QC file in CSV format (see [QC file](#qc-file))

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/b451c55a-5a52-4259-8a0a-d9e664984b15)

7. Most parameters which could be changed via Actipass advanced settings are also used by Actipass CLI version (if mode is set to "ADVANCED", see [CLI Usage](#cli-usage)). Therefore be careful that the intended processing parameters are set using the normal version of Actipass (also see [Limitations](#limitations-and-differences-compared-to-actipass-gui-version))

8. See the "ReadMe_CLI.txt" for additional features, using it via windows command prompt or integration with other tools.

## Other ways of using via Windows File Explorer:

* Drag and drop supported accelerometer raw data file on to "actipass_cli.exe"
* Associate supported accelerometer files with "actipass_cli.exe" (right click an accelerometer file and select "Open with")

## Licensing (for binary executable version)
1. If you do not yet have a license for Actipass GUI, first use the normal GUI version of Actipass and send [a new license request](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-User-Guide#licensing) to developers. 
2. Copy license files you received to Actipass configuration/license folder. You can type “%APPDATA%\Actipass” in windows file explorer address bar to open Actipass config folder where licenses are located.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/55824351-f127-4a00-a027-6acee9cb1fc7)

3. Then you will see the folder below. Copy new license files as seen in the screenshot below.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/6d2b924b-c507-473c-9ea3-0c430d0eaa9d)


## CLI Usage

### Syntax for usage via command line:
1. `actipass_cli.exe "file_in" out "file_or_folder_out" ID "ID" diary "file_diary" cal "file_cal" daily "on" vis "on" qc "on" loc "front" mode "PROPASS"`

   * file_in: first argument is always the full file-path to accelerometer raw data file
   * out: optional output file or a folder (only .csv, .xlsx or .mat files accepted)
   * ID: optional participant ID
   * diary: optional Actipass formatted diary Excel format
   * cal: optional calibration file (CSV or Excel, as written by Actipass). If given, the calibration values of the device are used (devices not in the file are auto-calibrated)
   * daily: optional. Default "on". "off" disables daily output table
   * vis: optional. Default "on". "off" disables activity visualizations
   * qc: optional. Default "on". "off" disables the QC file (`<ID>_actipass_QC.csv`, see [QC file](#qc-file))
   * loc: optional device location, for every accelerometer brand: default: "front": front-of-thigh, "right": right-thigh-side or "left": left-thigh-side.
   * mode: optional operation-mode. default: "PROPASS" (default settings) or "ADVANCED" (settings from the Actipass config files)

2. `actipass_cli.exe --help`
   * display help/readme text in console

3. `actipass_cli.exe --add-to-sendto`
   * add actipass_cli.exe to windows SendTo folder as a shortcut

**Examples:**

4. `actipass_cli.exe "testdata.cwa"`
    * daily output is saved as "testdata_dailyact.xlsx" in the same folder as testdata.cwa
    * quality-check visualization is saved as "testdata_QC-1.png" in the same folder as testdata.cwa
    * QC file is saved as "testdata_actipass_QC.csv" in the same folder as testdata.cwa

5. `actipass_cli.exe "testdata.csv" `
    * daily output is saved as "testdata_dailyact.xlsx" in the same folder as testdata.csv
    * quality-check visualization is saved as "testdata_QC-1.png" in the same folder as testdata.csv

6. `actipass_cli.exe "C:\Users\UNAME\Desktop\testdata.csv" out "C:\Users\UNAME\Downloads"`
    * 1s output is saved to "C:\Users\UNAME\Downloads\testdata_actipass_1s.mat"
    * daily output is saved to "C:\Users\UNAME\Downloads\testdata_actipass_dailyact.xlsx"
    * quality-check visualization is saved as "C:\Users\UNAME\Downloads\testdata_QC-1.png" 

7. `actipass_cli.exe "C:\Users\UNAME\Desktop\testdata.csv" out "C:\Users\UNAME\Downloads\test_out.csv"`
     * 1s output is saved to matlab binary file "C:\Users\UNAME\Downloads\test_out.csv" 
     * daily output is saved to "C:\Users\UNAME\Downloads\test_out_dailyact.xlsx"
     * quality-check visualization is saved as "C:\Users\UNAME\Downloads\test_out_QC-1.png"

8. `actipass_cli.exe "C:\Users\UNAME\Desktop\testdata.csv" out "C:\Users\UNAME\Downloads" ID "S0001"`
     * 1s output is saved to "C:\Users\UNAME\Deownloads\S0001_actipass_1s.mat"
     * daily is saved to "C:\Users\UNAME\Deownloads\S0001_actipass_daily.xlsx"
     * quality-check visualization is saved as "C:\Users\UNAME\Downloads\S0001_QC-1.png"

9. `actipass_cli.exe "C:\Users\UNAME\Desktop\testdata.csv" out "C:\Users\UNAME\Downloads" ID "S0001" diary "C:\Users\UNAME\Desktop\diary.xlsx"`
     * diary is used to trim data, define manual lying, bed, sleep or non-wear periods or divide data into intervals
     * 1s output is saved to "C:\Users\UNAME\Deownloads\S0001_actipass_1s.mat"
     * daily output is saved to "C:\Users\UNAME\Deownloads\S0001_actipass_daily.xlsx"
     * quality-check visualization is saved as "C:\Users\UNAME\Downloads\S0001_QC-1.png"

10. `actipass_cli.exe "C:\Users\UNAME\Desktop\testdata.csv" out "C:\Users\UNAME\Downloads" daily "off" vis "off"`
     * only 1s outputs is saved. (to "C:\Users\UNAME\Deownloads\testdata_actipass_1s.mat")
     

### Exit status

The exit status is the process exit code of actipass_cli.exe (`%ERRORLEVEL%` in the command prompt, `$LASTEXITCODE` in PowerShell):

| Exit status | Meaning |
|---|---|
| 0 | done, no warnings (it is still necessary to check for outliers) |
| 1 | done, with QC warnings: results are written, check the [QC file](#qc-file) |
| 2 | invalid arguments or output path |
| 3 | accelerometer file missing, unsupported or unreadable |
| 4 | no data to analyse (e.g. less than a day of data after trimming) |
| 5 | unhandled exception |

Exit status 0 and 1 mean that results were written; 2 and higher mean no results.

### Daily table

`<ID>_dailyact.xlsx` has one row per calendar day, with these columns in this order (durations in minutes, names as in the daily QC table of Actipass):

| Column | Meaning |
|---|---|
| `Date` | the calendar day |
| `Start`, `End` | first and last second of the day |
| `TotalDur`, `ValidDur` | data time of the day, and the same without non-wear |
| `Day_QC` | daily QC status as in the Actipass stats: NotOK (ValidDur below the minimum valid wear time, no walking together with too much other activity, no sleep interval on this and the previous day, or no awake time), Check (no walking, too much other activity or stairs, or a sensor error) or OK |
| `NW`, `Lie`, `Sit`, `Stand`, `Move`, `Walk`, `Run`, `Stair`, `Cycle`, `Other`, `SlpIBD`, `LieStill` | minutes of each activity |
| `Steps`, `avgCadence` | number of steps, and the mean cadence (steps/min) of walking, running and stairs |
| `nRises` | number of rises from sitting or lying |
| `SlowWalk`, `FastWalk` | walking below / at or above the slow/fast walking threshold |
| `SitLie` | all sitting and lying (Lie, Sit, SlpIBD and LieStill) |
| `SleepInt`, `TimeInBed` | sleep interval and time in bed (empty when not detected: time-in-bed detection off or failed, or sleep algorithm off; `SlpIBD` and `LieStill` too, and `LieStill` unless the sleep algorithm is InOut-Bed) |
| `thighRef`, `refPosInfo` | thigh reference position (degrees), and its method and angles |
| `NoWlk`, `TooMuchOther`, `TooMuchStair`, `NotEnoughWear`, `NoSleepInt` | daily QC flags (TRUE = flagged) behind the QC file's `NoWalking`, `TooMuchOther`, `TooMuchStair`, `NotEnoughWear` and `NotEnoughSI` |

### QC file

`<ID>_actipass_QC.csv` has one row with the same columns as the QC table of Actipass (thigh accelerometer only): `QC_Status` (OK, Check or NotOK), `TotalTime(h)`, `TimeWorn(h,%)`, `TimeRot(h,%)`, `TimeFlip(h,%)`, the flags `AutoFlipRotTrimErrs`, `NoWalking`, `TooMuchOther`, `TooMuchStair`, `NotEnoughWear`, `NotEnoughSI`, `RefPos_Errs`, `DataFile_Errs`, `AutoCal_Errs`, `Sensor_Errs`, `Vis_Errs`, `BedAlg_Errs`, `Diary_Warnings`, `RefPos_Warnings`, `QC_Warnings` and `Other_Exceptions` ("Yes" or "No"), `DeviceID`, `S.Freq`, `CalScale`, `CalOffst` and the trimming times. The CLI adds `Cal_Warnings` (calibration file problems), `Calibration` (method used), `RefPosInfo` (reference position method and angles of each day), `ExitCode` (the exit status) and `LegacyCode`.

### Legacy return codes (deprecated)

Versions before 2026.12.3 only printed a decimal return code in the console. It is still printed ("legacy return code"), written to the QC file (`LegacyCode`) and returned as the first output when actipass_cli is called in MATLAB, but it will be removed in a later version. It is the sum of: 1 unhandled exception or file reading error, 100 unknown or unsupported file type, 200 unknown CSV file type, 300 file not found, 400/500 invalid output path, 1000 calibration problems, 10000 orientation and trimming correction error, 100000 reference position errors or warnings (since 2026.12.3 once per file, before once per day), 1000000 times-in-bed and sleep detection error, 10000000 diary file not found, 20000000 invalid diary, 100000000 possible misclassification, 200000000 no sleep found for two consecutive days.

## Limitations and differences compared to Actipass GUI version

1. CLI mode uses the processing settings of Actipass (in mode "ADVANCED"; defaults in mode "PROPASS"): thigh reference position (auto1, auto2, diary or default, with the same fallbacks), lying algorithm, non-wear trimming, flips/rotations, cadence algorithm, time-in-bed and sleep algorithms, calibration method and the outlier limits. It ignores the following settings
   * ID-format, ID-length
   * Any trunk or calf accelerometer related setting
   * The cadence algorithms Wavelet1 and Wavelet2 (FFT is used instead)
   * Appending auto-calibration values to the calibration file
   * All visualization related settings
   * All stats generation settings (including intensity)

2. Other limitations
   * CLI trims raw-data based on diary start/stop only after loading data in full. GUI tries to trim data while loading if possible.
   * The daily table has the main daily values and flags of the daily QC table (see [Daily table](#daily-table)), but no trunk or calf values.

## Copyright notice:
Actipass CLI version is developed by: © Pasan Hettiarachchi at Occupational and Environmental Medicine, Department of Medical Sciences, Uppsala University

## See full license agreement:
https://github.com/Ergo-Tools/ActiPASS/wiki/License-agreement#license-and-usage-agreement



