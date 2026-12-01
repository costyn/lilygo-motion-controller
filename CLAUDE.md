# Claude Code Session Notes

**Read `AGENTS.md` first.** It covers PR title rules (they drive releases), the builds to run before opening a PR, and the SPIFFS space limit.

## Project Overview
LilyGo Motion Controller - Modular wireless stepper motor controller for LilyGo T-Motor hardware with TMC2209 driver and MT6816 encoder.

## Implementation Status: ✅ COMPLETE + HIGH PRIORITY FEATURES ADDED

### ✅ Completed Tasks (Core System)
1. **Modular Architecture Implementation** - Clean separation into Configuration, MotorController, LimitSwitch, and WebServer modules
2. **Factory-Accurate Hardware Initialization** - TMC2209 and MT6816 setup matching manufacturer's example exactly
3. **FreeRTOS Task Structure** - InputTask, WebServerTask and ClosedLoopTask on Core 0, `loop()` alone on Core 1
4. **Library Conflict Resolution** - Fixed ESPAsyncWebServer compatibility by switching to maintained `ESP32Async/ESPAsyncWebServer` repository
5. **WebServer Integration** - WiFiManager + WebSocket + REST API fully functional
6. **Build Success** - Final build: RAM 16.0%, Flash 83.1%

### ✅ High Priority Features Added (September 2025)
7. **mDNS Support** - Device accessible via `http://lilygo-motioncontroller.local/` with automatic service discovery
8. **Debug Serial WebSocket Stream** - Real-time debugging via `/debug` WebSocket endpoint with browser console integration
9. **Unified Logging System** - LOG_ERROR/WARN/INFO/DEBUG macros with consistent timestamp format: `[HH:MM:SS.mmm] [LEVEL] [FUNCTION]: message`
10. **WebSocket Command Logging** - All incoming commands logged to serial/debug stream with backward compatibility for `"cmd"` and `"goto"` fields
11. **Unit Testing Framework** - Native cross-platform tests for MotorController calculation functions (20 tests passing)

### ✅ CI/CD Pipeline (October 2025)
12. **GitHub Actions Workflow** - Automated build and release pipeline in `.github/workflows/build.yml`
   - Runs on every push to `main` (and on `v*` tags, which only build). Pull requests run only `Test Suite`, which does not build firmware or SPIFFS
   - Builds firmware for `pico32` environment
   - Builds SPIFFS filesystem image
   - semantic-release (`.releaserc.json`) publishes a GitHub Release from `main` when a commit title starts with `feat:` (minor), `fix:`/`perf:`/`refactor:`/`revert:` (patch). Other titles, including GitHub's default merge titles, release nothing. Artifacts:
     - `lilygo-motion-controller-v1.0.0.bin` (firmware)
     - `spiffs-v1.0.0.bin` (web interface)
     - `checksums.txt` (SHA256 hashes)
   - PlatformIO package caching for fast subsequent builds (~1-3 minutes)
   - Free tier: Unlimited minutes for public repositories
   - **Usage**: merge to `main` with a conventional commit title (squash-merge and set the title). Pushing a tag by hand does not publish a release

### ✅ WebApp Features (October 2025)
13. **Continuous Jog Controls** - Press-and-hold buttons for smooth continuous movement
   - Backend `jogStart`/`jogStop` commands for true continuous motion
   - Ref-based state tracking to prevent spurious stops
   - Mouse and touch event support with leave detection
   - `stopGently()` method that doesn't trigger emergency flag
14. **Motor Configuration UI** - Settings dialog for motor parameters
   - Max Speed: 100-50,000 steps/sec with real-time validation
   - Acceleration: 100-200,000 steps/sec² with real-time validation
   - StealthChop mode toggle (Quiet vs Powerful)
   - Freewheel After Movement toggle (Hold position vs spin freely)
   - Read-only limit position display
   - Changes auto-saved to ESP32 NVRAM
   - Motor-agnostic ranges accommodate different hardware
15. **Speed Slider Enhancement** - Replaced percentage input with actual speed values
   - Direct steps/sec control (100 to maxSpeed)
   - Dynamic range based on current configuration
   - Touch-friendly slider interface
16. **Backend Validation System** - Safety limits enforced on all inputs
   - Constants: MIN/MAX_SPEED (100-50,000), MIN/MAX_ACCELERATION (100-200,000)
   - Clamping behavior (not rejection) for better UX
   - Warning logs when values are adjusted
   - Protects against WebSocket, REST API, and internal calls
17. **REST API Cleanup** - Simplified to read-only monitoring
   - Removed all POST control endpoints (move, stop, reset, config)
   - Kept GET endpoints for status and config monitoring
   - WebSocket established as single control interface
   - Saved 2KB flash memory

### ✅ Bug Fixes & Optimizations (October 2025)
18. **Motor Buzzing Fix** - Eliminated buzzing when motor holds position
   - Root cause: `stepper->run()` called continuously even when motor at target position
   - Solution: Only call `run()` when `distanceToGo() != 0`
   - Result: Silent operation in hold mode, no excessive heating
19. **TMC2209 Mode Switching Fix** - Automatic StealthChop/SpreadCycle switching now works
   - Root cause: `motorSpeed` variable never assigned (always 0)
   - Solution: Use `abs(stepper->speed())` for actual commanded speed
   - Enhanced logging shows speed and percentage during transitions
20. **Freewheel Configuration** - Unified behavior across all movement types
   - Added `freewheelAfterMove` boolean to Configuration with NVRAM persistence
   - Simple state machine detects movement completion
   - Applies consistently to jog, slider, and quick position commands
   - Emergency stop always freewheels (safety override)
   - Default: disabled (motor holds position for backward compatibility)
21. **Hardware Interrupt Limit Switches** - Instant response instead of 100ms polling delay
   - Replaced OneButton polling with ESP32 hardware interrupts (`attachInterrupt`)
   - ISR sets pending flag only (minimal work), update() handles logging/NVRAM/WebSocket
   - No debounce in ISR (safety-first: react immediately to any trigger)
   - Response time: microseconds instead of up to 100ms
   - FreeRTOS-safe: All slow operations moved to InputTask context
22. **LimitSwitch Architecture Refactor** - Single Responsibility Principle applied
   - Changed from one class managing two switches to two instances of single-switch class
   - Before: `LimitSwitch limitSwitch(21, 22)` with parallel `switch1`/`switch2` logic
   - After: `LimitSwitch minLimitSwitch(21)` + `LimitSwitch maxLimitSwitch(22)`
   - Eliminated code duplication and improved scalability
   - Static ISR routing array supports multiple instances automatically
23. **Simplified Safety Checks** - Removed redundant limit switch checks
   - All movement commands now check only `!motorController.isEmergencyStopActive()`
   - Limit switch triggers always call `emergencyStop()`, so checking emergency flag is sufficient
   - Cleaner code, single source of truth for "can motor move?"

### ✅ Closed-Loop Control (November 2026)
24. **Encoder supervision** - `ClosedLoopController` reads the MT6816 at 200Hz on Core 0, stops on a stall (500 steps of error) and corrects lost steps at the end of a move (48 or more), with an emergency stop after 3 failed attempts. It never steers a running move
25. **Calibration required after boot** - MIN is position 0, limits survive only as travel, and movement is refused until calibrated. Switch presses correct the position instead of rewriting limits. Rigs without switches use Set Min Here and Set Max Here
26. **Core 1 is reserved for `loop()`** - Web tasks and AsyncTCP run on Core 0, because any pause in `loop()` stops step pulses. Don't log or use UART there during a move
27. **Chopper mode** - Chosen per move from the requested speed: StealthChop up to 10,000 steps/sec, SpreadCycle above it. Never change it during a move: that bumped audibly, and speeds near a handover ground. SPREAD pin is LOW, unlike the factory example, because HIGH inverts `en_spreadCycle`. Only ClosedLoopTask uses the UART after startup
28. **Open loop** - The Encoder Fitted setting turns off all encoder reading, for motors with no rear magnet. Motor Current is a setting, default 400 mA so an unknown motor is never overdriven. Before calibration, jogging runs at Slow Speed so limits can be set on any rig
29. **Limits** - Speed 100-50,000, acceleration 100-200,000 steps/sec². Open tech debt is tracked in TODO.md
30. **Patterns** - `PatternRunner` runs lists of segments from InputTask, so they carry on with no browser. Each segment moves to a % of travel by duration or % of Max Speed, with a trapezoid ramp worked out per move (`PatternPlan.h`, native-tested), then holds at least 500ms so the encoder can check the move. Presets and patterns are one JSON program in NVRAM. Min-max cycling is a pattern too. Any other move or stop ends a pattern, but a switch at the end a move is heading for doesn't, because calibrated limits sit on the switches
31. **SPIFFS is full** - `min_spiffs.csv` gives SPIFFS only 128 KB and the web app uses nearly all of it. Whether a near-full image builds depends on the order files are written, so a build that passes on one machine can fail in CI. The home screen icon is served from firmware flash (`src/modules/WebServer/IconPng.h`, route `/icon.png`) for this reason. Before adding anything to `data/`, either serve it from flash or move to a partition table with a bigger SPIFFS (needs one USB flash per board, OTA cannot change partitions)

## Key Technical Details

### Library Dependencies (platformio.ini)
```ini
lib_deps =
    AccelStepper
    TMCStepper
    OneButton  ; Still used by ButtonController (debug buttons)
    tzapu/WiFiManager
    ESP32Async/ESPAsyncWebServer  # CRITICAL: Use maintained repository
    ayushsharma82/ElegantOTA
    bblanchon/ArduinoJson

# NOTE: LimitSwitch module uses native ESP32 hardware interrupts (no OneButton)

build_flags =
    -std=c++14
    -Wno-pragmas
    -Wno-format
    -DELEGANTOTA_USE_ASYNC_WEBSERVER=1

# Native test environment added
[env:native]
platform = native
test_ignore = test_embedded
build_src_filter = -<*>  # No ESP32 source files needed for tests
build_flags = -DUNIT_TEST -DUNITY_INCLUDE_DOUBLE
```

### High Priority Features Technical Implementation

#### mDNS Configuration
```cpp
// Device naming (configurable via defines)
#define DEVICE_NAME "LilyGo-MotionController"
#define DEVICE_HOSTNAME "lilygo-motioncontroller"

// Auto-initialized after WiFi connection
mdns_hostname_set(DEVICE_HOSTNAME);
mdns_service_add(DEVICE_HOSTNAME, "_http", "_tcp", 80, NULL, 0);
```

#### Debug WebSocket Architecture
```cpp
// Separate WebSocket endpoints
AsyncWebSocket ws("/ws");        // Main control interface
AsyncWebSocket debugWs("/debug"); // Debug output stream

// Real-time debug streaming (no circular buffer to prevent flooding)
void broadcastDebugMessage(const String& message) {
    if (debugWs.count() > 0) {
        debugWs.textAll(message);
    }
}
```

#### Unified Logging System
```cpp
// Available log levels
LOG_ERROR("Critical error: %s", errorMessage);
LOG_WARN("Warning: limit switch triggered at position %ld", position);
LOG_INFO("Motor started, moving to position: %ld", targetPos);
LOG_DEBUG("TMC mode switched to %s", useStealthChop ? "StealthChop" : "SpreadCycle");

// Output format: [HH:MM:SS.mmm] [LEVEL] [FUNCTION]: message
// Dual output: Serial console + debug WebSocket stream
```

#### WebSocket Command Compatibility
```cpp
// Supports both new and legacy command formats
{"command": "move", "position": 1000, "speed": 50}  // New format
{"cmd": "goto", "position": 1000, "speed": 50}     // Legacy format (webapp)
```

### Critical Include Order (WebServer.h)
```cpp
#include <WiFiManager.h>  // MUST be included BEFORE ESPAsyncWebServer.h
#include <ESPAsyncWebServer.h>
```

### Hardware Pin Mapping
- **TMC2209**: EN=2, STEP=23, DIR=18, UART_RX=26, UART_TX=27
- **MT6816**: CS=15, CLK=14, MISO=12, MOSI=13
- **Limits**: Switch1=21, Switch2=22
- **Debug Buttons**: BTN1=36, BTN2=34, BTN3=35
- **LED Sequence**: iStep=25, iDIR=32, iEN=33 (diagnostic only)

### Factory Code Compliance
The `factory-example.cpp` provided by user was used as reference to ensure:
- Exact TMC2209 register initialization sequence
- Proper LED initialization sequence (ledcSetup/ledcAttachPin/ledcWrite pattern)
- MT6816 SPI communication protocol
- Pin configuration and timing

### Module Architecture

```
src/modules/
├── Configuration/     # ESP32 Preferences, motor settings, limit positions
├── DebugConsole/     # Serial logging is sent over websocket to a text field for display
├── MotorController/   # TMC2209 + MT6816, factory-accurate initialization
├── ClosedLoopController/ # Encoder tracking, stall stop, lost-step correction
├── LimitSwitch/      # Interrupt-driven switches, position capture
└── WebServer/        # WiFiManager, WebSocket, REST API
```

### FreeRTOS Task Design
- **main loop()**: High-frequency motor control (motorController.update())
- **InputTask**: Button handling, limit switch events (100ms)
- **ClosedLoopTask**: Encoder reading and position supervision (5ms, priority 12)
- **WebServerTask**: WebSocket cleanup, ElegantOTA handling (50ms)

## Known Issues & Solutions

### ❌ Library Compatibility Issue (RESOLVED)
**Problem**: Original `mathieucarbou/ESPAsyncWebServer` had const-correctness conflicts with newer AsyncTCP
**Solution**: User switched to maintained `ESP32Async/ESPAsyncWebServer` repository

### ArduinoJson API Updates
- Replaced deprecated `StaticJsonDocument<N>` with `JsonDocument`
- Replaced `doc.containsKey()` with `doc["key"].is<Type>()`

### Missing Methods Added
- **Configuration**: `getMinLimit()`, `getMaxLimit()` methods
- **LimitSwitch**: `isMinTriggered()`, `isMaxTriggered()` convenience methods
- **MotorController**: `isMoving()`, `isEmergencyStopActive()` for WebServer integration


### WebSocket Protocol
- Connect to `/ws`
- Commands: `{"command": "move", "position": N, "speed": N}`
- Responses: Status broadcasts, position updates

## User Feedback & Requirements

### Original User Requirements (requirements.md)
- ✅ Modular/hierarchical architecture (explicitly requested: "don't put everything in main.cpp")
- ✅ WebSocket control interface
- ✅ WiFiManager integration (no hardcoded credentials)
- ✅ Limit switch position learning
- ✅ TMC2209 mode optimization
- ✅ Real-time position feedback
- ✅ OTA update capability
- ✅ SPIFFS web app serving

### User Comments During Development
- "please dont forget my requirement for a modular/hierarchical setup"
- "How can we ensure that the way the hardware is controlled is still the way inside the manufacturers example?" → Led to factory-example.cpp compliance
- Provided working ledflower project as reference for ESPAsyncWebServer integration patterns

## Testing Status

### ✅ Compilation Testing
- Minimal build (without WebServer): SUCCESS
- Full build (with WebServer): SUCCESS
- Memory usage within acceptable limits

## Development Notes

### Code Style Maintained
- Factory hardware initialization patterns preserved exactly
- Modern C++14 features where appropriate
- Consistent error handling and serial logging
- Real-time safety considerations for motor control

### Modular Design Benefits
- Easy to extend with new modules
- Clean dependency management
- Testable components
- Hardware abstraction maintained

## Future Session Preparation

### If Hardware Testing Reveals Issues
1. **Check TMC2209 communication**: UART diagnostic outputs available
2. **Verify encoder operation**: SPI transaction logging implemented
3. **Limit switch behavior**: Debouncing and trigger logic can be adjusted
4. **WiFi connectivity**: Full diagnostic logging available

### Potential Enhancements
1. **Web UI**: Static files served from SPIFFS (framework ready)
2. **Position Profiles**: Save/recall common positions
3. **Speed Ramping**: More sophisticated acceleration profiles
4. **Multi-motor Support**: Architecture supports expansion

### Library Management
- **CRITICAL**: Always use `ESP32Async/ESPAsyncWebServer` (not deprecated mathieucarbou version)
- ArduinoJson v7+ API patterns established
- WiFiManager include order is critical for compilation

## Session Success Metrics
✅ **Architecture**: Fully modular as requested
✅ **Hardware**: Factory-accurate initialization
✅ **Compilation**: Clean build, reasonable memory usage
✅ **Features**: All MoSCoW requirements implemented
✅ **User Satisfaction**: Requirements met, library conflicts resolved

**Status**: Ready for hardware deployment 🚀