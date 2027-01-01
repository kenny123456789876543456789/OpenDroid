# OPK Package Format (Draft)

**Name:** OpenDroid Package  
**Extension:** .opk  
**Status:** Initial proposal only; not implemented or stable.

## Purpose

An OPK file is intended to be a distributable package for an OpenDroid application or component. The extension alone does not define a package format; this document records the questions that must be answered before implementation.

## Proposed requirements

A future specification should define:

- A versioned package format.
- Required package metadata (name, version, architecture, description, and dependencies).
- A predictable file layout.
- Install, upgrade, and uninstall behavior.
- File ownership and permission rules.
- Package integrity checks and publisher-signature verification.
- Dependency resolution and conflict handling.
- Safe installation and rollback behavior.

## Not yet specified

No archive container, manifest syntax, signing algorithm, or command-line interface is selected yet. Implementations must not claim compatibility with this draft based only on the .opk filename.
