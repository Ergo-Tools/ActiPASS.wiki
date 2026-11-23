
## Actipass diary
An optional diary can be used to divide a day (or even the whole measurement) into seperate intervals and and generate PA and SB variables for each interval. Actipass has a sequential diary format where an interval (an "Event" according to Actipass terminology) lasts until the begining of next interval or until the end of data.

## See: [Actipass example diary file with instructions](https://view.officeapps.live.com/op/view.aspx?src=https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx).

[![diary-file-format](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/a8a10394-2b84-4720-98cb-9c42faed0426)](https://view.officeapps.live.com/op/view.aspx?src=https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS-Diary-example.xlsx)

## Actipass diary quality checker

A built-in tool exists in Actipass to conduct a quality check of Actipass formatted diary. The tool will find invalid date/time formats and also find the durations of each event/interval and sort the data by durations. It can also find unfinished diary events (where an event starts but never finishes and lasts until the end of measurement).
 
![diary-quality-check](https://user-images.githubusercontent.com/26480941/227443040-2fd73e18-7c4d-4999-9cad-b7696da985e1.PNG)
