# Windows Boot Context Menu Tweaks

Registry tweaks that add **Safe Mode** and **Boot to BIOS (UEFI firmware)** entries to the Windows desktop right-click menu.

On Windows 11 these entries show up under **Show more options** (or Shift + right-click).

## What's included

| File | What it does | Download |
| --- | --- | --- |
| `Add Safe Mode Context Menu.reg` | Adds a **Safe Mode** submenu with four options: Normal Mode, Safe Mode, Safe Mode with Networking, Safe Mode with Command Prompt | [Download](https://sugarbutterbuns.github.io/windows-boot-context-menu/Add%20Safe%20Mode%20Context%20Menu.reg) |
| `Remove Safe Mode Context Menu.reg` | Removes the Safe Mode submenu | [Download](https://sugarbutterbuns.github.io/windows-boot-context-menu/Remove%20Safe%20Mode%20Context%20Menu.reg) |
| `Boot to UEFI Firmware Settings Add to Top.reg` | Adds **Boot to BIOS** at the top of the menu | [Download](https://sugarbutterbuns.github.io/windows-boot-context-menu/Boot%20to%20UEFI%20Firmware%20Settings%20Add%20to%20Top.reg) |
| `Boot to UEFI Firmware Settings Add to Bottom.reg` | Adds **Boot to BIOS** at the bottom of the menu | [Download](https://sugarbutterbuns.github.io/windows-boot-context-menu/Boot%20to%20UEFI%20Firmware%20Settings%20Add%20to%20Bottom.reg) |
| `Boot to UEFI Firmware Settings - Remove.reg` | Removes the Boot to BIOS entry | [Download](https://sugarbutterbuns.github.io/windows-boot-context-menu/Boot%20to%20UEFI%20Firmware%20Settings%20-%20Remove.reg) |

## How to use

1. Click **Download** next to the `.reg` file you want.
2. Double-click it and accept the prompts to merge it into the registry.
3. Right-click the desktop to see the new entry.

To undo, run the matching **Remove** file.

## How it works

Each menu item runs an elevated command prompt (you get a UAC prompt) and then **restarts immediately**. Save your work first.

**Safe Mode menu** (uses `bcdedit` on the `{current}` boot entry):

- **Restart in Normal Mode**: deletes `safeboot` and `safebootalternateshell`, then restarts.
- **Restart in Safe Mode**: sets `safeboot minimal`, then restarts.
- **Safe Mode with Networking**: sets `safeboot network`, then restarts.
- **Safe Mode with Command Prompt**: sets `safeboot minimal` and `safebootalternateshell yes`, then restarts.

> **Important:** The Safe Mode options stick. Windows keeps booting into Safe Mode until you choose **Restart in Normal Mode** from the same menu (or run `bcdedit /deletevalue {current} safeboot` as admin).

**Boot to BIOS** runs `shutdown /r /f /t 0 /fw`, which restarts straight into your UEFI firmware settings. It only works on UEFI systems; legacy BIOS/CSM systems will show an error instead.

## Requirements

- Windows 10 or 11
- Administrator rights (to merge the files and to approve the UAC prompt)

## License

[MIT](LICENSE)
