<p align="center">
  <img src="docs/images/icon.png" alt="PE Explorer+ Icon" width="96">
</p>

# PE Explorer+

<p align="center">
  <a href="https://github.com/olbb43m1/PE-Explorer-Plus/releases">
    <img src="https://img.shields.io/github/v/release/olbb43m1/PE-Explorer-Plus" alt="Latest Release">
  </a>
  <a href="https://github.com/olbb43m1/PE-Explorer-Plus/blob/main/LICENSE.txt">
    <img src="https://img.shields.io/badge/License-Proprietary-blue.svg" alt="License">
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6.svg" alt="Windows">
  <img src="https://img.shields.io/badge/.NET-10.0-purple.svg" alt=".NET 10">
</p>

> A modern PE static analysis tool for reverse engineers, malware analysts, and security researchers.

PE Explorer+ helps you quickly inspect, understand, and analyze Portable Executable (PE) files through a modern and intuitive interface.

![PE Explorer+](docs/images/hero.png)

---

## Why PE Explorer+?

PE Explorer+ is designed to simplify PE analysis without sacrificing the information security researchers need.

Instead of relying on multiple utilities, PE Explorer+ brings common PE analysis workflows into a single application.

It combines essential PE inspection features with compiler identification, embedded executable detection, digital signature verification, .NET metadata inspection, Go metadata and function tree analysis, UPX unpacking, and an advanced strings viewer in a clean and responsive interface.

---

## ✨ What's New (v1.11.0)

- Document structure analysis (RTF) · [Tutorial](tutorials/rtf-analysis/)
  - RTF metadata analysis
  - RTF source viewer
  - Embedded object analysis
  - OLE1 / Package object analysis
  - Embedded CFB / OLE stream structure analysis
  - Obfuscated object data decoding
  - Embedded file / payload extraction
  - VBA macro identification and extraction
  - External reference analysis
  - DDE field identification
  - ActiveX object analysis
  - Suspicious content identification
  - RTF exploit detection
    - CVE-2017-0199
    - CVE-2017-8570
    - CVE-2017-8759
    - CVE-2017-11882 / CVE-2018-0798 / CVE-2018-0802
    - CVE-2026-21509
    - Known vulnerable ActiveX / COM classes (oletools CLSID list)
  
---

## Features

* PE structure analysis (PE32 / PE32+)
* Compiler and packer identification (powered by Detect It Easy)
* Embedded PE detection and dumping
* Digital signature verification
* UPX unpacking
* Advanced strings viewer
* Resource viewer
* .NET metadata viewer
* Go metadata viewer
* **[Bonus]** ELF structure analysis (ELF32 / ELF64)
* **[Bonus]** Document structure analysis (HWP / DOC / HWPX / DOCX / RTF)
* **[Bonus]** LNK structure analysis
---

## Screenshots

### Rich Header Analysis

Parse Rich Header structures and display raw and decoded hex data.

![Rich Header Analysis](docs/images/rich-header.png)


### Embedded PE Detection & Dumping

Detect embedded PE files inside executables and extract them with a single click.

![Embedded PE Detection & Dumping](docs/images/embedded-files.png)


### Hex View

Examine file contents with a built-in hexadecimal viewer.

![Hex View](docs/images/hex-view.png)


### Advanced Strings Viewer

Browse ASCII and Unicode strings with filtering and search capabilities.

![Advanced Strings Viewer](docs/images/strings.png)


### Resource Viewer

Inspect executable resources including icons, dialogs, menus, bitmaps, and Delphi forms.

![Resource Viewer](docs/images/resource-viewer.png)


### .NET Metadata Viewer

Explore .NET metadata tables, streams, and assembly information.

![.NET Metadata Viewer](docs/images/dotnet-metadata.png)


### Go Metadata Viewer

Explore Go binary metadata and function trees. Function trees can be reconstructed through structural analysis even in binaries obfuscated with Garble.

![Go Metadata Viewer](docs/images/go-metadata.png)


### Generic File Viewer

Even for unsupported files, Hex View and Strings Viewer remain available for quick inspection.

![Generic File Viewer](docs/images/generic-file.png)


### [Bonus] ELF Structure Analysis

Analyze ELF metadata, symbols, imports/exports, relocations, and embedded files. Go binary analysis and UPX unpacking are also supported.

![ELF Viewer](docs/images/elf.png)


### [Bonus] Document Structure Analysis ([HWP](tutorials/hwp-analysis/) / [DOC](tutorials/doc-analysis/) / [HWPX](tutorials/hwpx-analysis/) / [DOCX](tutorials/docx-analysis/) / [RTF](tutorials/rtf-analysis/))

Analyze HWP document structures, metadata, embedded files, OLE objects, macros/scripts, and suspicious content. Automatic stream decompression and Distribution Document decryption are supported, along with password recovery and decryption for encrypted documents.

![HWP Structure Analysis](docs/images/hwp-analysis.png)

### [Bonus] LNK Structure Analysis · [Tutorial](tutorials/lnk-analysis/)

Analyze Windows Shortcut (LNK) structures, targets, arguments, Shell Items, ExtraData, overlays, and suspicious content. Known LNK exploit detection is also supported.

![LNK Structure Analysis](docs/images/lnk-analysis.png)

---

## Quick Demo

See PE Explorer+ in action.


https://github.com/user-attachments/assets/66601c14-56cb-425b-a0ab-17f6b1c03769




---

## Requirements

PE Explorer+ requires the **Microsoft .NET 10 Desktop Runtime**.

If the runtime is not installed, Windows will prompt you to install it before launching **PE Explorer Plus.exe**.


![.NET Runtime](docs/images/runtime.png)

---

## Security Notice

PE Explorer+ performs static analysis and **does not intentionally execute** the analyzed file.

However, untrusted files should still be handled in an isolated environment.

---

## Download

Download the latest version from the **GitHub Releases** page.

The release package contains:

* PE Explorer Plus.exe
* LICENSE.txt
* THIRD_PARTY_NOTICES.md
* CHANGELOG.md

---

## Third-Party Components

PE Explorer+ includes or integrates the following third-party software:

* Detect It Easy (MIT License)
* UPX (GPL v2 with the UPX Special Exception)

For more information, see **THIRD_PARTY_NOTICES.md**.

---

## License

PE Explorer+ is **free** to use for personal, educational, research, and internal business purposes.

See **LICENSE.txt** for details.

---

## Support

If PE Explorer+ has been useful in your work, you can support its development.

[![Support on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/olbb43m1)

