# Actipass Engine and protocol

[← Actipass user manual](Desktop-App-User-Manual)

This page explains what the Actipass Engine is, how the desktop app works with it, and how you can use
the engine directly from your own scripts, without the desktop app. Most users only need the first
sections. The last section is for advanced users who write code.

## What the engine is

The Actipass desktop app has two parts:

- **Actipass**, the window you work in.
- **Actipass Engine**, a separate program that does all the analysis: reading accelerometer files,
  processing batches, statistics and tools.

The engine is the Actipass processing code (the same code as in the classic Actipass GUI), compiled
with MATLAB Compiler. The desktop app installs it here:

`C:\Program Files\Ergo-Tools\Actipass Engine\application\actipass_engine.exe`

The engine runs on the free **MATLAB Runtime R2026b**, which the engine setup installs. You do **not**
need MATLAB or a MATLAB licence. You see the engine as its own program, **Actipass Engine**, in the
Windows list of installed apps.

The two parts have different licences:

- The **desktop app** is open source under the GPL (GNU General Public License, version 3 or later).
- The **engine** is distributed under the Actipass End-User License Agreement (see
  [License agreement](License-agreement)). It uses the same Actipass licence as the classic GUI.

The app never contains engine code. It only talks to the engine over a documented protocol (see
[Using the engine without the desktop app](#using-the-engine-without-the-desktop-app)).

## How the app starts and connects to the engine

When you open Actipass, this happens:

1. The app opens a local port on your own computer (`127.0.0.1`, a random free port). Nothing outside
   your computer can connect to it.
2. The app makes a one-time token: a random secret for this start only.
3. The app starts the engine with the port and the token:
   `actipass_engine.exe <port> <token>`.
4. The engine loads the MATLAB Runtime. This can take some time, especially the first time.
5. The engine connects to the port and sends a hello message with the token and its version. The app
   checks the token and drops any connection with a wrong token.
6. The top bar shows **Engine ready**.

After that, the app sends requests (for example "open this project" or "run this batch") and the
engine answers. While a job runs, the engine sends progress and log messages, which you see as the
progress bar and in the log strip.

Only file paths, settings and small results go over the connection. All output files are written to
the project folder, and the app reads them from there.

The engine does one job at a time. While a batch, a statistics run or a tool runs, the top bar shows
**Engine busy**, and the engine refuses other requests until the job is done. It still answers a
cancel.

The app checks the connection every 10 seconds. An engine that hears nothing from the app for 60
seconds stops by itself. So no engine is left running when you close the app.

> 
<img width="356" alt="image" src="https://github.com/user-attachments/assets/1ab2af8a-ec74-478d-affe-a7571bc33ef8" />
<img width="608" alt="image" src="https://github.com/user-attachments/assets/d7820156-3d19-4c94-b048-3cf695e64748" />

 **Engine connection:** the top bar with **Engine ready**, and the log strip with the engine's start messages

## The Engine page

The **Engine** page of the app shows the state of the connection and lets you start, stop or restart
the engine. You can also choose how the engine is started:

<img width="697" alt="image" src="https://github.com/user-attachments/assets/3ee3f3a9-7307-43fd-a726-5193bd82b23d" />


- **Automatic** (default): the installed engine.
- **Installed engine (compiled, MATLAB Runtime)**: the installed engine, or another
  `actipass_engine.exe` that you choose in **Engine program**.
- **Start MATLAB automatically** and **Attach to a MATLAB I start myself**: run the engine in a full
  MATLAB installation. These are for developers.

See [Engine](Desktop-App-Manual-Engine) for every field and button of the page, and for
troubleshooting.

## Using the engine without the desktop app

You can drive the engine from your own program, for example to process many projects from a script,
or to build your own user interface. You need:

- The installed engine (install the desktop app, or run its engine installer).
- A program that can open a TCP port and read and write lines of text, for example in Node.js,
  Python, R or MATLAB.

Your program plays the role of the desktop app. It opens a port on `127.0.0.1`, makes a one-time
token and starts `actipass_engine.exe <port> <token>`. The engine connects to that port and introduces
itself with the token, as described above. From then on, your program and the engine exchange
messages in the **JSON-RPC 2.0** format, one message per line.

A typical session looks like this:

1. Your program starts the engine and waits until it connects.
2. It asks the engine to scan the accelerometer files, to see the device type and the subject IDs.
3. It changes the project's settings, if needed.
4. It runs a batch, and then the statistics. While each job runs, the engine sends progress and log
   messages, which your program can show.
5. It tells the engine to stop.

While the engine runs, your program must check the connection every 10 seconds, as the app does;
otherwise the engine stops after 60 seconds. Start the engine once and send many requests, because
starting it takes time.

The engine works the same way as in the app:

- A batch uses the settings of the project. A new project starts with your last used settings.
- Questions that the app asks in dialogs (for example the diary file, the calibration file, or the
  sensor location of SENS and Movisens files) are given with the request.
- It uses your Actipass licence. In evaluation mode (no valid licence), a batch takes at most 10 files
  and statistics are not available.
- Output files are written to the project folder, as with the app.

The **protocol reference** describes every message, method, parameter, result and error code, and has
a complete example client in Node.js:
[Actipass engine protocol](https://github.com/Ergo-Tools/ActiPASS/blob/main/desktop/protocol/README.md).

## Related pages

- [Actipass user manual](Desktop-App-User-Manual)
- [Engine](Desktop-App-Manual-Engine): the Engine page of the app, and troubleshooting
- [Actipass project folder structure](Actipass-project-folder-structure)
- [License agreement](License-agreement)
