# Stealth Moonlight

A modified version of [Moonlight Game Streaming](https://github.com/moonlight-stream/moonlight-qt) with **Screen Capture Exclusion** enabled.

## What Does This Do?

When you use this build, the Moonlight window becomes **invisible to screen capture software**. Instead of appearing as a black box, the window appears **completely transparent** (showing the desktop/wallpaper behind it).

### Affected Software:
- OBS Studio
- Zoom screen sharing
- Microsoft Teams screen sharing
- Discord screen sharing
- ScreenConnect / ConnectWise
- Any other software using standard Windows screen capture APIs

## Download

Download the latest portable build from the [Releases](https://github.com/ruffish/stealth-moonlight/releases) page, or use the pre-built files in the `stealth_moonlight` folder.

## Usage

1. Download/extract the `stealth_moonlight` folder
2. Run `Moonlight.exe` directly - no installation needed
3. The application runs in portable mode (settings saved in the same folder)

## Requirements

- **Windows 10 version 2004 (Build 19041) or later**
- Some older capture software may not respect the capture exclusion flag

## How It Works

This modification uses the Windows API `SetWindowDisplayAffinity()` with the `WDA_EXCLUDEFROMCAPTURE` (0x00000011) flag. This instructs Windows to exclude the window from all screen capture operations, making it appear transparent rather than as a black rectangle.

### Technical Details

The modification adds the following code to `app/main.cpp` after the QML window is created:

```cpp
#if defined(Q_OS_WIN32)
    QObject* rootObject = engine.rootObjects().first();
    if (rootObject) {
        QWindow* window = qobject_cast<QWindow*>(rootObject);
        if (window) {
            HWND hwnd = reinterpret_cast<HWND>(window->winId());
            if (hwnd) {
                SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE);
            }
        }
    }
#endif
```

## Building From Source

If you want to build this yourself:

### Prerequisites
- Windows 10/11
- Visual Studio 2022 with "Desktop development with C++" workload
- Qt 6.7+ SDK (MSVC 2022 64-bit)
- Git
- 7-Zip

### Build Steps

1. Clone the original Moonlight repository:
   ```bash
   git clone https://github.com/moonlight-stream/moonlight-qt.git
   cd moonlight-qt
   git submodule update --init --recursive
   ```

2. Apply the modification to `app/main.cpp`:
   - Add `#include <QWindow>` after the Windows.h include
   - Add the `WDA_EXCLUDEFROMCAPTURE` flag definition
   - Add the `SetWindowDisplayAffinity` call after `engine.load()`

3. Build using Qt Command Prompt:
   ```batch
   scripts\build-arch.bat release
   ```

4. Find your portable build in `build\deploy-x64-release\`

## Disclaimer

This is a modified version of Moonlight for personal/educational use. The original Moonlight project is licensed under GPLv3. Use at your own risk.

## Credits

- [Moonlight Game Streaming Project](https://github.com/moonlight-stream/moonlight-qt) - Original application
- Microsoft Windows API documentation for `SetWindowDisplayAffinity`

## License

This project is licensed under the GNU General Public License v3.0, the same license as the original Moonlight project.
