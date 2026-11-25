## How physical activity (PA), sedentary behaviour (SB), or intensity-class (SED, LPA, MVPA, VPA, etc.) bouts are derived by Actipass

A "bout" is a period of time during which a specific behaviour is performed. Bouts can be defined for specific behaviours (such as bouts of sitting, standing or walking) or for intensity classes, such as bouts of sedentary time (SED), light physical activity (LPA) or moderate-to-vigorous physical activity (MVPA).

Actipass has an epoch length of 1 second: it gives a behaviour class for every second (the effective epoch length of the behaviours varies from about 2 s up to 20 s depending on the behaviour). Because of this high time resolution, a period that we see as one behaviour (for example 20 minutes of walking) often contains many short breaks (for example a few seconds of standing or running) in the Actipass output. We still see the walking period as one continuous bout.

### How a bout is found

With the default settings (always the case in ProPASS mode), a bout is defined by:

a) **the bout length**: Actipass finds bouts of at least 1, 2, 3, 4, 5, 10, 30 and 60 minutes.

b) **the maximum break** of other behaviours allowed within a bout (the **bout break**, default 20 seconds): breaks of 20 s or less do not end the bout, a continuous break of more than 20 s does. For the 1-min bouts the break is at most 30 s (half the bout length), whatever the bout-break setting.

So a bout of a behaviour or intensity class is a **minimum duration that allows short breaks**. The **bout length** is the time from the start to the end of the bout, breaks included. Only the bout length decides which bout lengths (1 min, 2 min, ...) the bout belongs to: a bout can be longer than N minutes while the time of the behaviour in it is shorter than N minutes.

### What the bout variables contain

> **Important:** the time variables of bouts (`..._bouts_TH`, `..._bouts_TL`) contain the **actual time of the behaviour or intensity class** in those bouts, not the bout length. The short breaks inside a bout are not counted. For example, a 227 s walking bout with 32 s of short breaks is a bout of more than 3 minutes, but it adds 195 s (3.25 min) of walking to the walking bout variables, not 227 s.

For each selected behaviour or intensity class (for example `SitLie`) and each bout length N (1, 2, 3, 4, 5, 10, 30 and 60 min), Actipass gives:

| Variable | Meaning |
|---|---|
| `SitLie_Nmin_bouts_TH` | Time (minutes) of the behaviour itself in bouts with a bout length of at least N min |
| `SitLie_Nmin_freq_H` | Number of bouts with a bout length of at least N min |
| `SitLie_Nmin_bouts_TL` | Time (minutes) of the behaviour itself in bouts (or single periods) shorter than N min |
| `SitLie_Nmin_freq_L` | Number of bouts (or single periods) shorter than N min |

The bout lengths are cumulative: a bout of at least 5 min is also counted in the 1, 2, 3 and 4 min variables. For each bout length, `..._bouts_TH` plus `..._bouts_TL` is the total time of the behaviour.

Bout variables are made only when **Bouts** is `on` (default `off`), for the behaviours and intensity classes selected in **Bout variables** (default `SitLie`, `Upright`, `INT34`). See [Bouts](Desktop-App-Manual-Settings#bouts) in the settings. For the definitions of all variables, see [Actipass variable definitions](Actipass-variable-definitions).

### Example

![Figure 1: A walking bout with short breaks](images/bout_derivation_example.png)

- The 40 s break before the bout and the 32 s break after it are longer than 20 s, so they mark the start and the end of the bout. The short breaks inside it (10 s, 9 s, 3 s and 10 s) are 20 s or less and do not end it.
- The bout length is 227 s (3 min 47 s). The bout is therefore counted in the 1, 2 and 3 min bouts, but not in the 4 min bouts and longer, because 227 s is less than 240 s (4 min).
- What is added to `Walk_1min_bouts_TH`, `Walk_2min_bouts_TH` and `Walk_3min_bouts_TH` is the walking time in the bout: 195 s (3.25 min). Whether it is a 3 min bout depends on its length (227 s), not on its walking time: with more or longer short breaks, for example only 170 s of walking in the same 227 s, it would still be a 3 min bout, and `Walk_3min_bouts_TH` would get 170 s. The 195 s are added to `Walk_4min_bouts_TL` and the longer `..._bouts_TL` variables.
- The 20 s of walking before and after the bout are single short walking periods: they are counted in `Walk_1min_bouts_TL` (and the longer `..._bouts_TL` variables).

### Things to be aware of

1. **Any other behaviour is a break in a behaviour bout.** In a walking bout, any non-walking activity is a break. This means that not only activities of lower intensity than walking (for example standing), but also activities of higher intensity (such as running) are breaks in a walking bout. In intensity-class bouts, such as MVPA (`INT34`), changes between activities of the same intensity class (for example walking and running) are not breaks.
2. **Many short breaks in one bout.** In extreme cases a bout can contain many short breaks. The actual time of the behaviour is then much shorter than the bout length, and we might not see the period as a real bout. The bout is still counted in every bout length its length reaches, with only the actual time of the behaviour in the time variables.

**An example:** we want walking bouts of at least 5 minutes (300 s). One bout is 309 s long, but the person walked only 200 s of it (they walked and stopped repeatedly; see Figure 2). This is perhaps not generally seen as a walking bout of more than 5 minutes. With the default settings, it is counted as a 5 min bout and adds 200 s (3.33 min) to `Walk_5min_bouts_TH`.

![Figure 2: A fragmented walking bout and the bout threshold](images/bout_threshold_example.png)

### Bout threshold (advanced mode)

One solution is an extra criterion, the **bout threshold**. It is available in the **advanced mode** of Actipass, but **not in ProPASS mode**, and it is off (0) by default.

The bout threshold is the minimum share of the bout length that must be spent in the behaviour or intensity class itself. In the example above, the 309 s bout contains 200 s of walking: 200 / 309 = 64.7%. With a bout threshold of 0.8 (80%), this period is not a 5-minute walking bout, and its walking time is counted in the `..._bouts_TL` variables of the 5 min bouts instead. With a bout threshold, Actipass finds bouts with a different (slower) method, which checks the share of the behaviour while it extends each bout.
