# OpenDroid Architecture (Draft)

**Status:** Proposal — not a stable specification.

## Overall model

OpenDroid is planned as a Linux-kernel-based operating system with an independently developed userspace. It is not an AOSP fork.

A conceptual stack:

1. **Hardware** — physical devices and platform firmware.
2. **Linux kernel** — process scheduling, memory management, device drivers, and core operating-system interfaces.
3. **System foundation** — early userspace, device management, logging, service supervision, and IPC.
4. **System services** — networking, storage, permissions, settings, and other shared facilities.
5. **Application framework** — APIs and runtime support for OpenDroid applications.
6. **Shell and applications** — the user interface, settings, and user-facing programs.
7. **OPM and OPK** — package management and the proposed application package format.

These layers are conceptual. Their exact boundaries and APIs have not yet been selected.

## Design principles

- **Modularity:** components should have clear responsibilities and interfaces.
- **Security:** least privilege, explicit permissions, and isolation should be considered from the beginning.
- **Transparency:** document design decisions and known limitations.
- **Portability:** avoid unnecessary hardware-specific assumptions.
- **Compatibility:** use established Linux interfaces where sensible instead of reinventing them without a reason.

## Open questions

- Which CPU architectures and device classes should be targeted first?
- Which init and service-supervision approach should be used?
- What IPC mechanism should system services use?
- What application runtime and UI toolkit should be supported?
- How should app permissions and sandboxing work?
- What exact structure, metadata, and signing rules should OPK packages use?

No answer in this document is final until recorded as an accepted decision.
