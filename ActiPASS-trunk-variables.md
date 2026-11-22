Actipass generates the same trunk variables as [Acti4](https://github.com/motus-nfa/Acti4), from a trunk (back or
chest) accelerometer worn together with the thigh accelerometer. They are generated with the statistics when the trunk
accelerometer is on and **Save trunk angle data** is on (desktop app: [Settings > Trunk
processing](Desktop-App-Manual-Settings#trunk-processing)). Trunk variables cannot be made with the `Hourly` table
format.

Times are in hours (h), angles in degrees (°). `NN` stands for the inclination limits 20, 30, 60 and 90°: for example
`ForwIncTrunkNN` means the four variables `ForwIncTrunk20`, `ForwIncTrunk30`, `ForwIncTrunk60` and `ForwIncTrunk90`.

## Reference angles

| Variable | Description |
|---|---|
| `VrefTrunkAP` | Anterior/posterior reference angle (°) of the trunk accelerometer: the angle between the trunk axis and the x-axis of the accelerometer. It is the median of all recorded reference angles. If no reference positions were recorded during the measurement, a reference angle is estimated from the periods with walking in each analysis interval (the mean anterior/posterior angle of the trunk during walking has been found to be about 6°); the individual reference angles are then used (no median). |
| `VrefTrunkLat` | Lateral reference angle (°) of the trunk accelerometer: the lateral offset of the accelerometer's x-axis, which should be close to zero for a correctly positioned accelerometer. |

## Data coverage

| Variable | Description |
|---|---|
| `TrunkOff` | Length of periods (h) without valid trunk data. If `TrunkOff` is an essential part of the time, the trunk inclination data may not be representative of the actual period. |

## Forward trunk inclination

These variables give the time in which the inclination of the trunk in the forward plane is above 20, 30, 60 and 90°.
Note that this is not the same as flexion, which is the forward angle between the pelvis and the trunk: the
inclination of the trunk in a forward position generally results from combined flexion and lateral flexion.

The `Max60` variables give the longest period with forward trunk inclination above 60°. The trunk inclination is
median filtered with a 5 s window (dT = 3 s), so 1 or 2 seconds with an inclination below 60° do not end a period.

| Variable | Description |
|---|---|
| `ForwIncTrunkNN` | Time (h) with forward trunk inclination above 20/30/60/90°. |
| `ForwIncTrunkMax60` | Longest period (h) with forward trunk inclination above 60°. |
| `ForwIncTrunkSitNN` | Time (h) with forward trunk inclination above 20/30/60/90° while sitting. |
| `ForwIncTrunkSitMax60` | Longest period (h) with forward trunk inclination above 60° while sitting. |
| `ForwIncTrunkStandMoveNN` | Time (h) with forward trunk inclination above 20/30/60/90° while standing still or moving. |
| `ForwIncTrunkStandMoveMax60` | Longest period (h) with forward trunk inclination above 60° while standing still or moving. |
| `ForwIncTrunkUprightNN` | Time (h) with forward trunk inclination above 20/30/60/90° while upright: standing still, moving, walking, running or walking stairs. |
| `ForwIncTrunkUprightMax60` | Longest period (h) with forward trunk inclination above 60° while upright: standing still, moving, walking, running or walking stairs. |

## Quality

| Variable | Description |
|---|---|
| `IncTrunkWalk` | Median trunk inclination (°) during walking. It can be used to assess the quality of the trunk inclination data: large differences between days could indicate an incorrectly positioned trunk accelerometer. Not calculated when the total walking time of the period is less than 1 minute. |

See also [ActiPASS variables and other quality check files](ActiPASS-variables-and-other-quality-check-files).
