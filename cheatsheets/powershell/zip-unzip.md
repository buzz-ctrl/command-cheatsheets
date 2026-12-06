# PowerShell ZIP & UNZIP — Cheat Sheet

> Platform: Windows PowerShell 5.1 and PowerShell 7 with Microsoft.PowerShell.Archive.  
> Verification: syntax reviewed; PowerShell runtime tests not performed.

## Purpose

Extract ZIP archives with `Expand-Archive` and create them with `Compress-Archive`.

## Basic syntax

```powershell
Expand-Archive -Path "archive.zip" -DestinationPath "folder"
Compress-Archive -Path "folder" -DestinationPath "archive.zip"
```

## UNZIP — Extract archives

| Command | Description |
| --- | --- |
| `Expand-Archive archive.zip` | Extract into a folder named `archive` |
| `Expand-Archive archive.zip -DestinationPath .` | Extract into the current directory |
| `Expand-Archive archive.zip -DestinationPath "folder"` | Extract into a specific folder |
| `Expand-Archive archive.zip -DestinationPath . -Force` | Extract and overwrite existing files |
| `Expand-Archive archive.zip -Verbose` | Show extraction details |
| `Expand-Archive archive.zip -WhatIf` | Preview the operation |
| `Expand-Archive -LiteralPath "file[1].zip" -DestinationPath .` | Treat brackets and other wildcard characters literally |

## ZIP — Create archives

| Command | Description |
| --- | --- |
| `Compress-Archive file.txt archive.zip` | Compress one file |
| `Compress-Archive -Path file1.txt,file2.txt -DestinationPath archive.zip` | Compress multiple files |
| `Compress-Archive -Path folder -DestinationPath archive.zip` | Include the folder itself |
| `Compress-Archive -Path 'folder\*' -DestinationPath archive.zip` | Archive the folder contents without the parent directory |
| `Compress-Archive -Path folder -DestinationPath archive.zip -Force` | Replace an existing archive |
| `Compress-Archive -Path file.txt -DestinationPath archive.zip -Update` | Add or update files in an existing archive |
| `Compress-Archive -Path folder -DestinationPath archive.zip -CompressionLevel Optimal` | Use optimal compression |

## Common options

| Option | Meaning |
| --- | --- |
| `-Path` | Source path (supports wildcards) |
| `-LiteralPath` | Source path interpreted literally |
| `-DestinationPath` | Output folder or ZIP file |
| `-Force` | Overwrite existing destination files or archive |
| `-Update` | Update an archive (Compress-Archive only) |
| `-CompressionLevel` | `NoCompression`, `Fastest`, or `Optimal` (Compress-Archive only) |
| `-Verbose` | Display operation details |
| `-WhatIf` | Preview without executing |

## Practical examples

### Extract a ZIP from Downloads into the current directory

```powershell
Expand-Archive -LiteralPath "$HOME\Downloads\archive.zip" -DestinationPath .
```

### Update an existing command-cheatsheets repository

Run from the parent directory of the existing `command-cheatsheets` folder. Commit or back up local changes first. The update archive contains the top-level repository folder.

```powershell
Expand-Archive -LiteralPath "$HOME\Downloads\command-cheatsheets-powershell-scp.zip" -DestinationPath . -Force
Set-Location .\command-cheatsheets
```

### Extract all ZIP files in the current directory

```powershell
Get-ChildItem -File -Filter *.zip | ForEach-Object {
    Expand-Archive -LiteralPath $_.FullName -DestinationPath $_.BaseName
}
```

## Verification and precautions

```powershell
Get-Command Expand-Archive, Compress-Archive
Get-ChildItem -Recurse -Force .\folder
Get-Help Expand-Archive -Full
Get-Help Compress-Archive -Full
```

- `-Force` may overwrite files. Extract into a separate directory first if unsure.
- `Compress-Archive` ignores hidden files and directories; do not rely on it for a complete repository backup without checking archive contents.
- Inspect archives from untrusted sources and avoid including credentials, private keys or secrets when sharing files.
- These commands target ZIP archives, not TAR or 7z files.

## References and validation

- Local PowerShell help: `Get-Help Expand-Archive -Full` and `Get-Help Compress-Archive -Full`.
- Related: [Linux ZIP & UNZIP](../linux/zip-unzip.md), [SCP — including PowerShell examples](../networking/scp.md#powershell-windows).
- Syntax reviewed; no PowerShell executable was available for runtime testing.

---

*Prepared using **Project Documentation OS** — Technical Documentation and Knowledge Management, following Docs as Code and Diátaxis.*
