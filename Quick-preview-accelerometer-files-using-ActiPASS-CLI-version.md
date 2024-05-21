# ActiPASS CLI

A special CLI version of ActiPASS can be integrated into Windows system for quick previewing all supported thigh worn accelerometer files. This feature is helpful to do a quick quality check of a measurement and to give feedback to a participant. Tool will auto-detect the accelerometer brand. All we have to do is right-click on a file and  “Send it to” ActiPASS. However, please be aware that this version is not recommended for generating results for studies since it bypasses some features of ActiPASS GUI version.

**Prerequisite for using this version is that you already have a licensed version of ActiPASS installed in your system.** Usage of this tool falls under the same license agreement. However separate CLI mode license is needed for using this tool ([See licensing info below](#licensing)). 

1. Download ActiPASS_CLI version from the link sent separately via Email: 
2. Extract it to a folder of your choice by double clicking the ActiPASS_CLI_####.##.#.exe
3. Go inside the extracted folder. You should see the files below.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/66d80df1-62b7-4cc7-a63a-418270af711c)

4. Double-click on “actipass_cli.exe”. You will see a windows terminal window for some time and it will then automatically close. Now ActiPASS is registered as a Windows “Send To” destination.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/10dee269-52a6-483a-a23a-b00d3b29b22c)


5. In order to process any supported accelerometer file, just right click on the accelerometer file and select “Send To” -> “ActiPASS_CLI” as shown in the screenshot.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/3e44f639-1fee-4d0d-b9c3-aca030f1a047)

6. After the processing is completed, you will see two new files:

   * A daily PA and SB report in XLSX format
   * And PA/SB visualization in PNG format

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/b451c55a-5a52-4259-8a0a-d9e664984b15)

7. Most parameters which could be changed via ActiPASS advanced settings are also used by ActiPASS CLI version. Therefore be careful that the intended processing parameters are set using the normal version of ActiPASS.

8. See the "ReadMe_CLI.txt" for additional features, using it via windows command prompt or integration with other tools.

## Licensing
1. First use the normal GUI version of ActiPASS and send [a new license request](https://github.com/Ergo-Tools/ActiPASS/wiki/ActiPASS-User-Guide#licensing) to developers.
2. Copy license files you received to ActiPASS configuration/license folder. You can type “%APPDATA%\ActiPASS” in windows file explorer address bar to open ActiPASS config folder where licenses are located.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/55824351-f127-4a00-a027-6acee9cb1fc7)

3. Then you will see the folder below. Copy new license files as seen in the screenshot below.

   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/6d2b924b-c507-473c-9ea3-0c430d0eaa9d)


 


