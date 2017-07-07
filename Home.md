### What is Orion?

Orion is a high-level API for Terraria dedicated servers that are based on [Open Terraria API](https://github.com/DeathCradle/Open-Terraria-API/tree/v2) v2.0 or later.  It serves as an API-based abstraction from core Terraria server principles and serves as the base library for TShock v5.0.

### Why the change?

[TShock v4](github.com/NyxStudios/TShock) and its counterpart, [TSAPI](github.com/NyxStudios/TerrariaAPI-Server) are based on the official server software available from Re-Logic, decompiled from binary and made available under an open-source license.  The amount of effort required to maintain a decompilation each update is enormous, and takes the team weeks of continuous effort replacing chunks of reverse-engineered code into TSAPI every time Re-Logic chooses to update their content.

Manipulating reverse engineered code yields us results that are far from optimal.  The reverse engineered solution we work with has many regressions that aren't easily fixed, and detract from the intended Terraria experience, while the use of OTAPI promises all the features server owners know and love without the problems that reverse engineering a binary comes with.

### OTAPI

Open Terraria API works by patching hooking code directly into the official server software without any reverse engineering. Using this method, all the mechanisms required for a server API to operate are injected directly into the host assembly in which parts of the system may be taken over, or _wrapped_. Wrapping enables server API functionality with the utmost minimum changes to the official software.

Minimal changes means users enjoy a more legitimate multiplayer experience, in line with what Re-Logic originally intended.

### Project Status

* **Milestone 1 - Design and Document**

Project Orion is not ready for public development or use as of yet.

### Developers

To get started with Orion, please read and be familiar with the [Orion Software Architecture](#). If you wish to contribute to the project, please read the [Contributing Guide](https://github.com/NyxStudios/Orion/wiki/Contributing).