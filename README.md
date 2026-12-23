<div align="center">

# iDroid+

### Engineering a more complete iDroid experience on Android

**An independent open-source initiative focused on hardware compatibility, system integration, graphics, and performance.**

[![Built on iDroid](https://img.shields.io/badge/Built%20on-iDroid-18181B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/tiann/iDroid)
[![Status: Experimental](https://img.shields.io/badge/Status-Experimental-2563EB?style=for-the-badge)](#development-status)
[![Open Source](https://img.shields.io/badge/Project-Open%20Source-16A34A?style=for-the-badge)](#contributing)

[Overview](#overview) · [Development](#development-focus) · [Status](#development-status) · [Roadmap](#roadmap) · [Contributing](#contributing)

</div>

---

## Overview

iDroid+ is a community-driven project that explores ways to extend the original [iDroid](https://github.com/tiann/iDroid) project.

The goal is not merely to reproduce iOS visually. iDroid+ focuses on the engineering behind a more complete experience:

- Hardware communication and device compatibility
- GPU, graphics, and rendering improvements
- Android and iDroid system integration
- Connectivity, multimedia, sensors, and biometrics
- Stability, resource management, and performance

> [!NOTE]
> iDroid+ is experimental. Hardware support has not yet been established, and many areas remain under research.

---

## Development Focus

<table>
  <thead>
    <tr>
      <th width="50%">01 / Hardware</th>
      <th width="50%">02 / Graphics &amp; Rendering</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">Explore deeper integration with Android cameras, sensors, biometric systems, and device components.</td>
      <td valign="top">Investigate GPU compatibility, graphics translation, rendering improvements, and performance optimization.</td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th width="50%">03 / System Integration</th>
      <th width="50%">04 / Connectivity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">Improve communication between the iDroid environment and the underlying Android operating system.</td>
      <td valign="top">Research Wi-Fi, Bluetooth, networking, peripherals, and device-to-device connectivity.</td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th width="50%">05 / Multimedia</th>
      <th width="50%">06 / Performance</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">Investigate camera, audio, microphone, display, codec, and media functionality.</td>
      <td valign="top">Improve stability, resource management, efficiency, and overall system responsiveness.</td>
    </tr>
  </tbody>
</table>

---

## Development Status

| Component | Current state |
| :--- | :---: |
| Architecture research | 🟡 In progress |
| Hardware compatibility | 🟡 Under investigation |
| Graphics improvements | ⚪ Planned |
| Camera integration | ⚪ Planned |
| Audio and multimedia | ⚪ Planned |
| Connectivity | 🟡 Under investigation |
| System integration | ⚪ Planned |
| Performance optimization | ⚪ Planned |

Status indicators describe iDroid+ development progress, not the capabilities of the original iDroid project.

---

## Target Hardware

<div align="center">

### Initial Research Platform

## Samsung Galaxy S25 Ultra

**Qualcomm Snapdragon platform**

The Galaxy S25 Ultra is the initial platform for compatibility research.

Its architecture, interfaces, and vendor drivers may present significant limitations.

</div>

No device support is guaranteed at this stage. Successful integration depends on hardware interfaces, available documentation, and platform-specific driver and kernel capabilities.

---

## Roadmap

### Phase 1 — Foundation

`RESEARCH & INFRASTRUCTURE`

- [ ] Analyze the original iDroid architecture
- [ ] Establish the development environment
- [ ] Identify compatibility gaps and limitations
- [ ] Document relevant Android system components
- [ ] Establish development, testing, and reporting workflows

### Phase 2 — Core Development

`COMPATIBILITY & ENGINEERING`

- [ ] Investigate Android hardware interfaces
- [ ] Explore graphics and rendering compatibility
- [ ] Research system-level integration
- [ ] Identify and profile performance bottlenecks
- [ ] Develop and test focused improvements

### Phase 3 — Extended Functionality

`HARDWARE & SYSTEM SERVICES`

- [ ] Investigate camera integration
- [ ] Explore audio and multimedia compatibility
- [ ] Research networking and peripheral support
- [ ] Investigate sensors and biometric integration
- [ ] Expand supported hardware where feasible

### Phase 4 — Optimization

`STABILITY & REFINEMENT`

- [ ] Improve performance and resource management
- [ ] Resolve identified compatibility issues
- [ ] Expand automated testing
- [ ] Document every verified improvement
- [ ] Evaluate additional device platforms

---

## Technical Principles

| Open by default | Function over imitation | Reliability through testing |
| :---: | :---: | :---: |
| Transparent development and accessible contributions | Prioritize working functionality over visual similarity | Test, document, and verify every improvement |

---

## Repository Structure

The repository is intended to grow around the components developed specifically for iDroid+:

```text
iDroid-Plus/
├── docs/                 # Technical documentation
├── src/                  # Project source code
├── patches/              # Compatibility patches
├── tests/                # Testing infrastructure
├── scripts/              # Development utilities
├── assets/               # Artwork and project resources
├── .github/              # Workflows and templates
│
├── AGENTS.md             # AI coding agent instructions
├── CONTRIBUTING.md       # Contribution guidelines
├── LICENSE               # Project licensing
├── CHANGELOG.md          # Version history
├── ROADMAP.md            # Development roadmap
└── README.md
```

The structure may evolve as development progresses.

---

## Contributing

iDroid+ welcomes developers, researchers, testers, and contributors.

You can help by contributing:

- Technical research and documentation
- Hardware compatibility investigations
- Source code and performance improvements
- Bug reports and reproducible test results
- Architecture and implementation discussions

Before contributing, review [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Credits &amp; Acknowledgements

iDroid+ builds upon the ideas, research, and technical foundations of the original iDroid project.

**Original project:** [tiann/iDroid](https://github.com/tiann/iDroid)

**Original developer:** [@tiann](https://github.com/tiann)

All original authors retain credit for their respective work. Original licenses and copyright notices must be preserved.

---

## Disclaimer

iDroid+ is an independent, community-driven project. It is not affiliated with, endorsed by, or sponsored by Apple, Samsung, or the original iDroid developers.

Apple, iOS, and related trademarks belong to Apple Inc. Samsung and Galaxy are trademarks of Samsung Electronics.

---

<div align="center">

## iDroid+

**EXTENDING POSSIBILITIES · ENGINEERING COMPATIBILITY**

*An independent open-source project*

[Visit the original iDroid project](https://github.com/tiann/iDroid)

</div>
