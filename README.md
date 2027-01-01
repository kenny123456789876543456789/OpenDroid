# OpenDroid

**An experimental, open-source operating-system project built from the ground up.**

OpenDroid explores a modern, modular operating system without using the Android Open Source Project (AOSP) as its base.

The initial direction is to use the **Linux kernel** while developing OpenDroid's own userspace: system services, user interface, application framework, networking components, and package-management tools.

> **Status:** Early planning. OpenDroid is not yet a bootable operating system. Interfaces and formats in this repository are proposals until implemented and documented as stable.

## Project goals

- Build an independent userspace on top of the Linux kernel.
- Keep the system modular and understandable.
- Define an application package format named **.opk**.
- Develop an OpenDroid Package Manager (**OPM**).
- Document architecture and interfaces before relying on them.
- Prefer open standards and interoperable components.

## Planned layout

| Path | Purpose |
| --- | --- |
| docs/ | Architecture notes and specifications |
| kernel/ | Kernel integration and configuration |
| system/ | Core userspace services and libraries |
| apps/ | Built-in applications |
| opm/ | OpenDroid Package Manager |
| spec/ | Formal specifications, including the OPK format |

## Important distinction

OpenDroid is **not based on AOSP**. It may support Android application compatibility in the future, but that is not part of the initial design and should not be assumed.

## Contributing

At this early stage, proposals, documentation improvements, and small experiments are welcome. Please open an issue before starting a large implementation so the design can be discussed.

## Licensing

The project-wide licensing decision is still open. Individual components must retain the licenses of the code and dependencies they use. In particular, Linux kernel code is licensed under GPL-2.0-only; see the kernel's own licensing files.
