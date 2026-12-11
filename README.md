<h1 align="center">Darkus CS1.6</h1>

<div align="center">

![Language: Documentation](https://img.shields.io/badge/Language-Documentation-6B7280?style=flat-square) ![Target: Windows](https://img.shields.io/badge/Target-Windows-0078D6?style=flat-square) ![Project: Game Modification](https://img.shields.io/badge/Project-Game%20Modification-5B6CFF?style=flat-square)

*A Windows game-modification project for Counter-Strike 1.6 with configurable interface and gameplay features.*

**Developed by [Murat Mehmeti — infinite667](https://github.com/infinite667)**

</div>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Technical specifications](#technical-specifications)
- [Binary integrity](#binary-integrity)
- [Project status and support](#project-status-and-support)
- [Developer](#developer)
- [License](#license)
- [Disclaimer](#disclaimer)
- [Researcher](#researcher)

---

---

> A Windows game-modification project for Counter-Strike 1.6 with configurable interface and gameplay features.

**Darkus CS1.6 — Counter-Strike 1.6 cheat and game modification project.**

Developed and maintained by **Murat Mehmeti** · [GitHub / infinite667](https://github.com/infinite667)

## About

Darkus CS1.6 is a Windows DLL containing aim assistance, automated attacks, player and world visualization, movement assistance and customizable crosshair functionality for Counter-Strike 1.6. Its interface contains separate controls for the different feature categories.

This project is intended for authorized offline experimentation and private testing where modifications are expressly permitted. It is not an official Valve product.

## Features

The following inventory is based on feature names and configuration strings found in the compiled DLL. Runtime behavior has not been independently tested.

### Aim and combat

| Feature | Description |
| :--- | :--- |
| Aimbot | Automated aiming assistance. |
| Perfect Silent Aim (PSilent) | A separate automated aiming mode. |
| Triggerbot | Automated firing assistance. |
| Hitbox selection | Controls relating to targeting player model hitboxes. |
| Knifebot | Automated melee attack assistance. |
| Visual recoil | Controls relating to displayed weapon recoil. |

### ESP and visualization

| Feature | Description |
| :--- | :--- |
| Player ESP | Additional visual information about player entities. |
| Wallhack | Visualization of entities obstructed by level geometry. |
| Box ESP | Bounding boxes around player models. |
| Name ESP | Player name labels. |
| Health ESP | Player health information. |
| Skeleton ESP | Player skeletal model visualization. |
| Hitbox ESP | Player hitbox visualization. |
| Weapon ESP | Weapon information and world weapon visualization. |
| Grenade ESP | Grenade-related visualization. |
| Bomb ESP | Bomb-related visualization. |
| Sound ESP | Visual representation of sound-related information. |
| Radar | Radar-related interface functionality. |

### Movement and customization

| Feature | Description |
| :--- | :--- |
| Bunnyhop | Automated jumping assistance. |
| Custom crosshair | Adjustable crosshair appearance, including size, gap, thickness and color. |
| Dynamic crosshair | Crosshair behavior customization. |
| Sniper crosshair | Crosshair-related options for sniper weapons. |
| Color customization | Color controls for visualization elements. |

## Technical specifications

| Property | Details |
| :--- | :--- |
| Target game | Counter-Strike 1.6 |
| Operating system | Windows |
| Architecture | Intel x86 (32-bit) |
| File format | PE32 DLL |
| Binary name | `Darkus CS1.6.dll` |
| File size | 804,352 bytes |
| Distribution format | Compiled binary (source availability not established) |

The project uses a DLL-based modification approach rather than a standalone game launcher. Compatibility with individual game builds, Windows versions and third-party loading tools has not been verified.

## Binary integrity

SHA-256 of the inspected DLL:

```text
0621cbdc1ac0c1ac603417043968b23caf766e576e84ce21541379bfa02b189b
```

This fingerprint identifies the inspected file; it does not establish that it is safe or malware-free.

## Project status and support

The feature inventory was obtained through static inspection. Source code, build reproducibility, runtime compatibility and binary security have not been independently verified. Report documentation discrepancies or security concerns through the repository's issue tracker, following [SECURITY.md](SECURITY.md).

## Developer

**Murat Mehmeti** — Developer / Maintainer (project attribution as supplied)

GitHub: [@infinite667](https://github.com/infinite667)

The supplied binary contains Darkus branding and the developer's GitHub URL. Third-party authorship and redistribution rights must be respected.

## License

See [LICENSE-STATUS.md](LICENSE-STATUS.md) and [Third-party licensing and attribution](licenses/README.md) for licensing details. No open-source license grant is implied by this README.

## Disclaimer

Use only in authorized environments where game modifications are permitted. Do not use this software to gain an unfair advantage in public multiplayer matches or circumvent anti-cheat systems. Unauthorized use may result in game or platform penalties. The binary has not been independently audited; do not execute untrusted software on a production system.

Publication must comply with the [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies), applicable third-party licenses and the [Steam Subscriber Agreement](https://store.steampowered.com/subscriber_agreement/). See [RELEASE-CHECKLIST.md](RELEASE-CHECKLIST.md) before distribution. Documentation does not guarantee platform approval.

## Researcher

<div align="center">

### Murat Mehmeti

**Cybersecurity Research | Penetration Testing | IT & Security**

[![GitHub](https://img.shields.io/badge/GITHUB-INFINITE667-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=555555)](https://github.com/infinite667)

</div>
