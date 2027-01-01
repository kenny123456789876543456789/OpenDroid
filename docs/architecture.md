# OpenDroid Architecture (Draft)

**Status:** Proposal — not a stable specification.

## Vision

OpenDroid is a modular operating system designed to adapt to different classes of hardware, including phones, tablets, desktops, servers, single-board computers, and network appliances such as Wi-Fi routers.

OpenDroid uses the **Linux kernel** with an independently developed userspace. It is not based on AOSP.

The system should not assume that every device has a screen, battery, keyboard, cellular modem, or even a human-facing interface.

## Architectural layers

1. **Hardware and firmware** — processor, memory, buses, radios, storage, and platform firmware.
2. **Linux kernel** — scheduling, memory management, device drivers, and core operating-system interfaces.
3. **System foundation** — early userspace, device discovery, logging, service supervision, and inter-process communication (IPC).
4. **Hardware adaptation** — discovers available devices and exposes capabilities through stable interfaces.
5. **System services** — networking, storage, permissions, power management, and other shared facilities.
6. **Device profile** — selects which services and user experiences are appropriate for a device.
7. **Application framework and applications** — optional user-facing and device-specific software.
8. **OPM and OPK** — package management and the proposed application package format.

The exact boundaries and APIs remain to be designed.

## Hardware-first, profile-driven design

OpenDroid should detect hardware capabilities rather than assume a fixed device category. Profiles provide sensible defaults, but individual capabilities can be enabled or disabled independently.

Initial profile proposals:

- **mobile:** touch interface, battery and power management, sensors, optional cellular support.
- **router:** wired and wireless networking, packet forwarding, firewall integration, DHCP and DNS services, headless administration.
- **desktop:** display, keyboard, pointer, desktop shell, and common peripherals.
- **embedded:** small footprint, limited services, and device-specific control.
- **server:** headless operation, remote administration, storage, and network services.

A profile is a configuration bundle, not a separate operating system. A device may combine profiles or use a custom configuration.

## Hardware adaptation

Hardware-specific code should be isolated behind documented interfaces wherever practical. OpenDroid should prefer existing Linux kernel drivers and standard Linux interfaces instead of duplicating driver work in userspace.

The adaptation layer should report capabilities such as:

- Display and input availability.
- Network interfaces and supported link types.
- Wireless radio availability.
- Storage devices and removable media.
- Battery and power-management support.
- Sensors and other peripheral devices.

Missing hardware must be treated as normal. For example, a router profile should work without a display or battery.

## Service model

Services should be independently configurable. The system should support:

- Starting only the services required by the selected device configuration.
- Running without a graphical environment.
- Clear service dependencies and startup ordering.
- Least-privilege service accounts and explicit access permissions.
- Logging and diagnostics suitable for both local and remote administration.

## Networking

Networking is a core system capability, not an optional phone feature. OpenDroid should distinguish ordinary network connectivity from router functions such as forwarding, firewall policy, DHCP, and DNS. Router functionality will rely on established Linux networking facilities where appropriate.

## Design principles

- **Modularity:** components have clear responsibilities and interfaces.
- **Adaptability:** hardware capabilities determine available features.
- **Security:** least privilege, explicit permissions, and isolation.
- **Transparency:** document design decisions and known limitations.
- **Portability:** avoid unnecessary hardware-specific assumptions.
- **Interoperability:** prefer established standards and interfaces.

## Open questions

- Which CPU architectures should be supported first?
- What init and service-supervision system should be used?
- What IPC mechanism should system services use?
- How should hardware capabilities be discovered and represented?
- What is the profile configuration format?
- Which networking components should OpenDroid provide versus integrate from existing Linux projects?
- What application runtime and UI toolkit should be supported?
- What exact structure, metadata, and signing rules should OPK packages use?

No answer is final until recorded as an accepted decision.
