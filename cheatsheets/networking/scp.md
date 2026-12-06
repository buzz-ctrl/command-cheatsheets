# SCP — Cheat Sheet

> Platform: OpenSSH SCP (Linux/macOS and Windows OpenSSH).
> Verification: syntax reviewed; remote transfers not runtime-tested.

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

## Examples

```bash
# Upload to the home server
scp archive.zip user@host:~/

# Download from the home server
scp user@host:~/archive.zip .

# Check that the uploaded file exists
ssh user@host 'ls -lh ~/archive.zip'
```

Run these commands from your local terminal. SSH access is required. Existing destination files may be overwritten. Verify unfamiliar SSH host keys through a trusted channel before accepting them. Use `man scp` for the full reference.

Related: [ZIP & UNZIP](../linux/zip-unzip.md) for packaging files before transfer.

---

*Documentation prepared using Project Documentation OS — Technical Documentation, following a lightweight Docs as Code / Diátaxis reference approach. Commands reviewed; remote transfers not runtime-tested.*
