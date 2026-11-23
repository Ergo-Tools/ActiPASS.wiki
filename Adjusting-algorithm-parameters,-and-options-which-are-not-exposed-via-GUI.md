
### Changing Actipass algorithm parameters and options


**`Note: Actipass desktop version expose all algorithm parameters and this is not needed`**

By default Actipass does not expose it's algorithm parameters and some extra options via the GUI. However a special parameters/options file **"AktDetect_UI.conf"** in json format can be used to change these. If the parameters/options file **"AktDetect_UI.conf"** exists at the location **"%USERPROFILE%\AppData\Roaming\Actipass"**, it will be loaded. Therefore first step of changing algorithm parameters or non-GUI-exposed options is to:

1. download the example config file from https://github.com/Ergo-Tools/ActiPASS/blob/main/conf/AktDetect_UI.conf
2. Do the necessary changes using text editor such as Notepad++, VSCode or Notepad.
3. Save it in the folder **"%USERPROFILE%\AppData\Roaming\Actipass"** (Ex. `C:\Users\XXXXX\AppData\Roaming\Actipass`)

However **if algorithm parameters are changed, output of Actipass cannot be considered validated**. So, this option should be used as an explorative approach or to change certain options which are not exposed by Actipass.

See an example use of this feature at the discussion topic [Adding additional cadence cut-offs to use Actipass results for children](https://github.com/Ergo-Tools/ActiPASS/discussions/114)

### Default **"AktDetect_UI.conf"** content
<img width="710" height="830" alt="image" src="https://github.com/user-attachments/assets/33738822-ba5c-4eb8-b0c0-93083390e84b" />

### Remarks

1. The variables included in "VarsBout" is applied to both bout and percentile variables (see [variable definitions](https://github.com/Ergo-Tools/ActiPASS/wiki/ActiPASS-variables-and-other-quality-check-files))
2. The options like "Bout_cycle", "Bout_move" are **not** related to Actipass generated **bouts**, and they are **internal** filtering parameters of the **Acti4** algorithm. Changing those could drastically change Actipass output. 


