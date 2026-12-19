# stankey

> 🌐 English | [繁體中文](README.zh-TW.md)

An AutoHotkey command launcher for 3ds Max / AutoCAD workflows, plus a set of MAXScript utility functions.

## How it works

Press **Left Shift + Space** to open a small input box. Type a command key (a folder name under `key/`):

- If an app-specific subfolder such as `key/<command>/3dsMax` or `key/<command>/acad` matches the active application, the first non-`.bak` file there is run.
- Otherwise the first non-`.bak` file in `key/<command>/` is used.
- A `.ms` file is not launched directly: the script pastes `filein "<path>"` into the 3ds Max MAXScript editor (control `MXS_Scintilla2`) and presses NumpadEnter. Other files (`.ahk`, `.bat`, `.exe`, etc.) are launched with `Run`.
- Leave the command empty to repeat the previous command when the same app is active.

`key/` contains 240+ command folders. `maxScriptFunction/` contains reusable 3ds Max scripts (find parent/children, clean duplicate materials, render by cameras, and more).

## Getting started

The original setup instructions:

1. Download the ZIP and extract it (for example to `C:\stankey-master\`).
2. Install AutoHotkey (v1 syntax) — the scripts use AHK v1.
3. Edit the hard-coded paths at the top of the scripts:
   - `stanCodeFolder := "c:\stankey-master\key\"` in `stanKey.ahk`
   - other machine-specific paths such as `d:\punchCard\` in `stan.ahk`
4. Run `stanKey.ahk` (or `stan.ahk` for the full startup routine).

This repository is a personal workflow tool from 2017. Several scripts reference local folders and installed applications; adapt paths and commands before use.

## Files

| File | Role |
| --- | --- |
| `stanKey.ahk` | main command launcher bound to Shift+Space |
| `spacekeyOnTopOnly.ahk` | variant that only activates when a target app is on top |
| `stan.ahk` | startup routine that opens Outlook, AutoCAD, 3ds Max and related tools |
| `stanMouseKey.ahk` | keyboard-driven mouse helpers |
| `key/` | command shortcuts (directories with per-app scripts/files) |
| `maxScriptFunction/` | reusable MAXScript utilities |

## Tests / verification

No automated tests; this is a Windows desktop automation tool that depends on AutoHotkey and installed apps. Verify manually in a Windows VM or machine:

1. Run `stanKey.ahk` and confirm Shift+Space opens the command dialog.
2. Test a `.ms` command in an open 3ds Max MAXScript editor; confirm `filein` pastes and executes.
3. Test a non-`.ms` command (for example a `.bat`) and confirm it launches.
4. Confirm an empty command repeats the previous command only in the same app.
5. Test the decision logic for a command that exists only in `key/<command>/` and one that has an app-specific subfolder.
6. Back up any scene or files that the commands modify.

## Notes / limitations

- Hard-coded paths and Windows-only APIs (`WinActive`, `ControlSend`, `InputBox`); not portable as-is.
- AHK v1 syntax; AutoHotkey v2 is not compatible without changes.
- Some commands depend on 3ds Max 2018-specific window classes.

## License

GPL-3.0 — see `LICENSE`.
