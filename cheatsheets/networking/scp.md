# SCP — Secure Copy Cheat Sheet

> Platform: Linux, macOS and Windows PowerShell with OpenSSH.  
> Verification: syntax reviewed; live SSH transfers and PowerShell execution not tested.

## 1. Purpose and syntax

SCP copies files and directories between computers using SSH.

```bash
scp [options] SOURCE DESTINATION
```

**The source always comes first, and the destination always comes second.**

- **Local machine:** the computer where you type the command.
- **Remote machine:** the computer you connect to over SSH.
- `user@host:/path/`: remote username, hostname or IP address, colon, then the remote path.
- `.`: current directory on the local machine.
- `~/`: home directory of the relevant user (on the remote machine when written after `user@host:`).

Run the following examples from your local terminal, not from inside an existing SSH session. If you are connected through SSH, use `exit` first or open another local terminal.

## 2. Prerequisites

The remote machine must have an accessible SSH server. You need a valid account, authentication (password or SSH key), read access to the source and write access to the destination.

```bash
# Test SSH access from your local machine
ssh user@host

# Leave the remote session before using SCP locally
exit
```

On Windows, check that the OpenSSH client is available:

```powershell
Get-Command scp, ssh
```

If missing, install the OpenSSH Client from Windows Optional Features, or run this in an elevated PowerShell terminal:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

## 3. Upload — Local machine to remote machine

**Direction:** Local → Remote. The remote address goes at the end of the command.

```bash
scp LOCAL_FILE user@host:REMOTE_DIRECTORY
```

### Linux / macOS (Bash)

```bash
# Upload a file from the current directory to the remote home directory
scp archive.zip user@host:~/

# Upload using explicit source and destination paths
scp /home/localuser/Downloads/archive.zip user@host:/home/user/uploads/

# Upload and rename the file on the remote machine
scp archive.zip user@host:~/backup.zip
```

### Windows (PowerShell)

```powershell
# Upload a file from your Windows Downloads folder to the Linux server
scp "$HOME\Downloads\archive.zip" user@host:/home/user/

# Upload a file from the current PowerShell directory
scp ".\archive.zip" user@host:~/

# Upload a file whose local path contains spaces
scp "C:\My Files\archive.zip" user@host:/home/user/uploads/
```

In the first PowerShell example, `$HOME\Downloads\archive.zip` is the local source and `user@host:/home/user/` is the remote destination. The resulting remote file is `/home/user/archive.zip`.

## 4. Download — Remote machine to local machine

**Direction:** Remote → Local. The remote address goes at the beginning of the command.

```bash
scp user@host:REMOTE_FILE LOCAL_DIRECTORY
```

### Linux / macOS (Bash)

```bash
# Download a remote file into the current local directory
scp user@host:~/archive.zip .

# Download into a specific local folder
scp user@host:/home/user/archive.zip ~/Downloads/

# Download and rename the file locally
scp user@host:~/archive.zip ./backup.zip
```

### Windows (PowerShell)

```powershell
# Download a remote Linux file into Windows Downloads
scp user@host:/home/user/archive.zip "$HOME\Downloads"

# Download into the current PowerShell directory
scp user@host:~/archive.zip .

# Download into a specific Windows directory (must exist)
scp user@host:/home/user/archive.zip "C:\Projects"

# Download and rename the file locally
scp user@host:~/archive.zip "$HOME\Downloads\backup.zip"
```

In the first PowerShell example, `user@host:/home/user/archive.zip` is the remote source and `$HOME\Downloads` is the local destination. The resulting local file is `Downloads\archive.zip` in your Windows home directory.

## 5. Copy an entire directory or multiple files

Use `-r` to copy a directory and its contents recursively.

### Linux / macOS (Bash)

```bash
# Upload an entire directory
scp -r ./project user@host:~/

# Download an entire directory
scp -r user@host:~/project .

# Upload multiple files to an existing remote directory
scp file1.txt file2.txt user@host:~/uploads/
```

### Windows (PowerShell)

```powershell
# Upload a Windows directory to the remote home directory
scp -r "$HOME\Documents\project" user@host:~/

# Download a remote directory into Windows Downloads
scp -r user@host:/home/user/project "$HOME\Downloads"

# Upload multiple files
scp ".\file1.txt" ".\file2.txt" user@host:~/uploads/
```

## 6. Connect using a hostname, IP or SSH alias

Replace `user` and `host` with your actual login and host. Use an IP address (including a reachable Tailscale IP), DNS hostname or existing SSH configuration alias.

```bash
# Example IP (replace it with the real address)
scp archive.zip user@192.168.1.50:~/

# Example SSH alias configured in ~/.ssh/config
scp archive.zip homeserver:~/
scp homeserver:~/archive.zip .
```

If `homeserver` is already configured with its hostname, username, port and key, SCP uses the same SSH configuration as `ssh homeserver`.

## 7. Custom ports and SSH keys

```bash
# Linux/macOS: upload using port 2222
scp -P 2222 archive.zip user@host:~/

# Linux/macOS: download using a specific private key
scp -i ~/.ssh/id_ed25519 user@host:~/archive.zip .
```

```powershell
# PowerShell: upload using a custom SSH port and identity
scp -P 2222 -i "$HOME\.ssh\id_ed25519" ".\archive.zip" user@host:~/

# PowerShell: download using the same port and identity
scp -P 2222 -i "$HOME\.ssh\id_ed25519" user@host:~/archive.zip "$HOME\Downloads"
```

| Option | Meaning |
|---|---|
| `-r` | Recursively copy directories |
| `-P 2222` | Set the SSH port (uppercase P) |
| `-p` | Preserve timestamps and file mode bits where supported |
| `-i PATH` | Select an SSH private key |
| `-C` | Enable compression during transfer |
| `-v` | Verbose output for troubleshooting |
| `-q` | Quiet mode |

Note: `ssh` uses lowercase `-p` for the port; `scp` uses uppercase `-P`.

## 8. Verify and troubleshoot

```bash
# Check an uploaded file on the remote Linux server
ssh user@host 'ls -lh ~/archive.zip'

# Check a downloaded file locally on Linux/macOS
ls -lh ./archive.zip
```

```powershell
# Check a downloaded file in Windows Downloads
Get-Item "$HOME\Downloads\archive.zip"

# Verify the SSH port is reachable (default: 22)
Test-NetConnection host -Port 22
```

| Error | What to check |
|---|---|
| Permission denied (publickey/password) | Username, authentication and SSH key configuration |
| Permission denied when writing | Destination directory ownership and write permissions |
| No such file or directory | Source path and existence of destination directory |
| Connection refused / timed out | Host address, SSH service, network, firewall and port |
| `scp` not recognized | Install or enable the OpenSSH client |

Create a missing destination directory before transferring files:

```bash
ssh user@host 'mkdir -p ~/uploads'
```

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\Downloads\received"
```

## 9. Precautions

- SCP can overwrite existing destination files. Check paths before running a transfer.
- Quote paths containing spaces. Use Windows paths for local Windows files and Linux paths for a remote Linux server.
- Verify unfamiliar SSH host keys through a trusted channel before accepting them.
- Never share your private SSH key or include credentials in a public repository.
- Modern OpenSSH SCP uses SFTP by default; an older server may need compatibility troubleshooting.

## 10. References and related sheets

- [OpenSSH SCP manual](https://man.openbsd.org/scp) or `man scp` on Linux/macOS.
- [Linux ZIP & UNZIP](../linux/zip-unzip.md)
- [PowerShell ZIP & UNZIP](../powershell/zip-unzip.md)

---

*Updated using **Project Documentation OS** — Technical Documentation, Knowledge Management and a lightweight Docs as Code / Diátaxis approach. Syntax and document links reviewed; actual remote transfers and PowerShell execution not tested.*
