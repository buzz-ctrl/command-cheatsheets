# SCP — Cheat Sheet

> Platform: OpenSSH SCP (Linux/macOS and Windows OpenSSH).
> Verification: syntax reviewed; Windows PowerShell and remote transfers not runtime-tested.

Securely copy files and directories between machines over SSH. SSH access and the appropriate file permissions are required.

## Syntax

```bash
scp [options] source destination
```

## Common commands

| Command | Description |
|---|---|
| `scp file.txt user@host:/path/` | Upload a file |
| `scp user@host:/path/file.txt .` | Download to the current directory |
| `scp -r folder/ user@host:/path/` | Upload a directory |
| `scp -r user@host:/path/folder/ .` | Download a directory |
| `scp file1.txt file2.txt user@host:/path/` | Upload multiple files |
| `scp -P 2222 file.txt user@host:/path/` | Use a custom SSH port |
| `scp -i ~/.ssh/id_ed25519 file.txt user@host:/path/` | Use a specific SSH key |

## Useful options

| Option | Description |
|---|---|
| `-r` | Copy directories recursively |
| `-P` | Specify SSH port (uppercase) |
| `-p` | Preserve timestamps and file mode bits |
| `-i` | Specify an SSH identity file |
| `-C` | Enable compression |
| `-v` | Verbose output for troubleshooting |

## Linux / macOS examples

```bash
# Upload to the home server
scp archive.zip user@host:~/

# Download from the home server
scp user@host:~/archive.zip .

# Check that the uploaded file exists
ssh user@host 'ls -lh ~/archive.zip'
```

## PowerShell (Windows)

Windows OpenSSH uses the same `scp` options as Linux. Use Windows paths for local files and Unix paths for a Linux remote server.

```powershell
# Check that the OpenSSH client is installed
Get-Command scp, ssh

# Upload a file from Downloads to the remote home directory
scp "$HOME\Downloads\archive.zip" user@host:~/

# Download a file to Downloads
scp user@host:~/archive.zip "$HOME\Downloads"

# Download a file into the current directory
scp user@host:~/archive.zip .

# Upload a directory recursively
scp -r ".\project" user@host:~/

# Download a remote directory recursively
scp -r user@host:~/project .

# Use a custom port and SSH key
scp -P 2222 -i "$HOME\.ssh\id_ed25519" ".\archive.zip" user@host:~/

# Verify the uploaded file on the Linux server
ssh user@host 'ls -lh ~/archive.zip'

# Verify a downloaded file locally
Get-Item "$HOME\Downloads\archive.zip"
```

If `scp` is not recognized, check whether the Windows OpenSSH Client optional feature is installed. From an elevated PowerShell terminal, install it if needed:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

Quote local paths containing spaces. For a custom SSH port use uppercase `-P` with `scp` and lowercase `-p` with `ssh`. The destination directory should exist before transfer. SSH configuration aliases work with both commands.

Run these commands from your local terminal. SSH access is required. Existing destination files may be overwritten. Verify unfamiliar SSH host keys through a trusted channel before accepting them. Use `man scp` on Linux/macOS or consult the [OpenSSH SCP manual](https://man.openbsd.org/scp).

Related: [Linux ZIP & UNZIP](../linux/zip-unzip.md) and [PowerShell ZIP & UNZIP](../powershell/zip-unzip.md) for packaging files before transfer.

---

*Documentation prepared using Project Documentation OS — Technical Documentation, following a lightweight Docs as Code / Diátaxis reference approach. Commands reviewed; PowerShell and remote transfers not runtime-tested.*
