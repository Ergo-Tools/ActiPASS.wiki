# About

[← Actipass user manual](ActiPASS-User-Manual)

The **About Actipass** page shows the versions, the licence state and the credits. It replaces the
classic GUI's about dialog. Its contents need the engine for the engine version and the licence.

> 🖼️ **Image placeholder:** the About page with the Versions and Licence cards and the ActiPASS image with the partner logos

## Versions

| Field | Meaning |
|---|---|
| **Actipass** | The version of the app, for example `2026.11.3-alpha` (with **(development build)** for development versions). |
| **Engine** | The version of the engine and how it runs: **compiled** (the installed Actipass Engine) or **in MATLAB**; **not connected** when the engine is not running. |
| **MATLAB Runtime** or **MATLAB** | The MATLAB Runtime version of the compiled engine, or the MATLAB version for an engine in MATLAB. |

The app and the engine are released together with the same version. If they differ, the
[Engine](ActiPASS-Manual-Engine#connection) page and the log show a warning. When you report a problem,
give the Actipass and engine versions.

## Licence

Shown when the engine is connected (otherwise **Shown when the engine is connected.**).

The card shows the licence state in bold:

| State | Meaning |
|---|---|
| **ProPASS licence** | Licensed. ProPASS mode is always on: all algorithm options are set to ProPASS defaults. |
| **Advanced licence** | Licensed. You can switch ProPASS mode off on the [Settings](ActiPASS-Manual-Settings#mode) page and alter the algorithm options. |
| **Evaluation mode (not licensed)** | No valid licence. At most a limited number of files per batch, ProPASS settings, and no statistics generation. For licensing contact the authors. |

Below the state is the licence text: the licence details and the remaining days, or why Actipass runs in
evaluation mode, for example **No licence found. Actipass runs in evaluation mode.**, **Licence for this
computer is expired.** or **Invalid licence file for this computer (HOSTID).** A licence is valid for two
years from its date and only on the computer it was made for.

The licence is the same as for the classic GUI. To get or renew a licence, see
[Licensing](ActiPASS-User-Guide#licensing) in the user guide and
[Renew an existing license](Renew-an-existing-license). Actipass reads the licence files
`ActiPASS.lic` and `ActiPASS.key` from the folder `%APPDATA%\Actipass`.
<!-- TODO check: the desktop app has no "Activate License" of its own; activation is done with the classic GUI (Help > Activate License) or by copying the two files to %APPDATA%\Actipass -->

Use of Actipass is governed by the [license and usage agreement](License-agreement).

## Credits

Actipass is developed by Pasan Hettiarachchi and Peter J. Johansson at Occupational and Environmental
Medicine, Department of Medical Sciences, Uppsala University (Magnus Svartengren).

Actipass is based on the Acti4 thigh accelerometer activity detection algorithm developed by Jørgen
Skotte at the National Research Centre for the Working Environment (NFA), Copenhagen, Denmark (Andreas
Holtermann).

The development of Actipass has partly been funded by the ProPASS Consortium.

Actipass may not be used for any commercial purposes without written permission from the developers.
Please acknowledge the developers and NFA as the source of the software in any publications by referring
to relevant publications about Acti4 and Actipass (see [ActiPASS references](ActiPASS-References)).

The buttons at the bottom of the card open these pages in your web browser:

| Button | Opens |
|---|---|
| **Home** | the [ActiPASS repository](https://github.com/Ergo-Tools/ActiPASS/) on GitHub |
| **References** | [ActiPASS references](ActiPASS-References) |
| **Open source software** | [Open source software used by ActiPASS](Open-source-software-used-by-ActiPASS) |
| **Acknowledgements** | [Acknowledgements](Acknowledgements) |
| **License agreement** | [License agreement](License-agreement) |
