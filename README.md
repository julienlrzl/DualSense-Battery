# DualSense Battery

**See your PS5 DualSense controller and SteelSeries Arctis Nova 7 headset battery in the Windows taskbar.** It looks and feels like a built-in Windows 11 flyout. It adds an in-game overlay, low-battery alerts, auto power-off and lightbar control for the controller.

One tiny `.exe` (~190 KB). No installer, no Steam, no drivers, no internet.

<p align="center">
  <img src="docs/flyout.png" width="380" alt="Flyout with a DualSense controller and an Arctis Nova 7 headset">
  &nbsp;
  <img src="docs/settings.png" width="380" alt="Settings page">
</p>

## Features

- **One taskbar icon per device.** The controller and the headset each get a battery ring. You can switch to a percentage or the Windows battery glyph instead. The icons follow your light/dark theme and turn soft orange when the battery is low.
- **Native-looking flyout.** Left-click an icon to open a Windows 11 panel with acrylic, rounded corners and the system animations. It shows one card per device:
  - a battery ring with the **estimated time left**, or the time until full while charging;
  - **Rename**, plus **Identify** (the controller flashes and rumbles) and **Turn off** for the controller.
- **SteelSeries Arctis Nova 7 headset.** Exact battery percentage, charging state and time left, read from the USB dongle. It works with or without SteelSeries GG running.
- **In-game overlay.** Hold the **PS button for 1 second** to see every device's battery on top of your game. It never steals focus from the game.
- **Low-battery alerts.** You get a Windows notification and the overlay. Controller alerts fire at 10% and 5%, and **the controller rumbles and flashes** so you notice it mid-game. Headset alerts fire at 15% and 5%.
- **Auto power-off over Bluetooth.** An idle controller is turned off after 10, 15, 30 or 60 minutes, or never. Idle means no buttons, sticks, triggers or touchpad.
- **Lightbar control.** Blue, dim, off, or **battery level**: the lightbar fades from blue to purple to red as the battery drains, and pulses orange when it's almost empty.
- **Multiple controllers.** Each one is recognized by its Bluetooth address, over USB or Bluetooth. Controllers you used recently stay listed, greyed out, with their last known level.
- **Learns your devices.** Time-left and charge-time estimates adapt to how fast your controller and headset actually drain and charge.
- **English and French.** The language follows Windows.

<p align="center">
  <img src="docs/overlay.png" width="106" alt="In-game overlay: controller, low controller and headset">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/flyout-light.png" width="380" alt="Light theme">
</p>

<p align="center">
  <img src="docs/tray-icons.png" alt="Tray icon styles (battery, percentage, ring), enlarged and at real size 16 to 32 px, dark and light taskbar">
</p>

## Download

1. Grab **`DualSenseBattery.exe`** from the [latest release](../../releases/latest).
2. Put it anywhere and run it. It starts with Windows by default, and you can turn that off in the settings.
3. Turn your controller or headset on: its icon appears in the taskbar.

Windows SmartScreen may warn you because the exe isn't code-signed. Click **More info → Run anyway**, or [build it yourself](#build-from-source) from the source in this repo.

**Requirements:**
- Windows 11. Windows 10 should work but without the acrylic look; this is untested.
- A **DualSense** controller over Bluetooth or USB. The **DualSense Edge** is detected too but is untested.
- Optional: a **SteelSeries Arctis Nova 7** headset with its USB dongle. Tested with the **Nova 7 Gen 2**. The other Arctis Nova 7 dongles known to [HeadsetControl](https://github.com/Sapd/HeadsetControl) are detected too but are untested.
- .NET Framework 4.8, which is already part of Windows 10 and 11.

## Usage

| Action | Result |
|---|---|
| Left-click an icon | Open the flyout |
| Right-click an icon | Quick menu: hide icons of devices that are off, Bluetooth settings, quit |
| Hold the PS button ~1 s | In-game overlay |
| ✏ on a card | Rename: **Enter** saves, **Esc** or a click elsewhere cancels |
| ⚙ in the flyout | Settings |
| Start menu → *DualSense Battery* | Reopen the flyout when the icons are hidden |

The in-game overlay works over borderless/windowed games. Like any overlay that isn't injected into the game, it can't appear over *exclusive* fullscreen.

## How it works

The app talks to the devices directly with Windows' own `hid.dll`. No driver or background service is involved.

**Controller.** The app reads its HID input reports about 10 times per second.
- **Battery:** the battery level and charging state are a byte in the full input report.
- **Bluetooth full reports:** over Bluetooth the controller only sends short reports until you request feature report `0x05` at the length the driver reports (547 bytes on Windows).
- **Lightbar and rumble:** these use output report `0x31` with a CRC32 over Bluetooth, or `0x02` over USB.
- **Power-off:** the app disconnects the controller from the Bluetooth radio, and the DualSense then shuts down by itself.

**Headset.** Every 10 seconds the app writes `0xB0` to the dongle's vendor interface (usage page `0xFFC0`). The reply carries the headset's link state, its battery percentage and whether it is off, charging or on battery. The app also picks up the same replies when SteelSeries GG asks for them.

Everything is in one C# file, [`src/DualSenseBattery.cs`](src/DualSenseBattery.cs), with WPF for the UI and Win32/DWM for the native look.

**Privacy:** the app makes no network connections and collects nothing. Settings are stored in `HKCU\Software\DualSenseBattery`. The log, a 48-hour battery history and the notification images are in `%LOCALAPPDATA%\DualSenseBattery`.

**Note:** if Steam Input or DS4Windows also controls the lightbar, the two apps may override each other's color.

## Build from source

No SDK needed: Windows already ships the C# compiler.

```bat
git clone https://github.com/julienlrzl/DualSense-Battery
cd DualSense-Battery
build.cmd
```

The result is `bin\DualSenseBattery.exe`. To render the screenshots in `docs/`, run `DualSenseBattery.exe --demo <scenario> <file.png>`.

## Uninstall

1. Right-click an icon → **Quit**.
2. Delete the exe.
3. Delete `%LOCALAPPDATA%\DualSenseBattery`.
4. Delete the *DualSense Battery* shortcut in the Start menu.
5. Optionally, delete the registry key `HKCU\Software\DualSenseBattery`. Turning off **Start with Windows** before quitting removes the startup entry.

## Credits

The card-and-ring layout was inspired by [sdsc-utils](https://github.com/LankyMoose/sdsc-utils). The Arctis Nova 7 battery protocol was documented by [HeadsetControl](https://github.com/Sapd/HeadsetControl). This project is not affiliated with Sony or SteelSeries. PlayStation and DualSense are trademarks of Sony Interactive Entertainment. SteelSeries and Arctis are trademarks of SteelSeries ApS.

## License

[MIT](LICENSE)
