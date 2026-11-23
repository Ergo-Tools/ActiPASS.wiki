## How physical activity (PA), sedentary behaviour (SB), or intensity-class (SED, LPA, MVPA, VPA, etc.) bouts are derived by Actipass

A "bout" refers to a period of time during which a specific behaviour is performed. Bouts can either be defined based on specific behaviours (such as bouts of sitting, standing, walking, etc.) or based on periods of different intensity classes, such as bouts of sedentary time (SED), low-intensity physical behaviour (LPA), moderate-to-vigorous physical behaviour (MVPA), etc.

Actipass has an epoch length of 1 second. This means that Actipass produces a behaviour class every second (however, the effective epoch length for activities/behaviours varies between around 2 seconds up to 20 seconds depending on the activity/behaviour). A consequence of this high time resolution is that within a specific behaviour (as perceived by us: for example, a 20-minute walking period) many intermittent short breaks (for example, standing or running) can exist in the Actipass output. Still, we perceive the walking period as a continuous bout.

In the default ProPASS mode of Actipass, a bout is defined by:

a) **the bout length** (bouts are defined that are longer than 1, 2, 3, 4, 5, 10, and 30 minutes)

b) **a maximum duration** of other behaviours permitted before breaking the bout (default: 20 seconds; intermittent breaks of $\le 20\text{ seconds}$ are tolerated and do not break the bout, whereas any continuous non-target behaviour $> 20\text{ seconds}$ breaks the bout)

Thus, a bout of a particular behaviour or intensity class in Actipass is derived by considering a **minimum continuous duration while allowing small intermittent breaks**.

**Example:**

![Figure 1: Deriving a Bout with Intermittent Breaks in Actipass](images/bout_derivation_example.png)

- The 40 s and 32 s non-walk periods at the beginning and end define the start and stop of the bout because they are longer than 20 s; the other non-walk periods do not break the bout as they are shorter than or equal to 20 s.
- Actipass derives cumulative bout variables ($\ge 1$, $\ge 2$, $\ge 3\text{ minutes}$, etc.). Therefore, this 227-second episode (3 min 47 s) is included in the 1-, 2-, and 3-minute bouts, but excluded from 4-minute bouts because 227 seconds is less than 4 minutes (240 s).

**To be aware of:**

1. **Any non-target activity will break a behaviour-specific bout:** For a walking bout, any non-walking activity will break the bout. This means that not only activities with a lower intensity than walking (e.g. standing), but also activities with a higher intensity than walking (such as running), will break a walking bout. *(Note: For intensity-class bouts, such as MVPA, transitions between different activities within the same intensity class—like walking and running—do not break the bout).*
2. **Accumulation of intermittent breaks:** In extreme cases, a large number of intermittent breaks may occur within a bout period. In such cases, the actual time spent in the activity is considerably shorter than the total bout duration, and we might not perceive that time period as a genuine bout.

**An example:** We want to find walking bouts that are longer than 5 minutes (300 seconds). Suppose one particular bout is 309 seconds long, but the actual walking time within that bout is only 200 seconds (because the person has been walking and stopping repeatedly; see Figure 2 below). This situation is perhaps not generally perceived as a walking bout longer than 5 minutes.

![Figure 2: Walking Bout with Frequent Breaks and Bout Threshold in Actipass (Advanced Mode)](images/bout_threshold_example.png)

One solution to this is to add an additional criterion called a **bout-threshold** (or **bout threshold**). This is available as an option in the **advanced mode** in Actipass, but **not in the default ProPASS mode**.

A bout-threshold is the actual time of a particular behaviour/intensity-class expressed as a percentage of the length of the particular bout concerned. In the example above, the 309-second walking bout contains 200 seconds of actual walking; therefore, the **bout-threshold** is 200 / 309 = 64.7% (~65%). If the Actipass bout threshold is enabled (and set to the default of 80%), the entire 309-second bout above will be ignored/discarded.
