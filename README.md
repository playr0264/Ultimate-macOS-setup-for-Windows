# Ultimate-macOS-setup-for-Windows

A collection of Windhawk mods, YASB configs and other fun things that make Windows look like macOS!

## YASB 3.0 theme

Needs **YASB 3.0** ([dev release](https://github.com/amnweb/yasb/releases/tag/dev)). It does not work with YASB 2.

### Fonts (install these first)
- **MacBarIcons**: `YASB-Theme/MacBarIcons.ttf` in this repo
- **SF Pro**: https://developer.apple.com/fonts/
- **JetBrainsMono Nerd Font**: https://www.nerdfonts.com/

Right-click each font and choose **Install for all users**.

### Apply the theme
Paste this into PowerShell. It backs up your current config, then installs the theme.

```powershell
$yasb = "$HOME\.config\yasb"
$zip = "$env:TEMP\yasb3-macos-theme.zip"
if (Test-Path $yasb) { Copy-Item $yasb "$yasb-backup-$(Get-Date -Format yyyyMMdd-HHmmss)" -Recurse }
Invoke-WebRequest "https://github.com/playr0264/Ultimate-macOS-setup-for-Windows/raw/main/yasb3-macos-theme.zip" -OutFile $zip -UseBasicParsing
Expand-Archive $zip -DestinationPath $yasb -Force
```

Then restart YASB.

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
