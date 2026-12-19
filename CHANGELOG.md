# Changelog

## v1.12.0

### Features

- x86 / x64 disassembly (powered by Capstone)
  - Disassembly from the Hex View
  - Disassembly from embedded data hex views (CFB / OLE streams, RTF payloads, ZIP entries, ...)
  - Selection- or cursor-based disassembly range
  - x86 (32-bit) / x64 (64-bit) mode switching
  - Instruction highlighting by type (call / jump / return / system / stack)
  - File offset and relative address display
  - Branch target navigation
    - Double-click or Enter to follow a call / jump
    - Esc to return to the previous branch
  - Immediate value to string conversion
    - ASCII ('kernel32')
    - UTF-16LE (L"kernel32")
  - Copy disassembly results

## v1.11.0

### Features

- Document structure analysis (RTF)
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

## v1.10.0

### Features

- Added Dark Theme support
  - Settings → Theme → Dark

## v1.9.1

### Features

- Enhanced LNK target path analysis
  - Added support for LinkInfo, EnvironmentVariableDataBlock, and RelativePath

## v1.9.0

### Features

- LNK structure analysis
  - LNK metadata analysis
  - Shell Link structure analysis
  - Target and command-line argument analysis
  - Shell Item IDList analysis
  - ExtraData block analysis
  - Embedded and overlay data identification
  - Overlay extraction
  - Encoded / obfuscated argument decoding
  - Suspicious content identification
  - LNK exploit detection
    - CVE-2010-2568
    - CVE-2017-8464
    - CVE-2025-9491

## v1.8.0

### Features

- Document structure analysis (DOCX)
  - DOCX metadata analysis
  - ZIP package / OOXML structure analysis
  - Keyword search for XML content
  - External relationship analysis
  - VBA macro identification and extraction
  - VBA macro source code viewer
  - Static VBA macro deobfuscation
  - Suspicious content identification
  - Embedded file / OLE object analysis
  - ActiveX object analysis

## v1.7.0

### Features
- Document structure analysis (HWPX)
  - HWPX metadata analysis
  - ZIP package / XML structure analysis
  - Keyword search for XML content
  - Suspicious content identification
  - Embedded file / OLE object analysis
  - Distribution document decryption
  - Encrypted document decryption
    - Password-based decryption
    - Brute-force password recovery
    - Dictionary-based password recovery

## v1.6.0

### Features

- Document structure analysis (DOC)
  - DOC metadata analysis
  - CFB storage / stream analysis
  - Embedded file / OLE object analysis
  - VBA macro identification and extraction
  - VBA macro source code viewer
  - Static VBA macro deobfuscation
    - Constant folding and propagation
    - Obfuscated string reconstruction
    - Common VBA expression and built-in function evaluation
    - Simple control-flow simplification
  - Suspicious macro behavior identification

## v1.5.0

### Features

- Document structure analysis (HWP)
  - HWP metadata analysis
  - CFB storage / stream analysis
  - Record structure analysis
  - Automatic stream decompression
  - Distribution document decryption
  - Suspicious content identification
  - Embedded file / OLE object analysis
  - Macro / Script analysis

## v1.4.0

### Features

- ELF structure analysis
  - ELF metadata analysis
  - Symbol analysis
  - Import / Export analysis
  - Relocation analysis
  - Embedded file identification
  - UPX-packed ELF unpacking
  - Extended Go binary analysis to ELF

## v1.3.0

### Features

- Go Metadata Viewer
  - Go binary metadata analysis
  - Function tree visualization
  - Structural analysis and function tree reconstruction for Garble-obfuscated binaries

## v1.2.0

### Features

- Advanced Strings Viewer
  - IP address and URL filtering
  - Registry path filtering
  - File path filtering

## v1.1.0

### Features

- Rich Header analysis

## v1.0.0

Initial public release.

### Features

- PE structure analysis
- Compiler & packer identification
- Embedded PE detection
- Digital signature verification
- Resource Viewer
- .NET Metadata Viewer
- Advanced Strings Viewer
- UPX unpacking