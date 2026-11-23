# Actipass Engine and protocol

[← Actipass user manual](Desktop-App-User-Manual)

This page explains what the Actipass Engine is, how the desktop app works with it, and how you can use
the engine directly from your own scripts, without the desktop app. Most users only need the first
sections. The last sections are for advanced users who write code.

## What the engine is

The Actipass desktop app has two parts:

- **Actipass**, the window you work in.
- **Actipass Engine**, a separate program that does all the analysis: reading accelerometer files,
  processing batches, statistics and tools.

The engine is the Actipass processing code (the same code as in the classic Actipass GUI), compiled
with MATLAB Compiler. The desktop app installs it here:

`C:\Program Files\Ergo-Tools\Actipass Engine\application\actipass_engine.exe`

The engine runs on the free **MATLAB Runtime R2024b**, which the engine setup installs. You do **not**
need MATLAB or a MATLAB licence. You see the engine as its own program, **Actipass Engine**, in the
Windows list of installed apps.

The two parts have different licences:

- The **desktop app** is open source under the GPL (GNU General Public License, version 3 or later).
- The **engine** is distributed under the Actipass End-User License Agreement (see
  [License agreement](License-agreement)). It uses the same Actipass licence as the classic GUI.

The app never contains engine code. It only talks to the engine over a documented protocol, described
below.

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
<img width="356" height="71" alt="image" src="https://github.com/user-attachments/assets/1ab2af8a-ec74-478d-affe-a7571bc33ef8" />
<img width="608" height="65" alt="image" src="https://github.com/user-attachments/assets/d7820156-3d19-4c94-b048-3cf695e64748" />

 **Engine connection:** the top bar with **Engine ready**, and the log strip with the engine's start messages

## The Engine page

The **Engine** page of the app shows the state of the connection and lets you start, stop or restart
the engine. You can also choose how the engine is started:

<img width="697" height="289" alt="image" src="https://github.com/user-attachments/assets/3ee3f3a9-7307-43fd-a726-5193bd82b23d" />


- **Automatic** (default): the installed engine.
- **Installed engine (compiled, MATLAB Runtime)**: the installed engine, or another
  `actipass_engine.exe` that you choose in **Engine program**.
- **Start MATLAB automatically** and **Attach to a MATLAB I start myself**: run the engine in a full
  MATLAB installation. These are for developers.

See [Engine](Desktop-App-Manual-Engine) for every field and button of the page, and for
troubleshooting.

## Using the engine without the desktop app

You can drive the engine from your own program, for example to run many projects from a script. You
need:

- The installed engine (install the desktop app, or run its engine installer).
- A program that can open a TCP port and read and write lines of text. The example below uses
  [Node.js](https://nodejs.org). Python, R or MATLAB work the same way.

Your program plays the role of the desktop app:

1. Listen on a free port on `127.0.0.1`.
2. Make a random token.
3. Start `actipass_engine.exe <port> <token>`.
4. Wait for the engine to connect. Its first message is `engine.hello`. Check that its token is yours.
5. Send `engine.ping` every 10 seconds, so the engine does not stop after 60 idle seconds.
6. Send requests, one at a time, and wait for each answer. While you wait, show the `progress` and
   `log` messages.
7. Send `engine.shutdown` when you are done.

### The message format

The engine uses JSON-RPC 2.0. Each message is one line of JSON text (UTF-8) that ends with a line feed.

A request has a number `id`, a `method` and `params`:

```json
{"jsonrpc":"2.0","id":1,"method":"files.scan","params":{"files":["D:/Study1/raw/1001.cwa"]}}
```

The answer has the same `id`, and either a `result` or an `error`:

```json
{"jsonrpc":"2.0","id":1,"result":{"ftype":1,"typeName":"Axivity CWA","rows":[...]}}
```

Messages without an `id` are notifications. The engine sends two kinds while a job runs:

- `progress`: `job`, `title`, `value` (0 to 1), `message`, `indeterminate`.
- `log`: `level` (`info`, `warning`, `error`, `batch`, `tool`), `text`, `time`.

Useful methods:

| Method | What it does |
|---|---|
| `project.open` | Summary of a project folder (`dir`). |
| `settings.get` | The settings of a project (`projectDir`). |
| `settings.set` | Changes settings of a project (`projectDir`, `values`). |
| `files.scan` | Device type and subject IDs of accelerometer files (`files`). |
| `batch.run` | Processes a batch (`projectDir`, `files`, optional `diaryFile`, `calFile`). |
| `stats.run` | Generates the statistics tables (`projectDir`). |
| `job.cancel` | Cancels the running job. |

If the engine is busy with another job, a request gets the error code `-32001`. Wait for the running
job to finish, then send it again. A canceled job ends with the error code `-32800`. Other errors have
the code `-32000` and the error message of the engine.

### Example in Node.js

Save this as `run-actipass.mjs` and change the paths at the top. Run it with
`node run-actipass.mjs`. It needs Node.js 18 or later and no other packages.

```js
// run-actipass.mjs  Run one Actipass batch and the statistics with the Actipass Engine.
import net from "node:net";
import { spawn } from "node:child_process";
import { randomBytes } from "node:crypto";

const ENGINE = "C:/Program Files/Ergo-Tools/Actipass Engine/application/actipass_engine.exe";
const PROJECT = "D:/Study1/project";                       // must exist
const FILES = ["D:/Study1/raw/1001.cwa", "D:/Study1/raw/1002.cwa"];

const token = randomBytes(16).toString("hex");
const server = net.createServer();
server.listen(0, "127.0.0.1", () => {
  const { port } = server.address();
  const engine = spawn(ENGINE, [String(port), token], { stdio: "inherit" });
  engine.on("exit", (code) => console.log(`engine exited (${code})`));
});

server.on("connection", (sock) => {
  let buf = "", nextId = 1, timer;
  const pending = new Map();
  sock.setEncoding("utf8");

  const request = (method, params = {}) => {
    const id = nextId++;
    sock.write(JSON.stringify({ jsonrpc: "2.0", id, method, params }) + "\n");
    return new Promise((ok, fail) => pending.set(id, { ok, fail }));
  };

  async function main() {
    timer = setInterval(() => request("engine.ping").catch(() => {}), 10000);
    try {
      const scan = await request("files.scan", { files: FILES, projectDir: PROJECT });
      console.log(`${scan.typeName}: ${scan.rows.map((r) => r.id).join(", ")}`);
      const batch = await request("batch.run", { projectDir: PROJECT, files: FILES });
      console.log(batch.statusText);
      const stats = await request("stats.run", { projectDir: PROJECT });
      console.log("Tables:", stats.tables.join("\n  "));
    } catch (err) {
      console.error(`Error ${err.code}: ${err.message}`);
    } finally {
      clearInterval(timer);
      await request("engine.shutdown").catch(() => {});
      server.close();
    }
  }

  sock.on("data", (chunk) => {
    buf += chunk;
    let i;
    while ((i = buf.indexOf("\n")) >= 0) {
      const line = buf.slice(0, i).trim();
      buf = buf.slice(i + 1);
      if (!line) continue;
      const msg = JSON.parse(line);
      if (msg.method === "engine.hello") {
        if (msg.params.token !== token) return sock.destroy(); // not our engine
        console.log(`Engine ${msg.params.engineVersion} connected`);
        main();
      } else if (msg.method === "progress") {
        console.log(`${Math.round(msg.params.value * 100)}% ${msg.params.message}`);
      } else if (msg.method === "log") {
        console.log(`[${msg.params.level}] ${msg.params.text}`);
      } else if (pending.has(msg.id)) {
        const p = pending.get(msg.id);
        pending.delete(msg.id);
        msg.error ? p.fail(msg.error) : p.ok(msg.result);
      }
    }
  });
});
```

Notes:

- The batch uses the settings of the project. A new project starts with your last used settings. To
  change settings first, send `settings.set` with `projectDir` and `values`, for example
  `{"IDMODE": "start", "IDLENGTH": 4}`.
- Questions that the app asks in dialogs are parameters of the request. For example, `batch.run` takes
  `diaryFile` and `calFile`, and `sensorLocation` for SENS and Movisens files.
- In evaluation mode (no valid licence), a batch takes at most 10 files and statistics are not
  available.
- Start the engine once and send many requests. Starting it takes time.

### Full method reference

This page shows only the basics. Every method, with all its parameters, results and error codes, is
described in the protocol reference in the source code repository:
[Actipass/desktop/protocol](https://github.com/Ergo-Tools/ActiPASS/tree/main/desktop/protocol).
The desktop app's own minimal client, `tools/engine-client.mjs`, is in the same repository.

## Related pages

- [Actipass user manual](Desktop-App-User-Manual)
- [Engine](Desktop-App-Manual-Engine): the Engine page of the app, and troubleshooting
- [Actipass project folder structure](ActiPASS-project-folder-structure)
- [License agreement](License-agreement)
