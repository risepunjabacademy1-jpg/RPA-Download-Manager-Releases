# RPA Download Manager — Official Releases

Official downloads and release information for **RPA Download Manager**, a Windows desktop download manager for Windows 10 and Windows 11 (64-bit).

## Official website

Visit the RPA Download Manager website:

- https://rpadownloadmanager.web.app/

The existing License Admin Console is hosted separately and should not be used as the public product-download page:

- https://rpa-download-manager.web.app/

## Latest release

**Version:** v1.3.28  
**Platform:** Windows 10 / Windows 11 (64-bit)

- [Download RPA Download Manager v1.3.28 (Windows x64)](https://github.com/risepunjabacademy1-jpg/RPA-Download-Manager-Releases/releases/download/v1.3.28/RPA-Download-Manager-Setup-1.3.28-x64.exe)
- [Download SHA-256 checksum](https://github.com/risepunjabacademy1-jpg/RPA-Download-Manager-Releases/releases/download/v1.3.28/RPA-Download-Manager-Setup-1.3.28-x64.exe.sha256)
- [View release notes and all assets](https://github.com/risepunjabacademy1-jpg/RPA-Download-Manager-Releases/releases/tag/v1.3.28)

## Features

- Multi-connection downloading where supported by the server
- Pause and resume support
- Download queue management
- Download progress tracking
- File management and access to the download location

Feature availability can depend on the source server and its support for HTTP range requests.

## Verify the installer

Download the installer and its matching SHA-256 file. In PowerShell, run:

```powershell
Get-FileHash .\RPA-Download-Manager-Setup-1.3.28-x64.exe -Algorithm SHA256
```

Compare the displayed SHA256 value with the hash recorded in the downloaded checksum file before installing.

## Installation

1. Download the Windows x64 installer from the release assets.
2. Optionally verify its SHA-256 checksum.
3. Run the installer and follow the setup instructions.

## Updates

Future versions will be published on the [GitHub Releases page](https://github.com/risepunjabacademy1-jpg/RPA-Download-Manager-Releases/releases). The website's download link should point to the latest approved release only after that release has been tested and published.

## Support

For product information and support, visit the [official website](https://rpadownloadmanager.web.app/).

## License

Copyright belongs to the RPA Download Manager project owner. No permission to redistribute or modify the software is granted by this README.
