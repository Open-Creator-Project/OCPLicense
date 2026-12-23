# Open Creator Public License (OCPL-1.0)

[![License Identifier](https://shields.io)](./LICENSE.md)
[![Steward](https://shields.io)](https://github.com)
[![Status](https://shields.io)](./LICENSE.md)

**A unified, OSI-aligned open license designed for hybrid digital works—covering source code, 2D/3D assets, audio, video, and game modifications under a single legal framework.**

---

## Why OCPL-1.0?

Modern digital projects—such as video games, game mods, interactive tools, and creative asset packs—are rarely just source code. Historically, creators have been forced to split their repositories across incompatible licenses (e.g., MIT/GPL for code and Creative Commons for textures, 3D models, and audio).

**OCPL-1.0 solves this friction** by providing a single, weak-copyleft license structurally adapted from the Mozilla Public License 2.0 (MPL 2.0) that protects both executable code and editable multimedia source files.

---

## At a Glance (Human-Readable Summary)

> *Note: This summary is for convenience only and is not a substitute for the full [legal text](./LICENSE.md).*

### What You CAN Do
* **Commercial Use:** Use, distribute, and monetize the work in commercial games, servers, or enterprise products.
* **Modify & Remix:** Edit source code, repaint textures, re-rig 3D models, and remix audio files.
* **Distribute Anywhere:** Publish on GitHub, Modrinth, CurseForge, Steam, app stores, and gaming consoles (including platforms with DRM).
* **Combine into Larger Works:** Include OCPL-licensed files inside proprietary games, modpacks, or compilations without relicensing your own independent files.

### What You MUST Do
* **Share Editable Source (File-Level Copyleft):** If you modify a file covered by OCPL-1.0 and distribute it, you must make the modified file available under OCPL-1.0 in its **Editable Source Form** (e.g., readable code, layered `.psd`/`.xcf`, `.blend` project files, lossless `.wav` audio).
* **Keep Source Accessible:** Access to the Editable Source Form cannot require buying the product, paying a subscription, or creating an account on a closed platform.
* **Preserve Attribution & Metadata:** Keep existing copyright notices intact and declare `OCPL-1.0` (or `LicenseRef-OCPL-1.0`) in your primary package metadata (`mods.toml`, `fabric.mod.json`, `package.json`, etc.).

### What You CANNOT Do
* **Hold Authors Liable:** The work is provided "as is", without warranty of any kind.
* **Misuse Trademarks:** You cannot use the original creator's name, brand, or logo to imply endorsement.

---

## How to Apply OCPL-1.0 to Your Project

1. **Add the License File:** Copy [`LICENSE.md`](./LICENSE.md) (or `OCPL-1.0.txt`) into the root directory of your repository.
2. **Update Package Metadata:** Add the license identifier to your project's manifest file:

   * **Minecraft (Fabric — `fabric.mod.json`):**
     ```json
     "license": "LicenseRef-OCPL-1.0"
     ```
   * **Minecraft (NeoForge / Forge — `mods.toml`):**
     ```toml
     license="LicenseRef-OCPL-1.0"
     ```
   * **Node.js / Web (`package.json`):**
     ```json
     "license": "LicenseRef-OCPL-1.0"
     ```

3. **Include Source Header (Optional but Recommended):** Add the standard notice from **Exhibit A** to your primary source files:
   ```text
   This work is licensed under the Open Creator Public License 1.0 (OCPL-1.0).
   Copyright (c) [YEAR] [YOUR NAME]
   You may obtain a copy of the License at: [URL TO LICENSE]
   ```

---

## FAQ

### Does OCPL-1.0 require me to distribute paid software like Photoshop, Maya, or FL Studio?
**No.** Section 1.5 explicitly states that *Editable Source Form* only requires you to provide the editable project files you are legally entitled to distribute—never third-party proprietary tools or engines.

### Can my OCPL-1.0 mod be included in a monetized modpack or console marketplace?
**Yes.** Section 1.7 and Section 3.5 allow inclusion in *Larger Works* and closed platforms, provided the OCPL-covered files and any modifications to them remain publicly accessible in Editable Source Form.

### How does OCPL-1.0 differ from Creative Commons (CC-BY-SA)?
Creative Commons licenses are not recommended for software source code and lack explicit patent grants. OCPL-1.0 includes full patent protections (Section 2.1) and file-level copyleft compatibility tailored for mixed code-and-asset repositories.

---

## Repository Contents

* [`LICENSE.md`](./LICENSE.md) — Official full legal text of the Open Creator Public License 1.0.
* [`OCPL-1.0.txt`](./OCPL-1.0.txt) — Plain-text version for automated SPDX and compliance tooling.

---

## Governance & Contact

The **Open Creator Public License** is stewarded by the **Open Creator Project**.  
Feedback, legal reviews, and standardization discussions are welcome via [GitHub Issues](../../issues).
