# Tasmota AI Coding Assistant Instructions

## Architecture Overview

Tasmota is a modular, event-driven firmware for ESP8266/ESP32 devices using PlatformIO. It follows a **driver/sensor callback pattern** where functionality is split into discrete modules that respond to lifecycle functions.

### Core Module System

**Three primary module types:**
1. **Drivers** (`xdrv_##_name.ino`): Hardware control, communication, UI (Web, MQTT, Console)
2. **Sensors** (`xsns_##_name.ino`): Data acquisition from peripherals
3. **Features** (`xlgt_##_light.ino`, `xnrg_##_energy.ino`, etc.): Specialized functionality

**Critical callback system:**
- All modules implement `Xdrv##()` or `Xsns##()` functions receiving function codes
- Functions like `FUNC_INIT`, `FUNC_EVERY_SECOND`, `FUNC_JSON_APPEND` trigger module-specific code
- Invoked via `XdrvCall()` and `XsnsCall()` from main loop in [support_tasmota.ino](tasmota_support/support_tasmota.ino)

## Developer Workflows

### Build and Test
```bash
# Build via PlatformIO (default: tasmota-4M)
platformio run --environment tasmota-4M

# Target ESP32 variants
platformio run --environment tasmota32  # Full ESP32
platformio run --environment tasmota32c3  # ESP32-C3 variant
```

**Configuration:**
- Use `tasmota/user_config_override.h` (copy from `user_config_override_sample.h`)
- Set feature flags with `-DUSE_FEATURE_NAME` in `platformio_override.ini`
- Conditional compilation: `#ifdef USE_FEATURE_NAME` guards all optional code

### Key Development Files
- `tasmota/tasmota.ino` - Main entry point (imports all modules)
- `tasmota/include/tasmota_globals.h` - Global variables and function prototypes
- `.doc_for_ai/FOR_DEVELOPERS.md` - Comprehensive driver/sensor templates

## Project-Specific Patterns

### Sensor Driver Pattern (Most Common)
```c
#ifdef USE_MY_SENSOR
#define XSNS_XX XX  // Unique ID (1-127)

bool my_detected = false;
uint8_t my_address = 0;

void MyDetect(void) {
  if (my_detected) return;
  // I2C: Check with I2cValidRead8(), mark with I2cSetActiveFound()
  if (I2cValidRead8(&id, addr, REG)) {
    my_detected = true;
    I2cSetActiveFound(addr, "MyName");
  }
}

void MyEverySecond(void) {
  if (!my_detected) return;
  // Read sensor, update global variables
}

void MyShow(bool json) {
  if (!my_detected) return;
  if (json) {
    ResponseAppend_P(PSTR(",\"MySensor\":{\"Value\":%d}"), value);
  } else {
    WSContentSend_PD(HTTP_SNS_TEMP, "MySensor", temperature);
  }
}

bool Xsns##(uint32_t function) {
  switch(function) {
    case FUNC_INIT: MyDetect(); break;
    case FUNC_EVERY_SECOND: MyEverySecond(); break;
    case FUNC_JSON_APPEND: MyShow(1); break;
    case FUNC_WEB_SENSOR: MyShow(0); break;
  }
  return false;
}
#endif
```

**Key details:**
- Always check `if (my_detected)` before operations in callbacks
- Use `ResponseAppend_P()` (not `Response_P()`) to append JSON
- I2C sensors use `I2cValidRead8()` for detection and `I2cSetActiveFound()` to register

### Example: xsns_69_opentherm_protocol.ino Analysis
- Uses **command table pattern**: Array of `OpenThermCommand` structs with function pointers
- Three per-command functions: `make_request()`, `parse_response()`, `append_telemetry()`
- Union-based flexible result storage (`ResponseStorage`)
- State machine for request cycling with retry logic
- Demonstrates advanced state management beyond simple sensor reads

### Response/Telemetry Patterns

**JSON Output (MQTT, Web API):**
```c
// Append to existing response
ResponseAppend_P(PSTR(",\"Sensor\":{\"Temp\":%d,\"Humid\":%d}"), temp, humid);

// Web UI output
WSContentSend_PD(HTTP_SNS_TEMP, "Label", temperature);
```

**Logging:**
```c
AddLog(LOG_LEVEL_INFO, PSTR("[TAG]: Message with %d"), value);
AddLog(LOG_LEVEL_ERROR, PSTR("[TAG]: Error occurred"));
```

## Integration Points

### I2C Sensor Discovery
- Call `I2cValidRead8(result_ptr, address, register)` - returns bool if device responds
- Always call `I2cSetActiveFound(address, "DeviceName")` on successful detection
- Prevents address conflicts; check `I2cActive(addr)` first if needed

### MQTT Integration
- Sensor data appears automatically via `FUNC_JSON_APPEND` callback
- Commands via `FUNC_COMMAND_SENSOR` in sensor's Xsns function
- Topic: `tasmota/stat/HOSTNAME/SENSOR` (JSON payload)

### Settings Management
- Global `Settings` structure holds persistent config
- Access via `Settings->field_name` (defined in `include/tasmota_types.h`)
- Changes persist to EEPROM/NVS automatically

### GPIO/Hardware Template System
- Device templates (JSON) define GPIO assignments at compile-time
- Sensors/drivers access GPIO state via global functions
- No manual GPIO initialization needed—framework handles mapping

## Code Conventions

**Naming:**
- Function prefix from module name: `sns_opentherm_*`, `drv_mqtt_*`
- Struct members with `m_` prefix (example: `m_flags`, `m_results` in opentherm.ino)
- Global module state: `module_detected`, `module_address`, `module_value`

**Memory Efficiency:**
- Use `PROGMEM` for constant strings and tables
- Minimize global state; prefer stack/local variables
- Use `char[XX]` fixed buffers, not dynamic allocation (limited RAM)
- Unions for flexible data storage when memory is tight (see opentherm example)

**Conditional Compilation:**
- Every optional feature wrapped in `#ifdef USE_FEATURE`
- Prevents code bloat on space-constrained ESP8266
- Build flags from `platformio.ini` or `user_config_override.h`

## Common Debugging

**Enable logging:**
```c
#define DEBUG_TASMOTA_CORE  // In user_config_override.h for verbose output
AddLog(LOG_LEVEL_DEBUG, PSTR("[MODULE]: Debug info"));
```

**Console/MQTT testing:**
```
// Get sensor status
Status 8

// List available sensors
Sensor

// Enable/disable sensor (requires restart)
SetSensor ##,1  // Enable
SetSensor ##,0  // Disable
```

**Check device template/GPIO:**
```
GPIO  // Shows current GPIO assignments
Template  // Lists available templates
Module  // Shows current module
```

## Build Optimization Tips

- Use `platformio run --environment tasmota-4M` for compact ESP8266 builds
- Disable unused drivers in `user_config_override.h` via `#undef USE_DRIVER`
- Check `platformio_tasmota_env.ini` for ESP8266 build flags
- ESP32 builds have more memory; use `tasmota32` or `tasmota32c3` environments

---

**Reference:** Comprehensive developer guide at `.doc_for_ai/FOR_DEVELOPERS.md`. For specific callback functions, see `include/tasmota.h` lines 433-454.
