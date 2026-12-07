# GrowLauncher Changelog

Release notes are listed in version order. Re-release entries describe only the changes added on top of the referenced version.

## Version 6.1.45

**Requirements:** Growtopia must be updated to the latest version.

### Growtopia 5.39
- Auto Punch support for Winter Ghost
- ESP support for Winter Ghost
- Anti State

### Growtopia 5.38
- New Lua API: `fetch`
- Google Login: Chrome launch changes

## Version 7.0.10

**GrowLauncher Rebuild**

**Theme:** The Rare Owl

This release rebuilds the interface and the feature set based on user reports and feedback. The work started with native components and expanded into a full UI redesign.

### Features
- New GrowLauncher UI with customizable colors
- Smooth animations
- Username and role display in the in-game menu
- Public ScriptHub with upload, download, and custom encryption
- Redesigned layout
- Feature descriptions
- Autosave for important features
- Moderator exit
- Rebuilt feature algorithms
- New Lua Manager UI
- Custom script encryption in ScriptHub

### Planned
- 32-bit support
- Shortcuts
- Vend Finder
- Global Visual Clothes
- Visual Code integration
- Replay
- Visual Weather
- Auto Crime rebuild
- Voice collaboration with Genta
- ScriptHub key features

## Version 7.0.15

**Base update:** Growtopia V5.43

### Features
- Lua Editor
- Fullscreen launch option in Settings
- Pin Lua scripts in Settings
- ScriptHub source preview
- LuaReceiver for VS Code support

### Changes
- Added a safety delay for Automation
- Improved FindPath

### Fixes
- FindPath queue
- Out of storage error
- StartActivity error
- Blank screen on start

## Version 7.0.16

**Base update:** Growtopia V5.45

### Features
- Replay
- Shortcuts
- Show and hide the logo

### Changes
- Sub-header limited to 3 lines
- Project migrated to the latest NDK

### Fixes
- Blank screen fix, pending testing

### Notes
- The See Inside Chest feature has not been tested.

## Version 7.0.17

**Base update:** Growtopia V5.46

### Features
- Auto Replay Spammer

### Changes
- Antigravity and Antipunch now autosave

### Fixes
- Antipunch bug
- Trash Fish
- Minor bugs

## Version 7.0.18

**Base update:** Growtopia V5.47

### Changes
- Updated `items.dat` to version 26

### Fixes
- Bug found during testing

## Version 7.0.19

**Base update:** Growtopia V5.48

### Features
- Lua running information

### Fixes
- Bug found during testing

## Version 7.0.20

**Base update:** Growtopia V5.49

### Features
- Protect Packet, which validates packets before they are sent to the server

### Fixes
- Autoban issue, not tested
- Testing bug related to See Fruit
- Antigravity state
- Rare blank screen
- State reset when Autofarm starts
- Keyboard input
- Icons

## Version 7.0.21

**Base update:** Growtopia V5.50

### Features
- Deeplink handling for future releases
- Groundwork for upcoming features

### Changes
- Removed dummy logs
- Updated Java integration for Growtopia

### Fixes
- Offsets used during testing
- Testing bug

## Version 7.0.22

**Base update:** Growtopia V5.51

### Features
- Custom OpenGL launch configuration
- Version Spoofer
- Anti-miss support in Automation
- Improved Automation debug output

### Changes
- Smart delay for Autofarm and Automation
- Enhanced Autofarm
- Optimized Autofarm
- Autofarm now prevents false packets

### Fixes
- Antigravity causing connection errors
- Automation crash

## Version 7.0.23

**Base update:** Growtopia V5.51

Re-release of 7.0.22 with additional fixes.

### Changes
- Added smart delay option for Autofarm
- Added smart delay option for Automation

### Fixes
- Crash when loading Growtopia

## Version 7.0.24

### Changes
- Rolled back Autofarm features to the previous implementation

### Fixes
- Autofarm after disconnect
- Auto Splice now forces Anti-miss

## Version 7.0.25

### Features
- Automation from bottom

### Fixes
- Automation plant seed pickup
- Splice bug in Automation

## Version 7.0.26

**Base update:** Growtopia V5.52

### Notes
- A new feature has been delayed because it is still unstable.

## Version 7.0.28

**Base update:** Growtopia V5.54

### Features
- Login token support on Android and Windows
- New Lua API: `setLogin(platformID, mac, rid, wk, ltoken)`
- New Lua API: `setLoginEnabled(bool_state)`

### Changes
- Improved client handling to avoid connection errors

### Notes
- ScriptHub v2 has been delayed.

## Version 7.0.29

**Base update:** Growtopia V5.55

### Changes
- Restricted selected Lua APIs

### Fixes
- `platformID`
- Struct handling
- Preferences bug

### Known Issues
- Crash in dungeons

### Notes
- ScriptHub v2 has been delayed.

## Version 7.0.30

**Base update:** Growtopia V5.57

### Features
- RID setting
- MAC Manager in Settings

### Fixes
- `writeToLocal`
- MAC editing in Settings

### Known Issues
- Crash in dungeons

## Version 7.0.31

**Base update:** Growtopia V5.57

Re-release of 7.0.30 with additional fixes.

### Fixes
- `LogToConsole` crash
- `GetWorldName()`

### Known Issues
- Crash in dungeons

## Version 7.0.32

**Base update:** Growtopia V5.58

### Features
- New Lua API: `getPing()`
- New Lua API: `writeToLocal(filename, content, appendMode)`

### Fixes
- `writeToLocal`
- Lua panic handler
- Race condition during Lua execution
- Sleep loop crash
- Lua preferences folder

### Known Issues
- Crash in dungeons

## Version 7.0.33

**Base update:** Growtopia V5.59

### Features
- New FindPath logic

### Changes
- Refactored selected functions to match Growtopia behavior
- Lua optimization

### Fixes
- Google validation error
- Item picker button with long descriptions
- Lag during rendering
- Wrench mode when pulling "Dr."

### Known Issues
- Crash in dungeons
- Anti-lag canvas is not cleared to blank

## Version 7.0.34

**Base update:** Growtopia V5.59

### Fixes
- Crash when logging in
- ImGui crash
- Missing sound

### Known Issues
- Anti-lag remains unstable

## Version 7.0.36

**Base update:** Growtopia V5.61

### Features
- GTPS Login support
- Custom Hosts
- SSL bypass and custom CA certificate path
- Bind and unbind features to commands
- Command control, including disabling mod commands
- Main screen layout
- Item hash conflict detector

### Fixes
- `SendVariant` now always uses the local net ID
- Visual invisibility bug
- Skipped item updates
- Login UX
- Crash on startup
- Auto Splice

## Version 7.0.37

**Base update:** Growtopia V5.61

Re-release of 7.0.36 with an additional Google Login fix.

### Fixes
- Google Login

## Version 7.0.38

**Base update:** Growtopia V5.61

### Features
- Tile Select center option
- Autosave support for features
- New Lua hook for world type changes
- ScriptHub encryption v2
- Presets
- Visual Weather
- Script security prompt before sending drop or trash dialogs

Example hook handler:

```lua
function OnSendPacketRawType(type, pkt, size)
  local value = string.unpack("<i4", pkt:Read(4))
  -- timer = 8
  pkt:SetOffset(0)
  pkt:Write(string.pack("<i4", 10))
  -- timer = 10
end
```

### Fixes
- Keyboard input on emulators
- Skip update
- 1 lb fish catch
- Login error messages
- Visual Weather
- Growtopia not installed handling
- OnVariant on GTPS

### Fixes from Testing
- Lua deadlock
- Tile center marker "P"

## Version 7.0.39

**Base update:** Growtopia V5.62

### Features
- Minimize
- Minimize with screen

### Fixes
- Autosave bug
- Keyboard bug
- Player struct

### Known Issues
- Minimize with screen does not show the player

### Notes
- MCP features are available to developers only for now.

## Version 7.0.40

**Base update:** Growtopia V5.62

### Features
- Upload Protection
- Lua GLCM Runner

### Changes
- `addCategory` and `addIntoModule` are now thread-safe
- Script security improvements