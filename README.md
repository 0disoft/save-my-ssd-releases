# Save My SSD

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md)

Windows x64 · Linux x86-64 | [Latest release](https://github.com/0disoft/save-my-ssd-releases/releases/latest) · [Source code](https://github.com/0disoft/save-my-ssd) · [GPL-3.0-only](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

A browser extension that diagnoses website storage writes. On Chrome, it can also throttle draft-save intervals for supported text inputs. Firefox supports diagnostics. Reported statistics may differ from actual SSD write volume.

## Installation

Close Firefox and any Chrome for Testing window opened by this installer, then run as a regular user. No GitHub sign-in or developer tools are required. An internet connection and free disk space are needed to download the browser.

**Windows** · Run [SaveMySSD-Setup.exe](https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe) or execute the command below in PowerShell. The installer EXE is not signed with a Windows code-signing certificate.

```powershell
$f=Join-Path $env:TEMP ("sms-"+[guid]::NewGuid()+".exe"); Invoke-WebRequest -UseBasicParsing https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe -OutFile $f -ErrorAction Stop; & $f
```

**Linux** · For x86-64 desktops with a systemd user session. Uses standard desktop libraries along with `tar` and `xz`. On Ubuntu, missing NSS, NSPR, and ALSA libraries can be fetched via APT into a user directory.

```sh
f=$(mktemp) && curl -fL https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/save-my-ssd-linux-amd64 -o "$f" && chmod +x "$f" && "$f"
```

- **Default mode**: Enables developer mode and loads the extension in a dedicated Google Chrome for Testing profile. Logins and settings from regular Chrome are not imported. Afterward, launch it via the **Save My SSD** shortcut on the Windows desktop or in the Linux application menu.
- **Regular Chrome (`-regular`)**: Pass `-regular` on the first run to install into the `Default` profile of an existing Google Chrome installation. On first setup, enable developer mode manually and select the displayed path using **Load unpacked**.
- **Firefox**: Installs the Mozilla-signed XPI. If a single default Firefox profile is found, it is reused; otherwise a dedicated profile is created, downloading Firefox from Mozilla if needed. Administrator approval may be required during Windows installation.
- **Additional flags**: `-isolated` also uses a separate profile for Firefox, and `-no-open` skips opening a browser window after installation. Grant site access and enable automatic throttling directly in the extension popup.

## Automatic Updates

Windows Task Scheduler or a systemd user timer on Linux checks public releases every 30 minutes. Chrome for Testing and Firefox update the extension while their windows are closed; regular Chrome applies updates while running. Stop any task created by an older installer to avoid duplicate checks.

| Platform | Installed executable |
|---|---|
| Windows | `%LOCALAPPDATA%\SaveMySSD\Public\save-my-ssd.exe` |
| Linux | `~/.local/share/save-my-ssd/save-my-ssd` |

Check `updates.log` in the same directory for update results. Pass `-update` to check immediately, or `-stop` to remove the update task and shortcuts without deleting browsers or profiles. For isolated installations, pass `-isolated` together with these flags.

## Privacy and Scope

Installers and extensions are downloaded from GitHub; required browsers are downloaded from Google and Mozilla. Settings and observed statistics are stored locally on the device. This repository is for binary distribution only and does not include the original source code or signing keys.
