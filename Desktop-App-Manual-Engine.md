# Engine

[← Actipass user manual](Desktop-App-User-Manual)

The analysis runs in a separate engine process, the **Actipass Engine**. It is the Actipass processing
code (the same code as in the classic GUI) compiled with MATLAB Compiler; it runs on the free MATLAB
Runtime R2024b, which the setup installs (see [Installation](Desktop-App-User-Manual#installation)). The app
talks to it over a local connection on your own computer (JSON-RPC on 127.0.0.1). Only file paths and
small results are exchanged; all outputs stay in the project folder.

Normally you do not need this page: the app starts the engine when it opens, and the top bar shows
**Engine ready** when the engine is connected. Use the page when the engine does not start, or to
restart it.

The engine does one job at a time (a batch, a statistics run or a tool). While a job runs, the top bar
shows **Engine busy**.

> 
<img width="811" height="611" alt="image" src="https://github.com/user-attachments/assets/2081a9b2-718c-41a5-90a2-c6aa0d79d530" />

 **Engine:** the Engine page with a connected compiled engine

## Connection

The **Connection** card shows the state of the engine:

| Field | Meaning |
|---|---|
| **App** | The version of the Actipass app (with **(development build)** for development versions). |
| **State** | **stopped**, **waiting** (started, not connected yet), **connected**, **disconnected** (the connection was lost) or **failed** (the engine could not be started or stopped before it connected). |
| **Program** | The program the app started: the engine program or MATLAB. |
| **Port** | The local port the app listens on for the engine. |
| **Engine** | The engine type and version, **(compiled)** for the installed engine, and its process ID (pid). |
| **MATLAB** | The MATLAB or MATLAB Runtime version the engine runs on. |
| **ActipassV2** | Where the engine found the Actipass code; **(compiled in)** for the installed engine. |
| **Error** | The last error, if any. |

If the engine version differs from the app version, a red message says so: **The engine is version …,
this app is …. Install the engine that came with this app (run its installer again: Actipass folder,
engine\Actipass_Engine_Installer.exe).** A pre-release suffix of the app version (such as `-alpha`) is
ignored in this comparison.

Buttons:

- **Start** (or **Restart** when the engine runs): starts the engine with the **Start options** below.
  A restart stops a running engine first.
- **Stop**: stops the engine. A running job is ended.
  <!-- TODO check: what happens to a running batch when the engine is stopped (partial batch folder?) -->
- **Ping**: checks that the engine answers; the log shows the response time and whether the engine is busy.

The app checks the connection every 10 seconds. An engine that hears nothing from the app for 60 seconds
stops by itself, so no engine is left running when the app is closed.

## Start options

How the app starts the engine. Changes apply at the next start (**Start** or **Restart**, or the next
time you open the app).

- **Automatic** (default): the installed engine in released versions (development builds start MATLAB).
- **Installed engine (compiled, MATLAB Runtime)**: the engine installed by the Actipass Engine setup,
  `C:\Program Files\Ergo-Tools\Actipass Engine\application\actipass_engine.exe`, or the program in
  **Engine program**.
- **Start MATLAB automatically (`matlab -batch`)**: starts the engine in a MATLAB installation (needs
  MATLAB with a licence and the Actipass source code; for developers).
- **Attach to a MATLAB I start myself (debugging)**: the app only waits for an engine; you start it in
  your own MATLAB with the [attach command](#attach-command). For developers.

Fields:

- **Engine program**: the engine program to use instead of the installed one. Empty (default) uses the
  installed engine, shown as the placeholder text, or **not installed**. **Choose...** selects the
  program file (`actipass_engine.exe`).
- **MATLAB executable**: the MATLAB program for **Start MATLAB automatically** (default `matlab`, found on
  the system path).
- **Start the engine when the app opens** (on by default): when off, start the engine yourself with
  **Start**.

If the installed engine is used but not found, the card says **The compiled engine is not installed.
Run the Actipass engine installer, or choose actipass_engine.exe.**

## Attach command

Shown only with **Attach to a MATLAB I start myself (debugging)**, after **Start**. Run the command in the
MATLAB command window; **Copy** copies it to the clipboard. The command contains the port and a one-time
token for this start. It can be run again after the engine stopped, until the app restarts the engine.

This mode is meant for developers: you can set breakpoints in the Actipass code while the app drives it.

## Troubleshooting

Messages of the engine (start, connection, warnings and errors) appear in the
[log strip](Desktop-App-User-Manual#log). Open it first when something goes wrong.

**The engine takes long to start.** Loading the MATLAB Runtime takes some time, especially the first time
after installation or a restart of the computer. Please be patient and avoid starting Actipass several
times. The top bar shows **Engine starting…** until the engine is connected.

**The compiled engine is not installed / Compiled engine not found.** The Actipass Engine setup did not
run or did not finish. Run `engine\Actipass_Engine_Installer.exe` in the Actipass installation folder
(by default `C:\Program Files\Ergo-Tools\Actipass\engine\Actipass_Engine_Installer.exe`). After its splash
screen it can take several minutes before its window appears. Then click **Start**.

**The engine is version …, this app is ….** The installed engine belongs to another Actipass version. Run
the engine installer that came with this app (see above). Both versions must be the same, because the
app and the engine are released together.

**Engine failed: … exited (…) before the engine connected.** The engine program stopped right after the
start. Check the log for its output. Make sure the MATLAB Runtime R2024b was installed by the engine
setup; if in doubt, run the engine setup again.
<!-- TODO check: typical causes of an early exit of the compiled engine -->

**Engine disconnected.** The connection was lost, for example because the engine crashed. Click
**Restart**. A job that was running is lost; run it again. For crashes during a batch, a statistics run
or a tool, a crash log may be written to the **crashLogs** folder of the project.

**The window was reloaded while a job runs.** The app notices that the engine is still busy, keeps the
pages locked and says so in the log; when the job has finished the pages are unlocked.

For questions and bug reports, see [Actipass FAQ and troubleshooting](ActiPASS-FAQ-and-troubleshooting)
and [Actipass discussions](https://github.com/Ergo-Tools/ActiPASS/discussions) (section **Report a bug**:
be concise and specific, attach the log and crash logs, and remove sensitive information).

### Test: demo batch

The **Test: demo batch** card runs a fake batch in the engine to check progress, log messages and cancel.
It does not read or write any data.

- **Files**, **Steps per file**, **Seconds per step**: the size and speed of the fake batch (defaults 5,
  10 and 0.2 s).
- **Run** starts it (engine connected, no other job); **Cancel** stops it. The card shows the progress and
  the final status.

## See also

[Engine and protocol](Desktop-App-Engine-and-protocol): what the engine is, how the app talks to it, and how to use the engine directly.
