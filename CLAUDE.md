# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**MouseMiles** is a local-first Windows desktop application that tracks mouse movement, clicks, and scrolling activity, displaying fun real-world distance comparisons (e.g., "You've traveled the equivalent of 500 bananas!"). Built with Python and Tkinter, it's designed to be privacy-focused with no internet connectivity or data collection.

### Current Version

**Active development**: `Source_v2/` (v2.0)
- `Source_v1/` is legacy code kept for reference
- Work in `Source_v2/` for all new development

## Development Commands

### Environment Setup

```bash
cd Source_v2

# Install dependencies
pip install -r requirements.txt
```

### Running the Application

```bash
# Run directly with Python
python main.py

# Or use the batch file
launch.bat
```

### Building Executable

```bash
# Build with PyInstaller (includes dependency installation)
build.bat

# The executable will be at: dist/MouseMiles_v2.exe
```

**Manual build**:
```bash
pyinstaller MouseMiles_v2.spec --clean
```

## Architecture

### Module Organization

MouseMiles follows a clean separation of concerns across 7 core modules:

**`main.py`** - Application entry point
- Initializes data storage and settings
- Creates and starts the mouse tracker
- Launches the Tkinter GUI
- Orchestrates the application lifecycle

**`config.py`** - Configuration and constants
- App metadata (name, version)
- Physical constants (DPI detection, pixel-to-distance conversion)
- File paths (tracker data, history, settings, custom capsules)
- Default settings structure
- Settings load/save operations

**`tracker.py`** - Mouse event tracking (background thread)
- Listens to mouse events via `pynput` (move, click, scroll)
- Converts pixel movement to physical distance using detected DPI
- Filters out teleport events (monitor switches, remote desktop jumps)
- Thread-safe counters for session and lifetime stats
- Idle detection (5-minute threshold)

**`storage.py`** - Data persistence layer
- `AtomicJsonFile`: Safe JSON write operations (tmp → rename, with .bak)
- `TrackerData`: Thread-safe lifetime counters (total pixels/clicks/scroll)
- `DailyHistory`: Per-day tracking for historical bar charts
- Automatic recovery from corrupted files via .bak fallback

**`capsules.py`** - Distance comparison system
- Built-in comparisons: LEGO studs, pencils, bananas, marathons, Everest, moon, etc.
- User-definable custom capsules (stored in `custom_capsules.json`)
- Formatting logic for imperial vs. metric units
- Progress percentage calculations

**`ui.py`** - Tkinter GUI
- Three-tab interface: Dashboard, History, Settings
- Dashboard: Real-time stats + progress bars for each capsule
- History: 7-day bar chart of daily activity
- Settings: Units toggle, notifications, always-on-top, custom capsules
- Window geometry persistence
- Auto-refresh loop (200ms) and autosave loop (5s)

**`notifications.py`** - Milestone system
- Predefined milestones (first steps, 100m, 1km, marathon, Everest, moon, etc.)
- Windows 10/11 toast notifications via `win10toast`
- Graceful degradation if toast library unavailable
- Thread-safe milestone tracking

### Data Flow

```
User moves mouse
    ↓
pynput listener (tracker.py)
    ↓
Filter teleports → Calculate distance → Update counters
    ↓
TrackerData (storage.py) - thread-safe writes
    ↓
Periodic autosave (5s) → tracker_v2.json (atomic write)
    ↓
GUI refresh (200ms) → Read latest data → Update display (ui.py)
    ↓
Check milestones → Fire notifications (notifications.py)
```

### Thread Safety Strategy

**Three threads run concurrently:**
1. **Main thread**: Tkinter GUI event loop
2. **Tracker thread**: `pynput` mouse listener (daemon)
3. **Tray thread**: System tray icon (if enabled)

**Thread-safe patterns used:**
- `threading.Lock` protects all shared state in `TrackerData` and `DailyHistory`
- Tracker thread only writes; GUI thread only reads
- Session counters use separate lock in `MouseTracker`
- Atomic file operations prevent corruption during concurrent writes

### DPI Awareness

**Critical for accuracy**: MouseMiles detects actual screen DPI to convert pixels to physical distance.

- Calls `SetProcessDpiAwareness(1)` on Windows
- Queries `GetDeviceCaps(hdc, LOGPIXELSX)` for actual DPI
- Falls back to 96 DPI if detection fails
- Formula: `pixel_pitch_mm = 25.4 / dpi`

Without DPI awareness, distance calculations would be wrong on high-DPI displays.

### Teleport Filtering

**Problem**: Monitor switches, remote desktop sessions, and window dragging cause huge coordinate jumps that aren't real mouse movement.

**Solution**: `TELEPORT_THRESHOLD_PX = 500`
- Any single movement > 500 pixels is ignored
- Prevents daily totals from being inflated by monitor jumps

## File Structure

### Source Code (Source_v2/)
- `main.py` - Entry point
- `config.py` - Configuration + DPI detection
- `tracker.py` - Mouse tracking logic
- `storage.py` - Persistent data management
- `capsules.py` - Distance comparisons
- `ui.py` - GUI implementation
- `notifications.py` - Milestone notifications
- `requirements.txt` - Python dependencies
- `MouseMiles_v2.spec` - PyInstaller build configuration
- `build.bat` - Automated build script
- `launch.bat` - Development launcher

### Data Files (created at runtime)
- `tracker_v2.json` - Lifetime counters (pixels, clicks, scroll)
- `history_v2.json` - Per-day historical data
- `settings_v2.json` - User preferences (units, window position, notifications)
- `custom_capsules.json` - User-defined distance comparisons

All data files are stored in the same directory as the executable (portable).

### Build Artifacts
- `build/` - PyInstaller temporary build files
- `dist/` - Final executable output

## Important Implementation Details

### Atomic File Saves

All JSON files use atomic write operations to prevent data corruption:
1. Write to `filename.tmp`
2. Copy existing `filename` to `filename.bak`
3. Rename `filename.tmp` to `filename`

If a save fails mid-operation, the `.bak` file can recover the previous state.

### PyInstaller Hidden Imports

The `.spec` file must explicitly collect `pynput` and `pystray` due to dynamic imports:
```python
pynput_datas, pynput_binaries, pynput_hiddenimports = collect_all('pynput')
pystray_datas, pystray_binaries, pystray_hiddenimports = collect_all('pystray')
```

`win10toast` is also added to `hiddenimports` for notification support.

### Session vs. Lifetime Tracking

**Lifetime counters** (`TrackerData`):
- Persisted to `tracker_v2.json`
- Never reset (unless user explicitly resets)
- Used for milestone calculations

**Session counters** (`MouseTracker._session_*`):
- Temporary, in-memory only
- Reset when app restarts
- Displayed in "This Session" widget

**Daily history** (`DailyHistory`):
- Tracks per-day totals
- Session deltas are added to today's entry on exit/autosave
- Powers the 7-day bar chart

### Custom Capsules

Users can define their own distance comparisons via the Settings tab:
- Name + distance in meters
- Stored in `custom_capsules.json`
- Displayed alongside built-in capsules on the Dashboard

Example: "Walk to Grandma's House" = 2500 meters

### Idle Detection

If no mouse movement for 5 minutes (`_idle_threshold = 300`):
- GUI shows "Idle" indicator
- Tracking continues (idle state is informational only)
- Useful for seeing when the user is away

## Design Constraints

### Privacy-First Architecture

- **Local-only**: All data stays on user's machine
- **No network**: Application never connects to the internet
- **No telemetry**: Zero analytics, tracking, or usage reporting
- **Portable**: Single executable + local JSON files

### User Control

- **Explicit reset**: Data is only cleared when user clicks "Reset All"
- **Always closeable**: Tray icon or window close exits cleanly
- **No background services**: Process terminates when window closes

### Windows-Specific

- DPI detection uses Windows APIs (`ctypes.windll`)
- Toast notifications use Windows 10/11 notification system
- PyInstaller builds target Windows PE32+ executables

## Version History Context

**v1.0** (`Source_v1/`):
- Basic mouse tracking
- Single-file architecture
- Limited capsule set

**v2.0** (`Source_v2/` - current):
- Modular architecture (7 files)
- Click and scroll tracking
- Daily history with bar chart
- Custom capsules
- Window position memory
- Atomic saves with backup
- Idle detection
- Improved thread safety

When making changes, work exclusively in `Source_v2/`. The v1 folder is kept for historical reference only.

## Dependencies

### Core Runtime
- `pynput>=1.7.6` - Mouse event listening
- `Pillow>=10.0.0` - Image support for tray icon
- `pystray>=0.19.4` - System tray integration

### Optional
- `win10toast>=0.9` - Windows toast notifications (gracefully degrades if missing)

### Build Tools
- `pyinstaller>=6.0` - Executable packaging

## Building for Distribution

When building a release:
1. Update `APP_VERSION` in `config.py`
2. Run `build.bat` to create fresh executable
3. Test `dist/MouseMiles_v2.exe` on clean Windows system
4. Executable is self-contained (no installation required)
5. Data files are created next to `.exe` on first run

The app is fully portable - users can copy the entire folder to a USB drive.
