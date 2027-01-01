# Device Profiles (Draft)

**Status:** Proposal — not a stable specification.

## Purpose

Device profiles describe the default services and user experience for a class of hardware. They do not define separate operating systems or require a device to match only one category.

Profiles should be composable. A small home server with a screen, for example, could combine server and desktop capabilities.

## Initial profiles

### mobile

Potential features:
- Touchscreen interface and on-screen input.
- Battery and power management.
- Sensors and optional cellular modem support.
- Suspend and resume behavior.

### router

Potential features:
- Ethernet and Wi-Fi interface management.
- IP forwarding and routing.
- Firewall configuration.
- DHCP and DNS services.
- Headless operation and remote administration.

A router profile must not assume a display, keyboard, battery, or cellular modem. Wireless access-point support depends on the capabilities of the hardware and its Linux drivers.

### desktop

Potential features:
- Display server and graphical shell.
- Keyboard, pointer, audio, and common peripherals.
- Desktop applications and user session management.

### embedded

Potential features:
- Small service footprint.
- Device-specific input/output.
- Reduced storage and memory requirements.
- Configurable startup behavior.

### server

Potential features:
- Headless operation.
- Remote administration.
- Storage and network services.
- Monitoring and logging.

## Capability discovery

Profiles should consume a common capability inventory produced by the system foundation and hardware adaptation layer. Examples include:

- `display`
- `touch_input`
- `keyboard`
- `ethernet`
- `wifi_station`
- `wifi_access_point`
- `battery`
- `cellular_modem`
- `audio_output`
- `sensor_collection`

These names are illustrative and are not yet a stable API.

A profile must handle unavailable capabilities gracefully. For example, the router profile should not fail because `display` is absent.

## Configuration principles

- Profiles provide defaults; administrators can override them.
- Services declare the capabilities and dependencies they require.
- A missing optional capability should not prevent unrelated services from starting.
- Privileged operations must be restricted to appropriately authorized services.
- Profile changes should be explicit and diagnosable.

## Unresolved design decisions

- Configuration file syntax and location.
- How profile composition and conflict resolution work.
- Capability discovery implementation.
- Service manager integration.
- How profile changes are validated and rolled back.
