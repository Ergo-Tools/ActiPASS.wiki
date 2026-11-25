
# Actipass FAQ

**Some of the frequently asked questions are listed below. If your specific question is not mentioned in this wiki page, perhaps it is already discussed at [Actipass discussions](https://github.com/Ergo-Tools/ActiPASS/discussions). Otherwise raise your question there.**

* [General questions](#general-questions)
* [Questions related to Processing accelerometer data](#questions-related-to-processing-accelerometer-data)
* [Questions related to quality checking Actipass output](#questions-related-to-quality-checking-actipass-output)
* [Questions related to variables and stats generation process](#questions-related-to-variables-and-stats-generation-process)
* [Troubleshooting](#troubleshooting)

### General questions

* #### How can get help processing, quality checking, understanding variables and generating statistics?

   Please use [Github discussions](https://github.com/Ergo-Tools/ActiPASS/discussions). Use the section **"Help with processing, quality checking or generating statistics"**. Be concise and very specific. Attach execution logs and quality check figures if applicable. Remove sensitive information from files you attach.

* #### How can I give feedback?

   Please use [Github discussions](https://github.com/Ergo-Tools/ActiPASS/discussions).

* #### How can I report a bug?

   Please use [Github discussions](https://github.com/Ergo-Tools/ActiPASS/discussions). Use the section **"Report a bug"**. Be concise and very specific. Attach execution logs and quality check figures if applicable. Remove sensitive information from files you attach.

* #### Can I use Actipass with chort "XXXXXX" who are not healthy adults or have special physical or sedentary behaviours?

   Actipass algorithms are validated against healthy adults populations. However it might be possible to use Actipass with other populations. Also it might be necessary to disable (or ignore) certain detection of certain behaviours (like sleep, stair-walking, bicycling etc.)

* #### Is Actipass free software?

   Yes, it's free to use. Please read the [license terms](https://github.com/Ergo-Tools/ActiPASS/wiki/License-agreement).

* #### Is Actipass open source?

   Our aim is to always publish all Actipass algorithms and workflow as open source. Currently all algorithms are available as open source except code related GUI itself and workflow controlled by the GUI. 

* #### How do I renew an expired license?

   To renew an expired license, please follow the guide [Renew an existing license](Renew-an-existing-license).

* #### How do I uninstall Actipass?

   First uninstall the Matlab runtime from Windows "Add or Remove Programs". Then delete the folder containing Actipass executable files.

* #### How do I reset Actipass settings to defaults?

   Actipass default settings are called "ProPASS" settings. Press `"Edit -> ProPASS mode -> Set all settings to ProPASS defaults"`

* #### How do I enable Actipass advanced mode of processing?

   Press `"Edit -> ProPASS mode -> Disable ProPASS mode"`. In order to do this Actipass advanced mode license is required.

* #### How do I disable Actipass advanced mode and enable ProPASS mode?

   Actipass default settings are called "ProPASS" settings. Press `"Edit -> ProPASS mode -> Set all settings to ProPASS defaults"`

* #### Does Actipass connect to internet (and talk to mothership)?

   No. Actipass works completely offline. It will open the default browser for displaying help.

* #### Does Actipass collect usage statistics or any other information from user?

   No. No usage statistics are collected.

### Questions related to Processing accelerometer data

* #### How can I add accelerometer files to a batch if they exist in their own folders?

   See [accelerometer file lists](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-accelerometer-file-lists)

* #### How to run a batch process with only a selected list of accelerometer files?

   See [accelerometer file lists](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-accelerometer-file-lists)

* #### If Actipass has automatic orientation detection, why is it necessary to specify orientation?

   See [Adding accelerometer files section 1](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-User-Guide#adding-accelerometer-files)

* #### How automatic orientation detection work?

   It uses walking detection based on frequency profiling vector magnitude for detecting rotations (upside down)  and a crude "Sit" detection for identifying flips (inside out).

* #### What is accelerometer device specific calibration?

   It accounts for small sensor errors using free living data using the [autocalibration algorithm by Hees et al.](https://pubmed.ncbi.nlm.nih.gov/25103964/).

* #### What is participant specific calibration (called reference-positions)?

   This is called reference-positions in Actipass terminology. This process accounts for the individual factors (such as shape of thigh, walking gait) and accelerometer placement deviations. Actipass uses periods of walking to do such an individual calibration.

### Questions related to quality checking Actipass output

* #### What are Actipass quality-check visualization and how to use them?

   See [Quality checking a project](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-User-Guide#quality-checking-a-project)

* #### Can you give some hints for efficient quality-checking?

   Make full use of the quality check figures. One can browser through them very fast and still see peculiar patterns in activities/behaviours. Also don't forget to read [Quality checking a project](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-User-Guide#quality-checking-a-project)

### Questions related to variables and stats generation process

* #### What are Actipass outlier and exclusion criteria?

   Under ProPASS mode Actipass exclude days according to [ProPASS daily validity criteria](https://github.com/Ergo-Tools/ActiPASS/wiki/ProPASS-daily-validity-criteria)

* #### How can I exclude certain participants (files) from statistics?

   The stats generation module takes the "QC_Status" column of [Actipass_QC_MasterFile.xlsx](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure#5-actipass_qc_masterfilexlsx) into consideration. Set "QC_Status" to "NotOK" to manually exclude participants from final statistics.

* #### How can I have my own daily validity criteria?

    The file [Actipass_Daily_LongFormat_MasterFile.csv](https://github.com/Ergo-Tools/ActiPASS/wiki/Actipass-project-folder-structure#6-actipass_daily_longformat_masterfilecsv) include all days with accelerometer data. Use this file and include/exclude days according to your own validation criteria. This file already contains valuable quality check flags which can be used derive such a customized validity criteria.

* #### Can you add variable "X" which defines "XXXXXXXXX"?

### Troubleshooting

* #### Actipass crashed, what can I do now?

   Please use [Github discussions](https://github.com/Ergo-Tools/ActiPASS/discussions). Use the section **"Report a bug"**. Be concise and very specific.

* #### Actipass produces unrealistic results (or complete garbage). What went wrong?

   Please use [Github discussions](https://github.com/Ergo-Tools/ActiPASS/discussions). Use the section **"Report a bug"**. Be concise and very specific.

* #### Actipass is slow to process data. Is it possible to make it faster?

   Set the "visualization" level to "QC" or "none". However no visualizations are not recommended.
