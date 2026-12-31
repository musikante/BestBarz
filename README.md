# BestBarz

**Free, open-source auto-hiding toolbars for every edge of your Windows screen.**
A modern replacement for **Coolbarz**, for Windows 10 and 11.

![Moving the pointer to a screen edge shows a toolbar; moving away hides it](docs/demo.gif)

Move the pointer to a screen edge and a bar with your programs, folders and files appears;
move away and it hides again. No desktop clutter, no space taken from your windows.

### [⬇ Download the latest version](https://github.com/musikante/BestBarz/releases/latest)

Portable, 64-bit. No installer, nothing else to install, no Internet connection used.

## Getting started

1. Download `BestBarz-x.y.z-win-x64.zip` from the link above and extract it to a folder of your own,
   for example `C:\Tools\BestBarz` (not *Program Files*: the settings are saved next to the program).
2. Run `BestBarz.exe` and move the pointer to a screen edge. On the taskbar's side, hold **Ctrl**.
3. Drop files or folders on the bar, or right-click it and choose *Add Programs…*.

> **"Windows protected your PC"?** BestBarz isn't digitally signed, so Windows may show this warning
> the first time. Choose *More info ▸ Run anyway* if you trust the download. All the source code is here,
> and every release lists the SHA-256 of its zip.

To remove BestBarz, turn off *Start with Windows* in Settings, exit from the tray icon and delete the folder.

## Features

![A bar on each screen edge, each with its own style and colors](docs/bars.png)

- **One bar per edge** — Left, Top, Right and Bottom — each with its own buttons, colors,
  button style (large/small icon, with or without text) and alignment (Near, Center, Far, Stretch).
- **Groups**: buttons that open a popup with more shortcuts.
- **Edit in place** from the right-click menu: Cut, Copy, Paste, Edit, Remove, separators,
  and **Arrange mode** to reorder with the keyboard (Enter saves, Esc cancels) or by dragging.
- **Quick content**: *Add Programs…* picks from the Start menu with search; *Add Group* creates
  ready-made groups (system utilities, admin tools, Control Panel applets, system folders).
- **Stays out of the way**:
  - hides automatically while a fullscreen app (a game, a remote desktop, a video) is in front;
  - optionally opens over apps only while **Ctrl** is held;
  - the bar on the taskbar's side opens only with **Ctrl**;
  - **Ctrl+Alt+B** hides or shows every bar.
- Bars sit beside the Windows taskbar, or over it if you prefer.
- Paths may use environment variables (`%AppData%`, `%SystemRoot%`, …), so buttons work on
  other PCs and user accounts.
- Plain XML configuration, reloaded automatically when you edit it.

![The right-click menu of a bar and the settings of one bar](docs/edit.png)

## Settings and help

Settings are reached from the tray icon or from any bar's right-click menu (*Global ▸ Settings…*),
where *Start with Windows* is also available.

The user guide, [`BestBarz.html`](BestBarz.html), comes next to the exe and opens from
*Global ▸ Help* and from the About tab in Settings.

## Configuration

By default the configuration lives in a `Config` folder next to `BestBarz.exe`.
Another folder can be given on the command line:

```
BestBarz.exe --config "%AppData%\BestBarz"
```

```
Config\
  _global.xml          settings shared by all bars
  Left\  Top\  Right\  Bottom\
    _bar.xml           the bar's settings and buttons
    <Group>.xml        one file per group button
```

The folder name decides the edge, and other folders are ignored: to switch a whole bar,
rename folders (for example `Top` → `Top-Work`, `Top-Home` → `Top`).
Changes made by hand are picked up automatically.

### Coming from Coolbarz

Copy Coolbarz's `Coolbarz.cfg`, `Coolbar1.cfg` … `Coolbar4.cfg` and `Coolbar1.shortcuts` …
`Coolbar4.shortcuts` into an empty configuration folder before the first run: BestBarz converts them.

## Building from source

Built with C# and WinForms. You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0):

```
dotnet build -c Release
bin\Release\net10.0-windows\BestBarz.exe
```

## License

[MIT](LICENSE)
