Definitions of the variables in the Actipass statistics tables. After **Generate statistics**, Actipass saves the variables to these tables in the project folder, depending on the table format:

1. **Actipass_Daily_LongFormat_MasterFile.csv** (long format): one row per participant and calendar day.
2. **ProPASS_WideFormat_MasterFile.csv** (wide format): one row per participant, with the variables of each valid day suffixed with the day number (by default the first 7 valid days, see [ProPASS daily validity criteria](ProPASS-daily-validity-criteria)), followed by their averages ([see below](#participant-averages-wide-format-table)).
3. **Actipass_Events_LongFormat_MasterFile.csv** (long format): one row per diary-defined interval (an "event") or per clock hour ([see below](#event-table)).

Where the tables are and when they are made is explained in [Actipass project folder structure](Actipass-project-folder-structure#statistics-tables). This page is based on the [variable definitions workbook of Actipass 1.50](https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS_Variable-definitions_NewFormat_ActiPASS_Version_1.50.xlsx), updated to the current version: variables that are not in the 1.50 workbook say so in their comments (**Not in the 1.50 workbook**).

All times are in minutes unless stated otherwise.

## Participant variables

| Variable | Definition | Comments |
|---|---|---|
| `SubjectID` | ID found using accelerometer filenames automatically or separate key file connecting IDs to accelerometer file names |  |
| `QC_Status` | Auto detected preliminary quality check (QC) flag. | QC flag is auto detected using predefined outlier criteria. Additionally technical errors can also generate QC flag. Possible values: "OK", "Check" or "NotOK" |
| `Batch` | A string containing Actipass batch process date and time | example "2022-03-28 15.12.34" |
| `Sensor_Errs` | "Yes" when the automatic calibration indicates a sensor problem | **Not in the 1.50 workbook.** Sets the QC status to "Check". |
| `Calf_Errs` | With the calf accelerometer only: "Yes" when there is an error with the calf data, for example no matching calf file | **Not in the 1.50 workbook.** Sets the QC status to "NotOK". |
| `NumDays` | Number of days present in the accelerometer data after automatically trimming Non-wear (NW) days in the beginning and end |  |
| `NumValidDays` | Number of valid days (default valid day criteria is based on at least 20h of wear time) |  |
| `NumWorkDays` | Number of work days detected. A work day is a day where some time of the day is flagged as "Work" by diary. | Not available for ProPASS tables. Only available when work/leisure diary is given |
| `NumLeisureDays` | Number of leisure days detected. A leisure day is where some or whole part of the day is flagged as leisure, but not as work. | Not available for ProPASS tables. Only available when work/leisure diary is given |

## Daily variables

The following variables are derived daily. A day is a calendar day starting from 00:00:00 and ending with 23:59:59. The first and last day could be partial days.

These variables are saved to two different tables named "Actipass_Daily_LongFormat_MasterFile.csv" and "ProPASS_WideFormat_MasterFile.csv".<br>In "ProPASS_WideFormat_MasterFile.csv":<br>Only days determined to be valid (see below) are listed.<br>Each variable is suffixed with day number. For example the suffix "_1" in "Date_1" indicates the day number 1.

| Variable | Definition | Comments |
|---|---|---|
| `Date` | The date in ISO format (yyyy-mm-dd) |  |
| `Day` | The day name in English |  |
| `Weekend` | A T/F flag whether the given day is Saturday or Sunday |  |
| `DayType` | Whether the day is a work-day or a leisure day. | See definitions of number of work and leisure days above. Possible values "Work", "Leisure" or empty |
| `DayStart` | The start of the day in 24h format (HH:MM:SS). This is normally 00:00:00 for full days |  |
| `DayStop` | The end of the day in 24h format (HH:MM:SS). This is normally 23:59:59 for full days |  |
| `Day_QC` | The auto detected quality check flag for the day. possible values: "OK", "Check" or "NotOK" | ProPASS wide-format table ("ProPASS_WideFormat_MasterFile.csv") contains only days where this flag is "OK" |
| `refPosInfo` | Automatic individual calibration angles (in degrees) for this day. Given as absolute inclination and forward backward inclination of thigh at the reference-position |  |
| `NotEnoughWear` | A flag indicating if the day has not enough wear time (20 hrs). | Should always be zero for the table "ProPASS_WideFormat_MasterFile.csv" |
| `NoWlk` | A flag indicating if the day has less than 30s of walking | When a day has not enough walking, it affects the individual calibration (reference-positions) and it can then lead to less accurate classifications |
| `TooMuchOther` | A flag indicating if more than 30 minutes of "other" exist in the day | Too much other itself is not necessarily a problem. Those times can be actual activities/scenarios which are not detected by Actipass. However if it is combined with no-walking or no standing then, an individual calibration error, an orientation error or other technical error could be the cause of this . |
| `TooMuchStair` | A flag indicating more than 120 minutes of stair-walking present in the day. | Too much stair walking most probably means walking/hiking in steep hills, confusion with bicycling (somewhat rare but possible) etc. |
| `NoSleepInt` | A sleep-interval (a mid-point of a sleep interval to be precise) is not found within the day. Only set when bedtime detection worked and a sleep algorithm is on (since 2026.12.4; before, days without bedtime or sleep detection were flagged too) | This is not necessarily a problem. this day will then have much higher sedentary times than the other days. Missing sleep could be due to other problems such as individual calibration or orientation issues |
| `NumPrimaryBDs` | Number of primary bedtimes (mid points) found within the current day | The sleep algorithm is used only within these primary bedtimes. See definition of sleep below. |
| `NumExtraBDs` | Number of possible extra bedtimes found within the current day | Sleep algorithm is not used for extra bedtimes. See definition of sleep below. |
| `TooMuchKneel` | With the calf accelerometer only: a flag indicating that the day has more kneeling than the **Too much kneel** limit | **Not in the 1.50 workbook.** Empty (NaN) for participants without calf data. |
| `AngleCalfWalk` | With the calf accelerometer only: the mean calf inclination (degrees) during walking on this day | **Not in the 1.50 workbook.** Empty (NaN) for participants without calf data. |

### Domain variables (work, leisure, ...)

A day can be further sub-divided into domains such as 'Work' and 'Leisure' and following variables can be generated for each such sub-domain within a calendar day. Such variables will be prefixed with the domain (Ex. Work_Duration) This additional domain specific data is available only when the additional diary containing such data is included in Actipass processing, and also the relevant domain names are specified under "Stat Domains" options before stats generation.


### Exclusions, non-wear and validity

Variables related to exclusions, non-wear and validity. All times are given in minutes. These variables satisfy the equations:<br>Duration = Excluded + NonWear + ValidDuration<br>and<br>NonWear = AwakeNW + SlpIntNW

| Variable | Definition | Comments |
|---|---|---|
| `Excluded` | Time excluded from analysis by the special diary event "X" |  |
| `Duration` | Total measured time for the day (1440 minutes for full days) |  |
| `NonWear` | Time of auto or manually defined non-wear (NW) during the day |  |
| `AwakeNW` | The time of NW outside any periods flagged as sleep-intervals. | There could be more than one sleep-intervals happening for a given calendar day. It's important to highlight that this time is not a part of Awake variable below |
| `SlpIntNW` | The time of NW inside any periods flagged as sleep-intervals. | There could be more than one sleep-intervals happening for a given calendar day. It's important to highlight that this time is not a part of SleepInterval below |
| `ValidDuration` | The valid time which can be used for analysis for this day |  |

### Bedtime, sleep interval and awake time

Variables related to the bedtime, sleep-interval and awake time. All times are given in minutes. These variables satisfy the equation: ValidDuration = Awake + SleepInterval

Values that were not detected are empty (NaN), not 0 (since 2026.12.4): `Bedtime` when bedtime detection is off (setting "Bedtime") or failed; `SleepInterval`, `SlpIntNW`, `Sleep`, `SleepInBed`, `Awake` and `AwakeNW` also when the sleep algorithm is off (setting "Sleep Alg"); `LieStill` unless the sleep algorithm is "InOut-Bed". The same holds for `timeSlpInBD`, `timeLieStill`, `timeSI` and `timeBed` of the daily QC table, and `timeKneel` and `AngleCalfWalk` there are empty without calf data. Since 2026.12.5, `Lie` and `Sit` (and their bout variables such as `Lie_P50`) are empty when no lying algorithm ran (setting "Lying algorithm" `off`, or `trunk` without trunk data); `SitLie` is always given. The same holds for `timeLie` and `timeSit` of the daily QC table.

| Variable | Definition | Comments |
|---|---|---|
| `Awake` | The time within ValidDuration of this calendar day which is not flagged as belonging to a sleep-interval |  |
| `Bedtime` | The time within this calendar day which is flagged as belonging to a times-in-bed | A calendar day usually contains more than one (full or partial) times-in-bed. This variable is calculated by counting the number of epochs (1s) which are flagged as belonging to most probable times-in-bed which are identified by considering long continuous periods of lying-down (see "Lie" below) and also prolonged periods of sitting to a lesser extent. |
| `SleepInterval` | The time within ValidDuration of this calendar day which is flagged as belonging to a sleep-interval. | A sleep interval is theoretically defined as the time between the first sleep onset (see below for "Sleep") and the last awakening within each times-in-bed (see "Bedtime" above). Therefore, a calendar day usually contains more than one (full or partial) sleep-intervals. This variable is calculated by counting the number of epochs (1s) which are flagged as belonging to a sleep-interval. |
| `Sleep` | Total sleep time within ValidDuration of this calendar day | “Sleep” is identified in a process of two stages. First periods of times-in-bed are identified (see above). Then “Sleep” is defined as the total time of sleep detected within such periods of times-in-bed according to Actipass sleep algorithm<br><https://doi.org/10.1111/jsr.13725> |
| `SleepInBed` | The total times of sleep within a bedtime. This is also the time of sleep inside sleep_intervals by definition of sleep-interval. | See definition of Sleep above |
| `LieStill` | The total time of possible sleep outside a bedtime (not available under ProPASS mode) | This is found using running Actipass sleep algorithm on bouts of lying (see "Lie" below) episodes outside bedtimes. In Actipass versions prior to 1.50 this was called "SleepOutBed" |

### Activity and posture times

Activity/Posture times and cadence related variables. These variables are defined within "Awake". All times are given in minutes. These variables satisfy the equation: Awake = Lie + Sit + Stand + Move + Walk + Run + Stair + Cycle + Other (+ Kneel with the calf accelerometer)

| Variable | Definition | Comments |
|---|---|---|
| `Lie` | Time of lying. If LieStill is defined, time of 'Lie' also contains that time. | Lying down is differentiated from sitting within the combined posture 'SitLie' by the thigh-rotation based algorithm validated in Hettiarachchi et al. (2021), [Validity of a Non-Proprietary Algorithm for Identifying Lying Down Using Raw Data from Thigh-Worn Triaxial Accelerometers](https://doi.org/10.3390/s21030904) (see [Actipass References](Actipass-References) and the setting [Lying algorithm](Desktop-App-Manual-Settings#lying-algorithm)). Empty (NaN) when no lying algorithm ran (Lying algorithm `off`, or `trunk` without trunk data); with Lying algorithm `diary`, lying is the sitting in the diary bed periods. |
| `Sit` | Time of sitting | See 'Lie' above. Empty (NaN) when no lying algorithm ran; then use `SitLie`. |
| `SitLie` | Time of sitting or lying. If LieStill is defined, time of 'SitLie' also contains that time. | The combined posture 'SitLie' further differentiated to 'Lie' and 'Sit' above. These behaviours are derived according to Acti4 algorithm: <https://doi.org/10.1123/jpah.2011-0347> |
| `Stand` | Time of standing | Based on Acti4 |
| `Move` | The time of 'move'. 'Move' is defined as periods where person is in standing posture with certain movements above the threshold for standing posture (ex. intermittent steps), but no purposeful walking. | Based on Acti4 |
| `StandMove` | Time of standing or moving | Based on Acti4 |
| `Walk` | Time of walking | Based on Acti4 |
| `Walk_Slow` | Time of walking with a cadence lower than 100 | Based on Acti4. See [Cadence-algorithms-in-Actipass](Cadence-algorithms-in-Actipass) |
| `Walk_Fast` | Time of walking with a cadence equal or higher than 100 | Based on Acti4. See [Cadence-algorithms-in-Actipass](Cadence-algorithms-in-Actipass) |
| `Run` | Time of running | Based on Acti4 |
| `Stair` | Time of stair-walking (all stair walking like activities are counted. i.e. terrain walking etc.) | Based on Acti4 |
| `Cycle` | Time of cycling | Based on Acti4 |
| `Kneel` | Time of kneeling or squatting | **Not in the 1.50 workbook.** With the calf accelerometer only. Empty (NaN) for participants without calf data (processed without the calf accelerometer, no calf file, or calf errors). Kneeling is in the intensity classes like "Other" (`MET_Kneel` 1.55, or the walking MET with a cadence). Kneeling/squatting detection is based on algorithm described in [this article](https://pubmed.ncbi.nlm.nih.gov/32100646/) |
| `Upright` | Time of all upright activities/postures (i.e. Stand + Move + Walk + Run + Stair) | Based on Acti4 |
| `Other` | Time of activities in "Other" postures/activities with movements which cannot be classified into known activities/postures | Based on Acti4 (also called 'rowing'). Time of 'Other' could be high due to various reasons such as: actual activities such gym equipment, rowing/kayaking or individual calibration issues. |

### Intensity classes

Each second gets a MET value from its activity type (the `posture` intensity algorithm), and the MET values are put into intensity classes. The MET values, cut-offs and references are on the page [How intensity (MET) is calculated by Actipass](How-intensity-is-calculated-by-Actipass). With the experimental `raw+posture` algorithm the classes come from the estimated energy expenditure (PAEE) instead, and the activity lists in the comments below do not apply.

| Variable | Definition | Comments |
|---|---|---|
| `INT1` | Time spent on activities classified as sedentary | "Sit" and "Lie" |
| `INT2` | Time spent on activities classified as low physical activity | "Stand", "Move", "Walk_Slow" (walking with a cadence lower than 100/min), and "Other" with no periodic movements and "Other" with periodic movements with a cadence lower than 100/min) |
| `INT2_Amb` | Time spent on ambulatory activities classified as low physical activity (standing excluded) | "Move", "Walk_Slow" (walking with a cadence lower than 100/min), "Other" with no periodic movements, and "Other" with periodic movements with a cadence lower than 100/min) |
| `INT3` | Time spent on activities classified as moderate physical activity | "Walk" (with a cadence between 100-135/min) and "Other" with periodic movements with a cadence between 100-135/min |
| `INT4` | Time spent on activities classified as vigorous physical activity | "Run", "Cycle", "Stair", "Walk" with a cadence higher than 135/min , "Other" with periodic movement with a cadence higher than or equal to 135/min |
| `INT34` | Time spent on activities classified as moderate and vigorous physical activity | "INT3" and "INT4" |

### Cadence (steps)

Cadence related variables. Cadence is only detected for walking, running and stair-walking

| Variable | Definition | Comments |
|---|---|---|
| `NumSteps` | Total number of steps per this day | See [Cadence-algorithms-in-Actipass](Cadence-algorithms-in-Actipass) |
| `NumStepsWalk` | Number of steps during walking |  |
| `NumStepsRun` | Number of steps during running |  |
| `TotalTransitions` | Number of changes of activity type within the day (or domain) | **Not in the 1.50 workbook.** Also counts the changes to and from non-wear or excluded periods. |

### Time percentiles of continuous segments

Time percentiles of continuous segments of activity/posture/intensity-classes and breaks of activity/posture/intensity-classes. The posture "SitLie" is chosen as an example. These Variables could also be derived for following activity/postures as well as intensity classes.<br>Lie, Sit, SitLie, Stand, Move, StandMove, Walk, Run, Stair, Cycle, Upright, Other, INT1, INT2, INT2_Amb, INT3, INT4, INT34

These variables are made with the bout variables (**Bouts** `on`), for the same behaviours and intensity classes. They are calculated from the direct output of the activity detection with an epoch of 1 s, so any sporadic break, misclassification or ambiguity affects them. Additional percentile variables can be enabled in a configuration file, see [Adjusting algorithm parameters](Adjusting-algorithm-parameters,-and-options-which-are-not-exposed-via-GUI).

In the names below, replace `SitLie` with the behaviour or intensity class.

| Variable | Definition | Comments |
|---|---|---|
| `SitLie_P50` | 50th percentile (median) of duration distribution of 'SitLie' segments |  |
| `SitLie_T50` | Total time of continuous segments of 'SitLie' longer than median length. |  |
| `SitLie_P10` | 10th percentile of duration distribution of 'SitLie' segments |  |
| `SitLie_P90` | 90th percentile of duration distribution of 'SitLie' segments |  |
| `SitLie_T30min` | Total time duration of segments longer than 30 minutes of 'SitLie' |  |
| `SitLie_N30min` | Number of segments longer than 30 minutes of 'SitLie' |  |
| `SitLie_Tmax` | Time of longest continuous 'SitLie' segment |  |
| `SitLie_NBreaks` | Number of breaks of sitting or lying postures. (i.e. this is the number of times a person rises from a sitting or a lying posture) |  |

### Bout variables

Bouts related variables of activity/posture/intensity-classes. The combined posture "SitLie" is chosen as an example. These Variables could also be derived for following activity/postures as well as intensity classes.<br>Lie, Sit, SitLie, Stand, Move, StandMove, Walk, Run, Stair, Cycle, Upright, Other,INT1, INT2, INT2_Amb, INT3, INT4, INT34

Bout variables are made only when **Bouts** is `on` (default `off`), for the behaviours and intensity classes selected in **Bout variables** (default `SitLie`, `Upright`, `INT34`). In ProPASS mode the bout break is 20 s and the bout threshold 0 (off); in advanced mode both can be changed. The time variables (`..._bouts_TH`, `..._bouts_TL`) contain the actual time of the behaviour or intensity class in the bouts, not the bout length (which includes the short breaks). The bout length only decides which bout lengths a bout belongs to. See [How bout variables are derived by Actipass](How-bout-variables-are-derived-by-Actipass). Additional bout variables can be enabled in a configuration file, see [Adjusting algorithm parameters](Adjusting-algorithm-parameters,-and-options-which-are-not-exposed-via-GUI).

In the names below, replace `SitLie` with the behaviour or intensity class.

| Variable | Definition | Comments |
|---|---|---|
| `SitLie_1min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 1 min (breaks not included) |  |
| `SitLie_2min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 2 min (breaks not included) |  |
| `SitLie_3min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 3 min (breaks not included) |  |
| `SitLie_4min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 4 min (breaks not included) |  |
| `SitLie_5min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 5 min (breaks not included) |  |
| `SitLie_10min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 10 min (breaks not included) |  |
| `SitLie_30min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 30 min (breaks not included) |  |
| `SitLie_60min_bouts_TH` | Time (min) of SitLie itself in SitLie bouts with a bout length of at least 60 min (breaks not included) |  |
| `SitLie_1min_freq_H` | Number of SitLie bouts with a bout length of at least 1 min |  |
| `SitLie_2min_freq_H` | Number of SitLie bouts with a bout length of at least 2 min |  |
| `SitLie_3min_freq_H` | Number of SitLie bouts with a bout length of at least 3 min |  |
| `SitLie_4min_freq_H` | Number of SitLie bouts with a bout length of at least 4 min |  |
| `SitLie_5min_freq_H` | Number of SitLie bouts with a bout length of at least 5 min |  |
| `SitLie_10min_freq_H` | Number of SitLie bouts with a bout length of at least 10 min |  |
| `SitLie_30min_freq_H` | Number of SitLie bouts with a bout length of at least 30 min |  |
| `SitLie_60min_freq_H` | Number of SitLie bouts with a bout length of at least 60 min |  |
| `SitLie_1min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 1 min |  |
| `SitLie_2min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 2 min |  |
| `SitLie_3min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 3 min |  |
| `SitLie_4min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 4 min |  |
| `SitLie_5min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 5 min |  |
| `SitLie_10min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 10 min |  |
| `SitLie_30min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 30 min |  |
| `SitLie_60min_bouts_TL` | Time (min) of SitLie itself in SitLie bouts or periods shorter than 60 min |  |
| `SitLie_1min_freq_L` | Number of SitLie bouts or periods shorter than 1 min |  |
| `SitLie_2min_freq_L` | Number of SitLie bouts or periods shorter than 2 min |  |
| `SitLie_3min_freq_L` | Number of SitLie bouts or periods shorter than 3 min |  |
| `SitLie_4min_freq_L` | Number of SitLie bouts or periods shorter than 4 min |  |
| `SitLie_5min_freq_L` | Number of SitLie bouts or periods shorter than 5 min |  |
| `SitLie_10min_freq_L` | Number of SitLie bouts or periods shorter than 10 min |  |
| `SitLie_30min_freq_L` | Number of SitLie bouts or periods shorter than 30 min |  |
| `SitLie_60min_freq_L` | Number of SitLie bouts or periods shorter than 60 min |  |

## Participant averages (wide-format table)

**Not in the 1.50 workbook.** At the end of each row of **ProPASS_WideFormat_MasterFile.csv**, every daily variable (from `Duration` on, including the domain variables) is repeated with the suffix `_Avg`: its mean over the valid days selected for the table (missing values left out). For example `Sit_Avg` is the mean daily sitting time.

## Event table

**Actipass_Events_LongFormat_MasterFile.csv** has one row per event (diary-defined interval) or, with the **Hourly** table format, per clock hour. Each row has `SubjectID`, `QC_Status` and `Batch`, then the columns below, and then the same variables as a day (from `Duration` on: exclusions and validity, bedtime and sleep, activity times, intensity classes, steps, percentile and bout variables). Events are not checked for validity like days.

| Variable | Definition | Comments |
|---|---|---|
| `EventStart` | Start of the event (date and time) | |
| `EventStop` | End of the event (date and time) | |
| `Event` | The event name from the diary (for example Work or Leisure); with **Hourly**, `Hour_HH` (for example `Hour_08`) | |
| `Comment` | The comment of the event in the diary | |

## Trunk variables

**Not in the 1.50 workbook.** With a trunk accelerometer and **Save trunk angle data** on, trunk inclination variables are added at the end of the daily and event tables: `RefPosStr`, `NW_Trnk`, `Valid_Trnk`, `VrefTrunkAP`, `VrefTrunkLat`, `IncTrunkNN`, `PctTrunkNN`, `ForwardIncTrunk…NN`, `IncTrunk…Max60` and `IncTrunkWalk`. They are defined in [Actipass trunk variables](Actipass-trunk-variables). They are empty for participants processed without the trunk accelerometer (or without **Save trunk angle data**).
