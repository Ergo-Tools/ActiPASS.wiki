
## Actipass diary
An optional diary can be used to divide a day (or even the whole measurement) into seperate intervals and and generate PA and SB variables for each interval. Actipass has a sequential diary format where an interval (an "Event" according to Actipass terminology) lasts until the begining of next interval or until the end of data.

## See: [Actipass example diary file with instructions](https://view.officeapps.live.com/op/view.aspx?src=https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx).

[![diary-file-format](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/a8a10394-2b84-4720-98cb-9c42faed0426)](https://view.officeapps.live.com/op/view.aspx?src=https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx)

## Special diary events

Some event names make Actipass do something (names are not case-sensitive):

| Event | What it does |
|---|---|
| `Start`, `Stop` | Only the data between Start and Stop is loaded and analysed. |
| `Ref` | A time of standing still upright, for the diary reference position (individual calibration). |
| `Night`, `Bed`, `Bedtime` | Time in bed: used by the diary time-in-bed and lying settings, and makes the non-wear algorithm less sensitive. |
| `NW`, `MNW`, `FNW`, `ForcedNW` | Manual or forced non-wear: all activities in the period become non-wear (for example the accelerometer was carried in a bag). |
| `FW`, `ForceW`, `ForcedW`, `MW` | Manual or forced wear (added in Actipass 2026.12.7): non-wear found by the automatic algorithm in the period is ignored and the detected activities are kept, also at the start and end of the data (not trimmed). Use it only when the participant surely wore the accelerometer, for example when sitting very still for a long time was detected as non-wear. |
| `X` | The period is left out of the statistics. |
| `NE` | "No event": not special, but a suggested name to end an event when the next one is unknown. |

Every event lasts until the next one, so the time of a non-wear or forced-wear period is reported under that
event name (for example `FW`), not under the work or leisure event around it.

## Actipass diary quality checker

A built-in tool exists in Actipass to conduct a quality check of Actipass formatted diary. The tool will find invalid date/time formats and also find the durations of each event/interval and sort the data by durations. It can also find unfinished diary events (where an event starts but never finishes and lasts until the end of measurement).
 
![diary-quality-check](https://user-images.githubusercontent.com/26480941/227443040-2fd73e18-7c4d-4999-9cad-b7696da985e1.PNG)
