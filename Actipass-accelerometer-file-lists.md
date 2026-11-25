# Actipass accelerometer file lists

Instead of choosing accelerometer files directly, you can open a list of accelerometer files: an Excel file
(`.xlsx` or `.xls`). A file list is recommended when the accelerometer files are in different folders, when the
participant **IDs are not part of the file names**, or when each participant also has a **trunk** and/or **calf**
accelerometer. One list can then give the files of all three sensors.

## Columns

| Column | Required | Content |
|---|---|---|
| `ID` | recommended | The participant ID. Without it, the IDs are taken from the file names with the ID format. |
| `Filenames` | yes | The full path of the **thigh** accelerometer file. |
| `TrunkFilenames` | no | The full path of the **trunk** accelerometer file (needs the `ID` column). |
| `CalfFilenames` | no | The full path of the **calf** accelerometer file (needs the `ID` column). |

Other columns, for example a device number, are ignored. The column names must be written exactly as above.

## Example: thigh, trunk and calf files

| ID | Filenames | TrunkFilenames | CalfFilenames |
|---|---|---|---|
| P001 | D:\Study\Acc\P001\12345_0001.cwa | D:\Study\Acc\P001\23456_0001.cwa | D:\Study\Acc\P001\34567_0001.cwa |
| P002 | D:\Study\Acc\P002\12346_0002.cwa | D:\Study\Acc\P002\23457_0002.cwa | D:\Study\Acc\P002\34568_0002.cwa |
| P003 | E:\Followup\P003_thigh.cwa | | E:\Followup\P003_calf.cwa |

Here `P003` has no trunk file: that participant is processed without trunk data, and the QC table notes the missing
file. The trunk and calf files are used only when the trunk or calf accelerometer is turned on; then they are taken
from the list instead of from a folder. Only Axivity CWA and WAV files can be used for the trunk and calf.

For the thigh files alone, the list needs only the `ID` and `Filenames` columns (or only `Filenames`):

![list-of-acc-files](https://user-images.githubusercontent.com/26480941/228245526-90eaa80b-d6a1-4cc4-b48f-02a60d62c21c.PNG)

## Rules

- All thigh files in the list must be of the **same device type**: you **cannot mix** for example Axivity `.cwa`
  files and ActiGraph `.csv` files. For CSV files the header of the first file is used to find the device type, so
  you also **cannot mix** CSV files of several brands.
- Rows whose thigh file does not exist are left out.
- If an ID appears more than once, only one row per ID is kept.

## More information

- Desktop app: [Use an Excel file list](Desktop-App-Manual-Data#use-an-excel-file-list) and
  [How trunk and calf files are found](Desktop-App-Manual-Data#how-trunk-and-calf-files-are-found).
- Classic app: [Adding accelerometer files](Actipass-User-Guide#adding-accelerometer-files).
