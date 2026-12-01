# army-avd

> **Built for [Omarchy](https://omarchy.org) / [Hyprland](https://hyprland.org) on Arch Linux.** The connection, CAC passthrough and reconnect prompt should work on any Linux desktop (untested), but the session menu (view controls, Type clipboard, Release keyboard, Reconnect/Disconnect buttons) only runs on Hyprland. See [Desktop support](#desktop-support).

Unofficial Linux client for **Army Remote Workspace** (Army Azure Virtual Desktop, hosted in Azure Government), with **CAC passthrough** into the Windows session.

Microsoft ships no Windows App for Linux, and the browser web client cannot redirect a smart card into the session, so CAC-protected sites, signing and S/MIME inside the desktop don't work there. `army-avd` uses [FreeRDP 3](https://www.freerdp.com/) instead: it signs you in to Entra ID with your CAC in a dedicated Chrome window and redirects your local card reader into Windows.

> **Not an official Army or Microsoft product.** Check with your ISSM / cybersecurity office before using it for work.

## How it works

1. FreeRDP connects to the AVD ARM gateway (`*.wvd.azure.us`) with Entra ID auth (`/sec:aad`) against `login.microsoftonline.us`.
2. When FreeRDP prints its `Browse to:` sign-in URL, the launcher checks the host is `login.microsoftonline.us`, opens it in a dedicated Chrome app window (driven over `--remote-debugging-pipe`, so no TCP port is opened), captures the `nativeclient` redirect and feeds it back to FreeRDP. This happens twice: once for the gateway, once for the session host.
3. The card is read by Chrome through OpenSC in `~/.pki/nssdb`; FreeRDP redirects the reader over PC/SC (`/smartcard`), so Windows sees it as a local smart card.
4. The gateway TLS certificate is verified against the system CA store and pinned for FreeRDP (`/cert:fingerprint:sha256:…`) instead of using `/cert:ignore`.

## Desktop support

`army-avd` is developed and tested on **Omarchy (Hyprland 0.56, Wayland) on Arch Linux**. Hyprland is what the session menu is built on, so that's the supported setup.

| | Hyprland | Other Linux desktops (GNOME, KDE, Sway, X11, …) |
|---|---|---|
| Connect, CAC sign-in, CAC inside the session | ✅ | ✅ expected, not tested |
| Reconnect prompt after a dropped session | ✅ | ✅ expected, not tested |
| Session menu: Windowed / Fullscreen, Floating, Pin, Move to workspace or monitor | ✅ | ❌ |
| Type clipboard, Send Ctrl+Alt+Del, Reconnect / Disconnect buttons | ✅ | ❌ |
| Release keyboard (Hyprland shortcuts over the session) | ✅ | ❌ |
| Follows the Omarchy theme | ✅ (Omarchy) | ❌ |

Why: the menu is a Hyprland overlay (gtk4-layer-shell) that moves and resizes the session window, types keys, and changes keyboard capture through Hyprland's IPC (`hyprctl`). Off Hyprland the launcher simply doesn't start it; nothing else changes.

Without the menu you can still use FreeRDP's own hotkeys from your physical keyboard (modifier: **Right Shift**):

| Keys | Action |
|---|---|
| Right Shift+Enter | Toggle fullscreen |
| Right Shift+G | Toggle keyboard capture |
| Right Shift+D | Disconnect |
| Right Shift+M | Minimize |

Packaging is Arch-only (`PKGBUILD`). The scripts themselves are plain Python and should run elsewhere with the same dependencies, but that isn't tested.

## Requirements

- Arch Linux with Hyprland for the full experience (built and tested on Omarchy); see [Desktop support](#desktop-support)
- `freerdp` ≥ 3.16 built with `WITH_AAD` and `WITH_PCSC` (Arch's `extra/freerdp` is)
- `pcsclite`, `ccid`, `opensc`, `nss`, a CAC reader, and `pcscd.socket` enabled
- `python-gobject`, `gtk4`, `gtk4-layer-shell`, `wl-clipboard` for the session menu (Hyprland)
- Native Google Chrome or Chromium (not Flatpak/Snap) with OpenSC registered in NSS:
  ```bash
  modutil -dbdir sql:$HOME/.pki/nssdb -add OpenSC -libfile /usr/lib/opensc-pkcs11.so
  ```
- An active Army Remote Workspace (AVD) account

## Install

```bash
git clone https://github.com/neodius/army-avd.git
cd army-avd
makepkg -si
```

This installs `/usr/bin/army-avd` and an **Army Remote Workspace** entry in your app launcher.

## Setup

1. Download your desktop's connection profile. On a device that can sign in to the web client (`army-avd webclient` opens it), sign in, open **Settings (gear)**, turn on **Download the rdp file**, then click your desktop tile. You get a file like `Army Desktop.rdpw`.
2. Import it (validated: must be an ARM profile with an `*.wvd.azure.us` gateway; stored at `~/.config/army-avd/profile.rdpw`, mode 0600):
   ```bash
   army-avd import "$HOME/Downloads/Army Desktop.rdpw"
   ```
3. Check everything:
   ```bash
   army-avd doctor
   ```

## Use

Launch **Army Remote Workspace** from the app launcher, or run `army-avd`. Pick your **PIV Authentication** certificate and enter your PIN when asked (twice). Inside the session, `certutil -scinfo` should show your CAC.

### Session menu (Hyprland only)

While connected, a small **AVD ▾** tab sits at the top-left corner of the session window. Hover it to open the menu:

- **Windowed / Fullscreen**: switch view (works even while the session has grabbed the keyboard, which blocks Hyprland shortcuts)
- **Floating / Pin to all**: float the window, and pin a floating window to every workspace
- **Release keyboard / Capture keyboard**: by default the session captures the keyboard, so Hyprland shortcuts (Super+…) don't work over it. Release it to use them; keys that aren't Hyprland shortcuts still go to Windows. The tab shows **⌨ released** meanwhile. It works by switching Hyprland's `binds:disable_keybind_grabbing` on, which is global while released, and the launcher restores your setting when the session ends. (FreeRDP's own Right Shift+G hotkey also toggles capture, but only from a real keyboard.)
- **Move to workspace 1–9**, and **Move to monitor** when more than one is connected
- **Type clipboard**: types the local clipboard text into the session as keystrokes, for login screens and fields that block paste. Click again to stop. Limited to 10,000 characters.
- **Send Ctrl+Alt+Del**: sends Ctrl+Alt+End, RDP's equivalent
- **Reconnect** / **Disconnect**: click twice to confirm

The menu runs on Hyprland's overlay layer, follows the Omarchy theme live, hides when the session window isn't on screen, and exits with the session. Set `ARMY_AVD_NO_MENU=1` to turn it off.

**Typing** uses FreeRDP's keyboard pipe (`/kbd:pipe`) when FreeRDP is 3.34 or newer, which types any Unicode text whatever the keyboard layout. On older FreeRDP it sends US-layout key presses through Hyprland, so it handles ASCII only (other characters are skipped and counted) and assumes a US layout on both ends.

### Reconnecting

If the session drops (network loss, server disconnect, idle timeout, session opened elsewhere), you're asked whether to reconnect. Closing the window, **Disconnect** in the menu, or signing out of Windows just ends the session. **Reconnect** in the menu restarts the session immediately. Each new connection may ask for your CAC PIN again.

| Command | What it does |
|---|---|
| `army-avd` | Connect |
| `army-avd import [FILE]` | Import a `.rdpw` profile (file picker if no FILE) |
| `army-avd doctor` | Check reader, card, FreeRDP build, browser, profile |
| `army-avd webclient` | Open the Azure Government web client |

Extra FreeRDP arguments go one per line in `~/.config/army-avd/freerdp-args`. A `/azure:` or `/cert:` line there replaces the built-in one. The log of the last run (all reconnects included) is `~/.local/state/army-avd/last.log`.

## Troubleshooting

- **AADSTS 53003 (blocked by Conditional Access)**: check whether the official client on another device fails too. In our case it was the AVD account itself, fixed by re-onboarding.
- **`aad-auth-helper: no helper application detected`** in the output is harmless; FreeRDP falls back to the redirect-URL flow the launcher handles.
- **Sign-in behavior changes between FreeRDP releases**: re-test after upgrading `freerdp`.

## Credits

The Azure Government endpoints and FreeRDP options follow the work in [Athesias/eitaas-vdi-linux](https://github.com/Athesias/eitaas-vdi-linux) (MIT) and [FreeRDP issue #10656](https://github.com/FreeRDP/FreeRDP/issues/10656).

## License

MIT
