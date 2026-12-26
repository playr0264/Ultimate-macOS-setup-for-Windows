# Ultimate-macOS-setup-for-Windows

A collection of Windhawk mods, YASB configs and other fun things that make Windows look like macOS!

## YASB 3.0 theme (macOS Golden Gate style)

Needs **YASB 3.0** ([dev release](https://github.com/amnweb/yasb/releases/tag/dev)). It does not work with YASB 2.

### Features
- Menu bar with app menus, status icons and pinnable tray apps
- Control Center with Wi-Fi and Bluetooth panels
- Notification Center with calendar and weather widgets
- Liquid glass style with continuous corners
- Battery, sound and Focus menus

### Step 1: install SF Pro
1. Download **SF Pro** from https://developer.apple.com/fonts/ (you get a `.dmg` file).
2. Open it with [7-Zip](https://www.7-zip.org/) and keep opening the files inside (`.pkg`, then `Payload`) until you reach the folder with the fonts.
3. Select the font files, right-click and choose **Install for all users**.

### Step 2: install WacOS
Install [WacOS](https://github.com/renzyxreal/WacOS) by renzyxx and start it at least once. The theme uses it to build the icons from your own SF Pro font.

### Step 3: install YASB 3.0
Install the [dev release](https://github.com/amnweb/yasb/releases/tag/dev) and start it once.

### Step 4: apply the theme
Paste this into PowerShell. It backs up your current config, installs the theme and builds the icons.

```powershell
$yasb = if ($env:YASB_CONFIG_HOME) { $env:YASB_CONFIG_HOME } else { "$HOME\.config\yasb" }
$zip = "$env:TEMP\yasb3-macos-theme.zip"
if (Test-Path $yasb) { Copy-Item $yasb "$yasb-backup-$(Get-Date -Format yyyyMMdd-HHmmss)" -Recurse }
Invoke-WebRequest "https://github.com/playr0264/Ultimate-macOS-setup-for-Windows/raw/main/yasb3-macos-theme.zip" -OutFile $zip -UseBasicParsing
Expand-Archive $zip -DestinationPath $yasb -Force
powershell -NoProfile -ExecutionPolicy Bypass -File "$yasb\widgets\icons.ps1"
yasbc reload
```

You should see `Iconen gemaakt.` (Dutch for "icons created").

### Step 5: set your weather location
The default is Tokyo. Replace `Amsterdam` with your city:

```powershell
$city = "Amsterdam"
$yasb = if ($env:YASB_CONFIG_HOME) { $env:YASB_CONFIG_HOME } else { "$HOME\.config\yasb" }
$file = "$yasb\widgets\MacStatus\Widgets.qml"
[IO.File]::WriteAllText($file, ([IO.File]::ReadAllText($file) -replace 'string city: "[^"]*"', "string city: `"$city`""))
yasbc reload
```

### How to use
- **Control Center:** click the two-switches icon. Click the Wi-Fi or Bluetooth name to open its panel.
- **Notification Center:** click the date and time.
- **Pin a tray app:** open `>>` and Alt+click an icon.
- **Reorder status icons:** Ctrl+drag.

### Troubleshooting
| Problem | Fix |
| --- | --- |
| Icons are missing | Check that SF Pro is installed and WacOS has been started once, then run `icons.ps1` again (step 4). |
| Wi-Fi list is empty | Turn on location services: **Settings > Privacy & security > Location**. |
| The bar does not show | Run `yasbc start`, then check `yasbc log`. |
| `Failed to read response. Err: 109` | Usually harmless. If the bar is gone, run `yasbc start`. |

### Go back to your old config
Every install makes a folder named `yasb-backup-<date>` next to your `yasb` folder. Delete `yasb` and rename the backup to `yasb`.

## Windhawk mods

- MacOS Style Dock (turn on refraction in the settings, the rest is default)
- macOS Volume & Brightness HUD
- Windows Aero Glass
- Better file sizes in Explorer details
- Change More Fonts
- Custom Window Corner Radius
- Customize Windows notifications placement
- GPU-accelerated explorer.exe list and grid views
- Hyprland Windows
- MacOS Minimize Animation
- Pointer Afterimage Motion Blur
- Resource Redirect
- Rounded Selection Rectangle
- Smooth Virtual Desktop Switching
- Uninstall Here
- Virtual Desktop Swipe Taskbar Fix
- Windows 11 File Explorer Styler
- Windows 11 Start Menu Styler
