Actipass generates trunk variables, based on those of [Acti4](https://github.com/motus-nfa/Acti4), from a trunk (back
or chest) accelerometer worn together with the thigh accelerometer. They are generated with the statistics when the
trunk accelerometer is on and **Save trunk angle data** is on (desktop app: [Settings > Trunk
processing](Desktop-App-Manual-Settings#trunk-processing)). They are added at the end of the daily and event tables,
for each day or event. Trunk variables cannot be made with the `Hourly` table format.

Times are in minutes, angles in degrees (°). `NN` stands for the inclination limits 20, 30, 60 and 90°: for example
`IncTrunkNN` means the four variables `IncTrunk20`, `IncTrunk30`, `IncTrunk60` and `IncTrunk90`.

> The names differ from the Acti4 names: Actipass writes `ForwardIncTrunk…` (Acti4 `ForwIncTrunk…`), the longest
> periods as `IncTrunk…Max60`, and the time without trunk data as `NW_Trnk` (Acti4 `TrunkOff`), in minutes instead of
> hours.

## Reference angles

| Variable | Description |
|---|---|
| `RefPosStr` | How the reference positions of the thigh and the trunk (and calf) were found for this day, as text. |
| `VrefTrunkAP` | Anterior/posterior reference angle (°) of the trunk accelerometer: the angle between the trunk axis and the x-axis of the accelerometer. It is the median of all recorded reference angles. If no reference positions were recorded during the measurement, a reference angle is estimated from the periods with walking in each analysis interval (the mean anterior/posterior angle of the trunk during walking has been found to be about 6°); the individual reference angles are then used (no median). |
| `VrefTrunkLat` | Lateral reference angle (°) of the trunk accelerometer: the lateral offset of the accelerometer's x-axis, which should be close to zero for a correctly positioned accelerometer. |

## Data coverage

| Variable | Description |
|---|---|
| `NW_Trnk` | Time (min) without valid trunk data. If it is an essential part of the time, the trunk inclination data may not be representative of the actual period. |
| `Valid_Trnk` | Time (min) with valid trunk data. |

## Trunk inclination

| Variable | Description |
|---|---|
| `IncTrunkNN` | Time (min) with a trunk inclination of at least 20/30/60/90°, in any direction and any activity. |
| `PctTrunkNN` | The same time as a percentage of the time with valid trunk data. |

## Forward trunk inclination

These variables give the time in which the trunk is inclined forward (the forward component of the trunk angle is
positive) by at least 20, 30, 60 and 90°, outside lying and non-wear. Note that this is not the same as flexion, which
is the forward angle between the pelvis and the trunk: the inclination of the trunk in a forward position generally
results from combined flexion and lateral flexion.

The `Max60` variables give the longest period with forward trunk inclination above 60°. The trunk inclination is
median filtered with a 5 s window, so 1 or 2 seconds with an inclination below 60° do not end a period.

| Variable | Description |
|---|---|
| `ForwardIncTrunkNN` | Time (min) with forward trunk inclination of at least 20/30/60/90°. |
| `IncTrunkMax60` | Longest period (min) with forward trunk inclination above 60°. |
| `ForwardIncTrunkSitNN` | Time (min) with forward trunk inclination of at least 20/30/60/90° while sitting. |
| `IncTrunkSitMax60` | Longest period (min) with forward trunk inclination above 60° while sitting. |
| `ForwardIncTrunkStandMoveNN` | Time (min) with forward trunk inclination of at least 20/30/60/90° while standing still or moving. |
| `IncTrunkStandMoveMax60` | Longest period (min) with forward trunk inclination above 60° while standing still or moving. |
| `ForwardIncTrunkUprightNN` | Time (min) with forward trunk inclination of at least 20/30/60/90° while upright: standing still, moving, walking, running or walking stairs. |
| `IncTrunkUprightMax60` | Longest period (min) with forward trunk inclination above 60° while upright: standing still, moving, walking, running or walking stairs. |

## Quality

| Variable | Description |
|---|---|
| `IncTrunkWalk` | Median trunk inclination (°) during walking. It can be used to assess the quality of the trunk inclination data: large differences between days could indicate an incorrectly positioned trunk accelerometer. Not calculated when the total walking time of the period is 1 minute or less. |

See also [Actipass variable definitions](Actipass-variable-definitions).
