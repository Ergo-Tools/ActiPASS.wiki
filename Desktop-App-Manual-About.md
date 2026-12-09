# About

[← Actipass user manual](Desktop-App-User-Manual)

The **About Actipass** page shows the versions, the licence state and the credits. It replaces the
classic GUI's about dialog. Its contents need the engine for the engine version and the licence.

> 
<img width="900" alt="image" src="https://github.com/user-attachments/assets/2988d5ba-0695-4ae5-9ed6-64f14c62e9c7" />

 **About:** the About page with the Versions and Licence cards and the Actipass image with the partner logos

## Versions

| Field | Meaning |
|---|---|
| **Actipass** | The version of the app, for example `2026.12.7-beta` (with **(development build)** for development versions). |
| **Engine** | The version of the engine and how it runs: **compiled** (the installed Actipass Engine) or **in MATLAB**; **not connected** when the engine is not running. |
| **MATLAB Runtime** or **MATLAB** | The MATLAB Runtime version of the compiled engine, or the MATLAB version for an engine in MATLAB. |

The app and the engine are released together with the same version. If they differ, the
[Engine](Desktop-App-Manual-Engine#connection) page and the log show a warning. When you report a problem,
give the Actipass and engine versions.

## Licence

Shown when the engine is connected (otherwise **Shown when the engine is connected.**).

The card shows the licence state in bold:

| State | Meaning |
|---|---|
| **ProPASS licence** | Licensed. ProPASS mode is always on: all algorithm options are set to ProPASS defaults. |
| **Advanced licence** | Licensed. You can switch ProPASS mode off on the [Settings](Desktop-App-Manual-Settings#mode) page and alter the algorithm options. |
| **Evaluation mode (not licensed)** | No valid licence. At most 10 files per batch, ProPASS settings (shown as **Evaluation/ProPASS mode**), and no statistics generation or tools that need an Advanced licence. |

Below the state is the licence text: the licence details and the remaining days, or why Actipass runs in
evaluation mode, for example **No licence found. Actipass runs in evaluation mode.**, **Licence for this
computer is expired.** or **Invalid licence file for this computer (HOSTID).** A licence is valid for two
years from its date and only on the computer it was made for.

The licence is the same as for the classic GUI: Actipass reads the licence files `ActiPASS.lic` and
`ActiPASS.key` from the folder `%APPDATA%\Actipass`. A licence is for one computer. Licences made for Actipass
2026.12.9 or later keep working after a Windows reinstall or a change of network adapters; they need Actipass
2026.12.9 or later. Older licences stay valid.

### Request, renew and install a licence

Click the licence button on the About page (**Request or install a licence…**, **Renew licence…** or
**Licence…**), or the button of the licence banner, to open the licence dialog:

1. **Request a licence** (or **Renew the licence**): fill in full name, email and organisation, choose the licence
   mode (**ProPASS**, recommended, or **Advanced**, only after consulting the developers), read and accept the
   [licence agreement](License-agreement) and click **Create request and open mail**. Actipass writes the licence
   request file `Host-Details.txt` (your details and the identification of this computer, encrypted) to
   `%APPDATA%\Actipass` and opens a new mail to the developers in your default mail program with the file
   attached. Check the mail and send it. If your mail program cannot take the attachment (for example web mail or
   the new Outlook), a mail without it is opened and the folder with `Host-Details.txt` is shown: attach the file
   yourself, or mail it to the addresses shown in the dialog.
2. **Install the licence files**: when you have received `ActiPASS.lic` and `ActiPASS.key`, click **Install
   licence files…** and choose both files. They are checked for this computer before they are copied to
   `%APPDATA%\Actipass`; the files they replace are kept in `%APPDATA%\Actipass\LicenceBackup`. The new licence
   applies at once.

> 
<img width="504" alt="image" src="https://github.com/user-attachments/assets/3ea409d8-dd36-4dc6-ab10-9f407ddc8453" />

 **License:** the licence dialog with the request form and the install button

### Licence warnings

In evaluation mode, and during the last 60 days of a licence (a licence is valid for two years), a banner at the
top of every page says so, with a button that opens the licence dialog. The warning is also written to the log.
You can hide the banner until the next start.

See also [Renew an existing license](Renew-an-existing-license) for the classic GUI.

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
to relevant publications about Acti4 and Actipass (see [Actipass references](Actipass-References)).

The buttons at the bottom of the card open these pages in your web browser:

| Button | Opens |
|---|---|
| **Home** | the [Actipass repository](https://github.com/Ergo-Tools/ActiPASS/) on GitHub |
| **References** | [Actipass references](Actipass-References) |
| **Open source software** | [Open source software used by Actipass](Open-source-software-used-by-Actipass) |
| **Acknowledgements** | [Acknowledgements](Acknowledgements) |
| **License agreement** | [License agreement](License-agreement) |

## Change log

The **Change log** card lists the changes of each version of the desktop app (the newest version is open). The
app's change log is built into the app, so it always matches the installed version. Changes of the processing,
which are the same for the classic app, are in the
[Actipass change log](https://github.com/Ergo-Tools/ActiPASS/blob/main/ChangeLog.txt); the button below the card
opens it.
