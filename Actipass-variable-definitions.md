Definitions of the variables in the Actipass statistics tables. After **Generate statistics**, Actipass saves the variables to these tables in the project folder, depending on the table format:

1. **Actipass_Daily_LongFormat_MasterFile.csv** (long format): one row per participant and calendar day.
2. **ProPASS_WideFormat_MasterFile.csv** (wide format): one row per participant, with the variables of each valid day suffixed with the day number (by default the first 7 valid days, see [ProPASS daily validity criteria](ProPASS-daily-validity-criteria)), followed by their averages ([see below](#participant-averages-wide-format-table)).
3. **Actipass_Events_LongFormat_MasterFile.csv** (long format): one row per diary-defined interval (an "event") or per clock hour ([see below](#event-table-variables)).

Where the tables are and when they are made is explained in [Actipass project folder structure](Actipass-project-folder-structure#statistics-tables).

## How the variables are generated

The variables are generated **per segment**: a segment is a calendar day (daily tables), an event (events table) or a clock hour (**Hourly** table format, see [Table format](Desktop-App-Manual-Statistics#table-format)). Most variables are the same for all segment types; some exist only in the daily tables or only in the events table. This page therefore has these parts:

| Part | Variables | Daily long | Wide | Events / Hourly |
|---|---|:---:|:---:|:---:|
| [Subject variables](#subject-variables) | `SubjectID`, `QC_Status`, `Batch` | yes | yes | yes |
| [Subject variables](#subject-variables) | `Sensor_Errs`, `Calf_Errs` | yes | yes | no |
| [Participant summary variables](#participant-summary-variables-wide-format-table-only) | `NumDays`, `NumValidDays`, `NumWorkDays`, `NumLeisureDays` | no | yes | no |
| [Daily variables](#daily-variables-daily-tables-only) | `Date`, `Day`, `Weekend`, `DayType`, `DayStart`, `DayStop`, `Day_QC`, `Excluded`, the daily QC flags | yes | yes (suffixed `_1`, `_2`, ...) | no |
| [Event variables](#event-table-variables) | `EventStart`, `EventStop`, `Event`, `Comment` | no | no | yes |
| [Common variables](#common-variables-all-tables) | Duration, non-wear, time-in-bed and sleep, activity and posture times, intensity classes, steps, percentiles and bouts | yes | yes (suffixed, and `_Avg`) | yes |
| [Domain-specific variables](#domain-specific-variables-in-the-daily-tables) | the common variables repeated per stat domain within each day, as extra columns prefixed with the domain, for example `Work_Duration` | yes | yes | not needed: each row is one event, with the domain as the value of `Event` |
| [Trunk variables](#trunk-variables) | trunk inclination variables | yes | yes | yes (not **Hourly**) |

In the definitions below, a "day" can also be read as an event or an hour where the variable is common to all tables. Variables that exist only in some tables say so.

This page is based on the [variable definitions workbook of Actipass 1.50](https://github.com/Ergo-Tools/ActiPASS/raw/main/docs/Extra/ActiPASS_Variable-definitions_NewFormat_ActiPASS_Version_1.50.xlsx), updated to the current version. Variables that were **not in the 1.50 workbook**: `Sensor_Errs`, `Calf_Errs`, `TooMuchKneel`, `AngleCalfWalk`, `Kneel`, `TotalTransitions`, the `_Avg` variables of the wide-format table, the trunk variables and the events table variables.

All times are in minutes unless stated otherwise.

**Non-wear (NW) and the measurement.** All variables, including the non-wear times, describe the measurement **after NW trimming**: after the non-wear at the beginning and end of the recording was removed automatically, or by the diary start and stop (see [Auto trim](Desktop-App-Manual-Settings#auto-trim)). The raw accelerometer file can contain more non-wear than the tables show. Non-wear inside the trimmed measurement is counted in `NonWear`.

## Subject variables

| Variable | Definition | Comments |
|---|---|---|
| `SubjectID` | ID found using accelerometer filenames automatically or separate key file connecting IDs to accelerometer file names | All tables |
| `QC_Status` | Auto detected preliminary quality check (QC) flag. | QC flag is auto detected using predefined outlier criteria. Additionally technical errors can also generate QC flag. Possible values: "OK", "Check" or "NotOK". All tables |
| `Batch` | A string containing Actipass batch process date and time | example "2022-03-28 15.12.34". All tables |
| `Sensor_Errs` | "Yes" when the automatic calibration indicates a sensor problem | Sets the QC status to "Check". Daily tables only (not in the events table) |
| `Calf_Errs` | With the calf accelerometer only: "Yes" when there is an error with the calf data, for example no matching calf file | Sets the QC status to "NotOK". Daily tables only (not in the events table) |

## Participant summary variables (wide-format table only)

These variables are in **ProPASS_WideFormat_MasterFile.csv** only, not in the long-format daily table or the events table. `NumValidDays`, `NumWorkDays` and `NumLeisureDays` count the days selected for the wide-format table (by default at most 7), not all days of the recording.

| Variable | Definition | Comments |
|---|---|---|
| `NumDays` | Number of **calendar days** (not a duration) from the first to the last date of the measurement after NW trimming | The first and last day can be partial days. A recording of 7 days and 6 hours gives 8. |
| `NumValidDays` | Number of valid days used in the table (default valid day criteria is based on at least 20h of wear time) | At most the number of days set for the table (default 7), even if the recording has more valid days |
| `NumWorkDays` | Number of work days among the days used in the table. A work day is a day where some time of the day is in a "Work" stat domain. | Not available in ProPASS mode. Only available when a work/leisure diary is given and a Work [stat domain](#domain-specific-variables-in-the-daily-tables) is set |
| `NumLeisureDays` | Number of leisure days among the days used in the table. A leisure day is a day where some or whole part of the day is in a "Leisure" stat domain, but not in a "Work" or "Sick" one. | Not available in ProPASS mode. Only available when a work/leisure diary is given and a Leisure stat domain is set |

## Daily variables (daily tables only)

The following variables are derived daily. A day is a calendar day starting from 00:00:00 and ending with 23:59:59. The first and last day could be partial days (the measurement is trimmed, see above).

These variables are saved to two different tables named "Actipass_Daily_LongFormat_MasterFile.csv" and "ProPASS_WideFormat_MasterFile.csv".<br>In "ProPASS_WideFormat_MasterFile.csv":<br>Only days determined to be valid (see below) are listed.<br>Each variable is suffixed with day number. For example the suffix "_1" in "Date_1" indicates the day number 1.

| Variable | Definition | Comments |
|---|---|---|
| `Date` | The date in ISO format (yyyy-mm-dd) |  |
| `Day` | The day name in English |  |
| `Weekend` | A T/F flag whether the given day is Saturday or Sunday |  |
| `DayType` | Whether the day is a work day, a day off or a sick day. | Possible values "Work" (some time of the day in a Work stat domain), "Sick" (some time in a Sick stat domain, and no Work) and "DayOff" (some time in a Leisure stat domain, and no Work or Sick). Empty for other days, and when the stat domains are not set. See also the number of work and leisure days above. |
| `DayStart` | The start of the day in 24h format (HH:MM:SS). This is normally 00:00:00 for full days |  |
| `DayStop` | The end of the day in 24h format (HH:MM:SS). This is normally 23:59:59 for full days |  |
| `Day_QC` | The auto detected quality check flag for the day. possible values: "OK", "Check" or "NotOK" | ProPASS wide-format table ("ProPASS_WideFormat_MasterFile.csv") contains only days where this flag is "OK" |
| `Excluded` | Time excluded from analysis by the special diary event "X" | Daily tables only. Not in the events table: there a diary "X" interval is an event of its own (named "X"), and with **Hourly** excluded time is not removed. |
| `refPosInfo` | Automatic individual calibration angles (in degrees) for this day. Given as absolute inclination and forward backward inclination of thigh at the reference-position |  |
| `NotEnoughWear` | A flag indicating if the day has not enough wear time (20 hrs). | Should always be zero for the table "ProPASS_WideFormat_MasterFile.csv" |
| `NoWlk` | A flag indicating if the day has less than 30s of walking | When a day has not enough walking, it affects the individual calibration (reference-positions) and it can then lead to less accurate classifications |
| `TooMuchOther` | A flag indicating if more than 30 minutes of "other" exist in the day | Too much other itself is not necessarily a problem. Those times can be actual activities/scenarios which are not detected by Actipass. However if it is combined with no-walking or no standing then, an individual calibration error, an orientation error or other technical error could be the cause of this . |
| `TooMuchStair` | A flag indicating more than 120 minutes of stair-walking present in the day. | Too much stair walking most probably means walking/hiking in steep hills, confusion with bicycling (somewhat rare but possible) etc. |
| `NoSleepInt` | A sleep-interval (a mid-point of a sleep interval to be precise) is not found within the day. Only set when time-in-bed detection worked and a sleep algorithm is on (since 2026.12.4; before, days without time-in-bed or sleep detection were flagged too) | This is not necessarily a problem. this day will then have much higher sedentary times than the other days. Missing sleep could be due to other problems such as individual calibration or orientation issues |
| `NumPrimaryBDs` | Number of primary times-in-bed (mid points) found within the current day | The sleep algorithm is used only within these primary times-in-bed. See definition of sleep below. |
| `NumExtraBDs` | Number of possible extra times-in-bed found within the current day | Sleep algorithm is not used for extra times-in-bed. See definition of sleep below. |
| `TooMuchKneel` | With the calf accelerometer only: a flag indicating that the day has more kneeling than the **Too much kneel** limit | Empty (NaN) for participants without calf data. |
| `AngleCalfWalk` | With the calf accelerometer only: the mean calf inclination (degrees) during walking on this day | Empty (NaN) for participants without calf data. |

## Event table variables

**Actipass_Events_LongFormat_MasterFile.csv** has one row per event (diary-defined interval) or, with the **Hourly** table format, per clock hour. Each row has `SubjectID`, `QC_Status` and `Batch`, then the variables below, and then the [common variables](#common-variables-all-tables) (percentile and bout variables included). Events are not checked for validity like days: the table has no daily variables (`Day_QC`, `Excluded` and the QC flags), no `Sensor_Errs` or `Calf_Errs`. There are no domain-prefixed columns: an event is assigned directly to its domain (the value of `Event`, for example Work), so the common variables of an event row are already the variables of that domain. The `Duration` of a row is the length of the event or hour (after NW trimming).

| Variable | Definition | Comments |
|---|---|---|
| `EventStart` | Start of the event (date and time) | |
| `EventStop` | End of the event (date and time) | |
| `Event` | The event name from the diary (for example Work or Leisure); with **Hourly**, `Hour_HH` (for example `Hour_08`) | |
| `Comment` | The comment of the event in the diary | |

## Common variables (all tables)

The variables in the following sections are in every table, calculated for each day, event or hour. In the wide-format table they have the day suffix (for example `Sit_3`) and are averaged in the `_Avg` variables.

### Exclusions, non-wear and validity

Variables related to exclusions, non-wear and validity. All times are given in minutes. In the daily tables these variables satisfy the equations:<br>Duration = Excluded + NonWear + ValidDuration<br>and<br>NonWear = AwakeNW + SlpIntNW<br>In the events table (no `Excluded`) Duration = NonWear + ValidDuration.

| Variable | Definition | Comments |
|---|---|---|
| `Duration` | Total measured time of the day, event or hour (1440 minutes for full days), after NW trimming | See the note on non-wear above |
| `NonWear` | Time of auto or manually defined non-wear (NW) during the day, within the trimmed measurement | NW at the beginning or end of the recording that was trimmed is not counted |
| `AwakeNW` | The time of NW outside any periods flagged as sleep-intervals. | There could be more than one sleep-intervals happening for a given calendar day. It's important to highlight that this time is not a part of Awake variable below |
| `SlpIntNW` | The time of NW inside any periods flagged as sleep-intervals. | There could be more than one sleep-intervals happening for a given calendar day. It's important to highlight that this time is not a part of SleepInterval below |
| `ValidDuration` | The valid time which can be used for analysis for this day |  |

### Time-in-bed (`Bedtime`), sleep interval and awake time

Variables related to the time-in-bed (variable `Bedtime`), sleep-interval and awake time. All times are given in minutes. These variables satisfy the equation: ValidDuration = Awake + SleepInterval

Values that were not detected are empty (NaN), not 0 (since 2026.12.4): `Bedtime` when time-in-bed detection is off (setting "Time-in-bed algorithm") or failed; `SleepInterval`, `SlpIntNW`, `Sleep`, `SleepInBed`, `Awake` and `AwakeNW` also when the sleep algorithm is off (setting "Sleep Alg"); `LieStill` unless the sleep algorithm is "InOut-Bed". The same holds for `timeSlpInBD`, `timeLieStill`, `timeSI` and `timeBed` of the daily QC table, and `timeKneel` and `AngleCalfWalk` there are empty without calf data. Since 2026.12.5, `Lie` and `Sit` (and their bout variables such as `Lie_P50`) are empty when no lying algorithm ran (setting "Lying algorithm" `off`, or `trunk` without trunk data); `SitLie` is always given. The same holds for `timeLie` and `timeSit` of the daily QC table.

| Variable | Definition | Comments |
|---|---|---|
| `Awake` | The time within ValidDuration of this calendar day which is not flagged as belonging to a sleep-interval |  |
| `Bedtime` | The time within this calendar day which is flagged as time-in-bed (this variable is named `Bedtime`, but a time-in-bed is a period, not a moment) | A calendar day usually contains more than one (full or partial) times-in-bed. This variable is calculated by counting the number of epochs (1s) which are flagged as belonging to most probable times-in-bed which are identified by considering long continuous periods of lying-down (see "Lie" below) and also prolonged periods of sitting to a lesser extent. |
| `SleepInterval` | The time within ValidDuration of this calendar day which is flagged as belonging to a sleep-interval. | A sleep interval is theoretically defined as the time between the first sleep onset (see below for "Sleep") and the last awakening within each times-in-bed (see "Bedtime" above, the time-in-bed). Therefore, a calendar day usually contains more than one (full or partial) sleep-intervals. This variable is calculated by counting the number of epochs (1s) which are flagged as belonging to a sleep-interval. |
| `Sleep` | Total sleep time within ValidDuration of this calendar day | “Sleep” is identified in a process of two stages. First periods of times-in-bed are identified (see above). Then “Sleep” is defined as the total time of sleep detected within such periods of times-in-bed according to Actipass sleep algorithm<br>([Johansson et al. 2022](https://doi.org/10.1111/jsr.13725)) |
| `SleepInBed` | The total times of sleep within a time-in-bed. This is also the time of sleep inside sleep_intervals by definition of sleep-interval. | See definition of Sleep above |
| `LieStill` | The total time of possible sleep outside a time-in-bed (not available under ProPASS mode) | This is found using running Actipass sleep algorithm on bouts of lying (see "Lie" below) episodes outside times-in-bed. In Actipass versions prior to 1.50 this was called "SleepOutBed" |

### Activity and posture times

Activity/Posture times and cadence related variables. These variables are defined within "Awake". All times are given in minutes. These variables satisfy the equation: Awake = Lie + Sit + Stand + Move + Walk + Run + Stair + Cycle + Other (+ Kneel with the calf accelerometer)

**Which algorithm detects what.** The activity types are detected with the Acti4 algorithm ([Skotte et al. 2014](https://doi.org/10.1123/jpah.2011-0347)). The variables marked "Based on Acti4" below (`SitLie`, `Stand`, `Move`, `Walk`, `Run`, `Stair`, `Cycle`, `Other` and the variables made from them) are detected this way. Two parts do not come from Acti4:
- the distinction between sitting and lying (`Sit` and `Lie`) is made by a separate algorithm ([Hettiarachchi et al. 2021](https://doi.org/10.3390/s21030904)), which splits Acti4's combined posture `SitLie`;
- kneeling and squatting (`Kneel`, with the calf accelerometer) are detected by another method ([Hendriksen et al. 2020](https://doi.org/10.1080/00140139.2020.1734668)).

The full references are on the [Actipass References](Actipass-References) page.

| Variable | Definition | Comments |
|---|---|---|
| `Lie` | Time of lying. If LieStill is defined, time of 'Lie' also contains that time. | Not from Acti4: lying down is differentiated from sitting within the combined posture 'SitLie' (detected by Acti4) by the thigh-rotation based algorithm validated in [Hettiarachchi et al. 2021](https://doi.org/10.3390/s21030904) (see [Actipass References](Actipass-References) and the setting [Lying algorithm](Desktop-App-Manual-Settings#lying-algorithm)). Empty (NaN) when no lying algorithm ran (Lying algorithm `off`, or `trunk` without trunk data); with Lying algorithm `diary`, lying is the sitting in the diary bed periods. |
| `Sit` | Time of sitting | Not from Acti4: see 'Lie' above. Empty (NaN) when no lying algorithm ran; then use `SitLie`. |
| `SitLie` | Time of sitting or lying. If LieStill is defined, time of 'SitLie' also contains that time. | Based on Acti4 ([Skotte et al. 2014](https://doi.org/10.1123/jpah.2011-0347)). Acti4 detects sitting and lying together as one posture, 'SitLie'. The separate 'Sit' and 'Lie' above come from the lying algorithm, not from Acti4. 'SitLie' is always given. |
| `Stand` | Time of standing | Based on Acti4 |
| `Move` | The time of 'move'. 'Move' is defined as periods where person is in standing posture with certain movements above the threshold for standing posture (ex. intermittent steps), but no purposeful walking. | Based on Acti4 |
| `StandMove` | Time of standing or moving | Based on Acti4 |
| `Walk` | Time of walking | Based on Acti4 |
| `Walk_Slow` | Time of walking with a cadence lower than 100 | Based on Acti4. See [Cadence-algorithms-in-Actipass](Cadence-algorithms-in-Actipass) |
| `Walk_Fast` | Time of walking with a cadence equal or higher than 100 | Based on Acti4. See [Cadence-algorithms-in-Actipass](Cadence-algorithms-in-Actipass) |
| `Run` | Time of running | Based on Acti4 |
| `Stair` | Time of stair-walking (all stair walking like activities are counted. i.e. terrain walking etc.) | Based on Acti4 |
| `Cycle` | Time of cycling | Based on Acti4 |
| `Kneel` | Time of kneeling or squatting | With the calf accelerometer only. Empty (NaN) for participants without calf data (processed without the calf accelerometer, no calf file, or calf errors). Kneeling is in the intensity classes like "Other" (`MET_Kneel` 1.55, or the walking MET with a cadence). Not from Acti4: kneeling/squatting detection is based on the algorithm of [Hendriksen et al. 2020](https://doi.org/10.1080/00140139.2020.1734668) |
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
| `TotalTransitions` | Number of changes of activity type within the day (or domain, event or hour) | Also counts the changes to and from non-wear or excluded periods. |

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

Bouts related variables of activity/posture/intensity-classes. The intensity class "INT34" (moderate and vigorous physical activity, the bout variables most often used) is chosen as an example. These Variables could also be derived for following activity/postures as well as intensity classes.<br>Lie, Sit, SitLie, Stand, Move, StandMove, Walk, Run, Stair, Cycle, Upright, Other,INT1, INT2, INT2_Amb, INT3, INT4, INT34

Bout variables are made only when **Bouts** is `on` (default `off`), for the behaviours and intensity classes selected in **Bout variables** (default `SitLie`, `Upright`, `INT34`). In ProPASS mode the bout break is 20 s and the bout threshold 0 (off); in advanced mode both can be changed. The time variables (`..._bouts_TH`, `..._bouts_TL`) contain the actual time of the behaviour or intensity class in the bouts, not the bout length (which includes the short breaks). The bout length only decides which bout lengths a bout belongs to. See [How bout variables are derived by Actipass](How-bout-variables-are-derived-by-Actipass). Additional bout variables can be enabled in a configuration file, see [Adjusting algorithm parameters](Adjusting-algorithm-parameters,-and-options-which-are-not-exposed-via-GUI).

In the names below, replace `INT34` with the behaviour or intensity class.

| Variable | Definition | Comments |
|---|---|---|
| `INT34_1min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 1 min (breaks not included) |  |
| `INT34_2min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 2 min (breaks not included) |  |
| `INT34_3min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 3 min (breaks not included) |  |
| `INT34_4min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 4 min (breaks not included) |  |
| `INT34_5min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 5 min (breaks not included) |  |
| `INT34_10min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 10 min (breaks not included) |  |
| `INT34_30min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 30 min (breaks not included) |  |
| `INT34_60min_bouts_TH` | Time (min) of INT34 itself in INT34 bouts with a bout length of at least 60 min (breaks not included) |  |
| `INT34_1min_freq_H` | Number of INT34 bouts with a bout length of at least 1 min |  |
| `INT34_2min_freq_H` | Number of INT34 bouts with a bout length of at least 2 min |  |
| `INT34_3min_freq_H` | Number of INT34 bouts with a bout length of at least 3 min |  |
| `INT34_4min_freq_H` | Number of INT34 bouts with a bout length of at least 4 min |  |
| `INT34_5min_freq_H` | Number of INT34 bouts with a bout length of at least 5 min |  |
| `INT34_10min_freq_H` | Number of INT34 bouts with a bout length of at least 10 min |  |
| `INT34_30min_freq_H` | Number of INT34 bouts with a bout length of at least 30 min |  |
| `INT34_60min_freq_H` | Number of INT34 bouts with a bout length of at least 60 min |  |
| `INT34_1min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 1 min |  |
| `INT34_2min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 2 min |  |
| `INT34_3min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 3 min |  |
| `INT34_4min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 4 min |  |
| `INT34_5min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 5 min |  |
| `INT34_10min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 10 min |  |
| `INT34_30min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 30 min |  |
| `INT34_60min_bouts_TL` | Time (min) of INT34 itself in INT34 bouts or periods shorter than 60 min |  |
| `INT34_1min_freq_L` | Number of INT34 bouts or periods shorter than 1 min |  |
| `INT34_2min_freq_L` | Number of INT34 bouts or periods shorter than 2 min |  |
| `INT34_3min_freq_L` | Number of INT34 bouts or periods shorter than 3 min |  |
| `INT34_4min_freq_L` | Number of INT34 bouts or periods shorter than 4 min |  |
| `INT34_5min_freq_L` | Number of INT34 bouts or periods shorter than 5 min |  |
| `INT34_10min_freq_L` | Number of INT34 bouts or periods shorter than 10 min |  |
| `INT34_30min_freq_L` | Number of INT34 bouts or periods shorter than 30 min |  |
| `INT34_60min_freq_L` | Number of INT34 bouts or periods shorter than 60 min |  |

## Domain-specific variables in the daily tables

A day can be further sub-divided into domains such as 'Work' and 'Leisure' and the [common variables](#common-variables-all-tables) (from `Duration` on) can be generated for each such sub-domain within a calendar day. Such variables are prefixed with the domain (for example `Work_Duration` and `Work_Sit` in the long-format table, `Work_Sit_1` in the wide-format table, and `Work_Sit_Avg` in the averages). The `Duration` of a domain variable set is the time of the day in that domain, there is no `Excluded`, and the variables are empty (NaN) for days without any time in the domain.

This additional domain specific data is available only when the additional diary containing such data is included in Actipass processing, and also the relevant domain names are specified under "Stat Domains" options before stats generation. In the events table there are no such extra columns: each event (interval) is assigned directly to its domain, given by `Event`, and its row holds the variables of that domain. The domains also decide the `DayType` and the numbers of work and leisure days (see above).

## Participant averages (wide-format table)

At the end of each row of **ProPASS_WideFormat_MasterFile.csv**, every [common variable](#common-variables-all-tables) (from `Duration` on, including the domain variables) is repeated with the suffix `_Avg`: its mean over the valid days selected for the table (missing values left out). For example `Sit_Avg` is the mean daily sitting time. The daily variables (`Date` to `AngleCalfWalk` above, including `Excluded`) have no average.

## Trunk variables

With a trunk accelerometer and **Save trunk angle data** on, trunk inclination variables are added at the end of the daily and event tables: `RefPosStr`, `NW_Trnk`, `Valid_Trnk`, `VrefTrunkAP`, `VrefTrunkLat`, `IncTrunkNN`, `PctTrunkNN`, `ForwardIncTrunk…NN`, `IncTrunk…Max60` and `IncTrunkWalk`. They are defined in [Actipass trunk variables](Actipass-trunk-variables). They are empty for participants processed without the trunk accelerometer (or without **Save trunk angle data**), and cannot be made with the **Hourly** table format.
