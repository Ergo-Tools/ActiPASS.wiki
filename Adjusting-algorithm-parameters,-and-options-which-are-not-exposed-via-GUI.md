### Changing ActiPASS algorithm parameters and options

By default ActiPASS does not expose it's algorithm parameters and some extra options via the GUI. However a special parameters/options file **"AktDetect_UI.conf"** in json format can be used to change these. If the parameters/options file **"AktDetect_UI.conf"** exists at the location **"%USERPROFILE%\AppData\Roaming\ActiPASS"**, it will be loaded. Therefore first step of changing algorithm parameters or non-GUI-exposed options is to use download the example config file from https://github.com/Ergo-Tools/ActiPASS/blob/main/conf/AktDetect_UI.conf and do the necessary changes. However **if algorithm parameters are changed, output of ActiPASS cannot be considered validated**. So, this option should be used as an explorative approach or to change certain options which are not exposed by ActiPASS.

See an example use of this feature at the discussion topic [Adding additional cadence cut-offs to use ActiPASS results for children](https://github.com/Ergo-Tools/ActiPASS/discussions/114)



