<h1 align="center">Windows User on a Mac [WUOAM]</h1>

<div align="center">
  <img src="docs/logos/karabinerelements.png" alt="Karabiner-Elements Logo" height="48">
  <p>Use your Mac keyboard the way you know it from Windows and Linux.</p>
</div>

This repo gives you two things:

- a **Windows keyboard layout**, so `@ € { } [ ] \ | ~` are where you expect them
- a **Karabiner-Elements configuration**, so `Ctrl + C`, `Alt + Tab` & co. work like on Windows

Tested with macOS Golden Gate 27.2.1.

## Setup

**1. Install Karabiner-Elements**

Download it from [karabiner-elements.pqrs.org](https://karabiner-elements.pqrs.org/), install it and open it. It shows you which permissions it needs. Allow all of them. When it asks for the keyboard type, choose **ISO** (German keyboards are ISO).

**2. Install the keyboard layout**

Open the Terminal and run:

```bash
mkdir -p ~/Library/"Keyboard Layouts" && curl -fsSL -o ~/Library/"Keyboard Layouts"/win-germany.keylayout "https://raw.githubusercontent.com/denissteinhorst/windows-user-on-a-mac/main/Keyboard%20Layouts/win-germany.keylayout"
```

- `mkdir -p …` creates the folder `Keyboard Layouts` in your personal Library. If it already exists, nothing happens.
- `curl … -o …` downloads the layout file from this repo into that folder.

Then log out and back in, so macOS finds the new layout.

**3. Activate the keyboard layout**

Open **System Settings → Keyboard → Text Input → Edit**. Click **+**, select **Windows Tastatur, Deutsch** (at the very bottom under *Others*) and click **Add**.

Then go to **System Settings → Keyboard → Keyboard Shortcuts → Input Sources** and turn off both shortcuts. Otherwise `Ctrl + Space` switches back to the Mac layout by accident.

**4. Load the configuration**

> This replaces your current Karabiner configuration. If you have your own, save a copy of `~/.config/karabiner/karabiner.json` first.

Run in the Terminal:

```bash
mkdir -p ~/.config/karabiner && curl -fsSL -o ~/.config/karabiner/karabiner.json "https://raw.githubusercontent.com/denissteinhorst/windows-user-on-a-mac/main/karabiner-elements-cfg/karabiner.json"
```

- `mkdir -p …` makes sure the Karabiner config folder exists. If it already exists, nothing happens.
- `curl … -o …` downloads the configuration from this repo into that folder. Karabiner-Elements loads it automatically.

Done! 🎉

## What you get

| Key | works like |
| --- | --- |
| `Ctrl` | `Ctrl` |
| `Cmd` (left) | `Alt` |
| `Cmd` (right) | `AltGr` |
| `Option` | `Windows` key |

| Hotkey | does |
| --- | --- |
| `Ctrl + C / V / X / Z / A` | copy, paste, cut, undo, select all |
| `Alt + Tab` / `Ctrl + Tab` | switch apps / tabs |
| `Alt + Q` | quit app |
| `Ctrl + Backspace` | delete word |
| `Ctrl (+ Shift) + ← / →` | jump (select) word by word |
| `Ctrl + Alt + Del` | Activity Monitor |
| `Win + R` / `Win + Tab` | Terminal / Mission Control |
| `F5` | reload website |

**RustDesk:** If you control a Windows or Linux PC via [RustDesk](https://rustdesk.com/), your keyboard behaves there like a normal PC keyboard. Nothing to set up. Just keep RustDesk's option to *swap Control and Command* turned off.

## Help

- **The layout doesn't show up:** Restart your Mac.
- **`~` becomes `±`:** macOS switched back to the Mac layout. Check step 3.
- **Nothing works after a Karabiner update:** Since version 17, you need to enable *Karabiner-Elements Privileged Daemons v3* under **Background App Activity** in System Settings.

## Contact

Denis Steinhorst - hello@steinhorst.dev · Ideas and pull requests are welcome!

Keyboard layout created with [Ukelele](https://software.sil.org/ukelele/).
