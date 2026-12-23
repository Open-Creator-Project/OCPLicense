# Open Creator Public License (OCPL-1.0)


## Why OCPL-1.0?

Modern digital projects—such as applications, video games, creative tools, multimedia productions, and asset libraries—are rarely just source code. Historically, creators have been forced to split their repositories across incompatible licenses (e.g., MIT/GPL for code and Creative Commons for graphics, 3D models, and audio).

**OCPL-1.0 solves this friction** by providing a single, weak-copyleft license structurally adapted from the Mozilla Public License 2.0 (MPL 2.0) that protects both executable code and editable multimedia source files.

---

## At a Glance (Human-Readable Summary)

> *Note: This summary is for convenience only and is not a substitute for the full [legal text](https://github.com).*

### What You CAN Do
* **Commercial Use:** Use, distribute, and monetize the work in commercial products, services, games, or enterprise environments.
* **Modify & Remix:** Edit source code, repaint textures, re-rig 3D models, remix audio, and adapt datasets.
* **Distribute Anywhere:** Publish on GitHub, web platforms, app stores, marketplaces, and closed hardware ecosystems (including platforms with DRM).
* **Combine into Larger Works:** Include OCPL-licensed files inside proprietary software, commercial games, or compilations without relicensing your own independent files.

### What You MUST Do
* **Share Editable Source (File-Level Copyleft):** If you modify a file covered by OCPL-1.0 and distribute it, you must make the modified file available under OCPL-1.0 in its **Editable Source Form** (e.g., readable code, layered `.psd`/`.xcf`, `.blend` project files, lossless `.wav` audio).
* **Keep Source Accessible:** Access to the Editable Source Form cannot require buying the product, paying a subscription, or creating an account on a closed platform.
* **Preserve Attribution & Metadata:** Keep existing copyright notices intact and declare `OCPL-1.0` (or `LicenseRef-OCPL-1.0`) in your primary package metadata or project documentation.

### What You CANNOT Do
* **Hold Authors Liable:** The work is provided "as is", without warranty of any kind.
* **Misuse Trademarks:** You cannot use the original creator's name, brand, or logo to imply endorsement.

---

## How to Apply OCPL-1.0 to Your Project

1. **Add the License File:** Copy [`LICENSE.md`](https://github.com) (or [`OCPL-1.0.txt`](https://github.com)) into the root directory of your repository or distribution archive.

2. **Declare the License in Project Metadata (If Applicable):**
   * **JSON manifests (`package.json`, `manifest.json`, etc.):**
     ```json
     "license": "LicenseRef-OCPL-1.0"
     ```
   * **TOML manifests (`Cargo.toml`, `pyproject.toml`, etc.):**
     ```toml
     license = "LicenseRef-OCPL-1.0"
     ```
   * **Asset Packs & Non-Code Repositories:** Include a `NOTICE` or `CREDITS.md` file in the root directory stating the author, license identifier (`LicenseRef-OCPL-1.0`), and a link to the editable source repository.

3. **Include Source Header (Recommended):** Add the standard notice from **Exhibit A** to your primary source files or documentation:
   ```text
   This work is licensed under the Open Creator Public License 1.0 (OCPL-1.0).
   Copyright (c) [YEAR] [YOUR NAME]
   You may obtain a copy of the License at:
   https://github.com/Open-Creator-Project/OCPLicense)
   ```

---

## FAQ

### Does OCPL-1.0 require me to distribute paid software like Photoshop, Maya, or Ableton?
**No.** Section 1.5 explicitly states that *Editable Source Form* only requires you to provide the editable project files you are legally entitled to distribute—never third-party proprietary tools or engines.

### Can my OCPL-1.0 work be included in a commercial product or closed app store?
**Yes.** Section 1.7 and Section 3.5 allow inclusion in *Larger Works* and closed platforms, provided the OCPL-covered files and any modifications to them remain publicly accessible in Editable Source Form.

### How does OCPL-1.0 differ from Creative Commons (CC-BY-SA)?
Creative Commons licenses are not recommended for software source code and lack explicit patent grants. OCPL-1.0 includes full patent protections (Section 2.1) and file-level copyleft compatibility tailored for mixed code-and-asset repositories.

---

## Repository Contents

* [`LICENSE.md`](https://github.com) — Official full legal text of the Open Creator Public License 1.0.
* [`OCPL-1.0.txt`](https://github.com) — Plain-text version for automated SPDX and compliance tooling.

---

## Governance & Contact

The **Open Creator Public License** is stewarded by the **[Open Creator Project](https://github.com/Open-Creator-Project)**.  
Feedback, legal reviews, and standardization discussions are welcome via [GitHub Issues](https://github.com).
