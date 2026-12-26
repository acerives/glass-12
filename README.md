<div align="center">

<img src="docs/desktop.jpg" alt="The Glass 12 desktop" width="100%">

# Glass 12

**The Windows 12 that Microsoft never made, so I made my own.**

A fast, good-looking desktop that feels like home if you're coming from Windows 11.<br>
Built on Arch Linux. You never have to touch a terminal.

### [Download Glass 12](https://github.com/acerives/glass-12/releases/latest)

</div>

## What you get

- **A desktop you already know.** Taskbar, Start, search, snapping, Settings, Files and right-click menus, all where you'd expect them.
- **Windows apps.** Double-click an `.exe` and it opens. Many apps work; games with kernel anti-cheat and some big suites don't.
- **Real glass.** Pick frosted or liquid glass, ten themes, light or dark, and four taskbar styles.
- **Games.** Steam is built in, along with NVIDIA, AMD and Intel graphics drivers.
- **An app store.** Discord, Spotify, VLC and thousands more from Flathub, one click each.
- **Widgets.** Clock, weather, calendar, music, PC stats and to-dos, right on the desktop.
- **Updates that behave.** They arrive in Settings, and a restore point is saved first.

<table>
<tr>
<td width="50%"><img src="docs/start.jpg" alt="The Start menu"></td>
<td width="50%"><img src="docs/personalize.jpg" alt="Personalization with scenery wallpapers"></td>
</tr>
<tr>
<td width="50%"><img src="docs/store.jpg" alt="The app store"></td>
<td width="50%"><img src="docs/light.jpg" alt="Files in light mode"></td>
</tr>
</table>

## Download

**The easy way, on Windows:** get [`Get-Glass-12.cmd`](https://github.com/acerives/glass-12/releases/latest/download/Get-Glass-12.cmd) and double-click it. It downloads everything, puts it together and checks it for you. Windows may warn you because the file is new and not signed: choose **More info**, then **Run anyway**. You can open it in Notepad first to see exactly what it does.

<details>
<summary><b>By hand, or on Mac and Linux</b></summary>

GitHub only takes files under 2 GB, so the ISO comes in two halves. Download both from the [latest release](https://github.com/acerives/glass-12/releases/latest) into one folder, then join them:

Windows (Command Prompt):
```
copy /b Glass-12.iso.001 + Glass-12.iso.002 Glass-12.iso
```
Mac and Linux:
```
cat Glass-12.iso.001 Glass-12.iso.002 > Glass-12.iso
sha256sum -c Glass-12.iso.sha256
```
7-Zip can do it too: right-click `Glass-12.iso.001` and choose **Extract here**.

</details>

## Try it

It runs straight from the ISO, so you can look around before you install anything.

**In a virtual machine** (VMware, VirtualBox, Hyper-V)
1. Make a new machine: Linux, 64-bit, 4 GB of memory or more, 40 GB disk, UEFI on.
2. Turn on 3D graphics if there's a switch for it. It makes a big difference.
3. Pick `Glass-12.iso` as the CD and start it.

**On a real PC**
1. Write the ISO to a USB stick of 8 GB or more with [Rufus](https://rufus.ie) and pick **DD mode**. This erases the stick.
2. Turn **Secure Boot** off in your PC's firmware settings.
3. Start the PC from the stick.

Like it? Open **Install Glass 12** on the desktop.

> [!WARNING]
> Installing on a whole disk erases everything on it. Back up first. Glass 12 is a young project that has mostly been tested in virtual machines, so don't make it the only home of anything you can't lose.

## Good to know

| | |
|---|---|
| **Needs** | 64-bit PC, 4 GB memory (8 is nicer), 25 GB of disk space |
| **Secure Boot** | Has to be off |
| **Something broke after an update?** | Restart, choose **Go back to an earlier version** in the boot menu, and pick the newest one. If it works, press **Keep this version** in Settings > Updates |
| **Found a bug?** | [Tell me about it](https://github.com/acerives/glass-12/issues). A screenshot helps a lot |

## Thanks

Glass 12 stands on Arch Linux, KWin and KDE Frameworks, Qt, Wine, DXVK, VKD3D-Proton, Flatpak and Flathub. Each of them keeps its own license.

Glass 12 is free to download, use and share. Its name, logo, artwork and own code aren't free to rebrand or reuse: see the [terms](LICENSE).

Glass 12 is an independent fan-made project. It isn't made by, connected to or endorsed by Microsoft, Arch Linux, KDE, Valve or anyone else named here. Windows is a trademark of Microsoft.
