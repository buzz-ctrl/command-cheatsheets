# ZIP & UNZIP — Cheat Sheet

> Platform: Linux, Info-ZIP command-line tools  
> Scope: ZIP archive creation, inspection, extraction and integrity checks

## Installation

On Debian / Ubuntu:

```bash
sudo apt update
sudo apt install zip unzip
```

Check versions:

```bash
zip -v
unzip -v
```

## Basic syntax

```bash
zip [options] archive.zip file_or_directory ...
unzip [options] archive.zip [file_patterns] [-d destination/]
```

## ZIP — Create and modify archives

| Command | Description |
| --- | --- |
| `zip archive.zip file.txt` | Add one file |
| `zip archive.zip file1.txt file2.txt` | Add multiple files |
| `zip -r archive.zip folder/` | Recursively archive a directory |
| `zip -r ../archive.zip .` | Archive the current directory into its parent |
| `zip -r archive.zip folder1/ folder2/` | Archive multiple directories |
| `zip -r -9 archive.zip folder/` | Maximum compression |
| `zip -r -0 archive.zip folder/` | Store without compression |
| `zip -r -q archive.zip folder/` | Suppress normal output |
| `zip -r -e archive.zip folder/` | Prompt for a password (legacy encryption; see precautions) |
| `zip -u archive.zip file.txt` | Update if newer, or add if absent |
| `zip -d archive.zip file.txt` | Delete an entry from the archive |
| `zip -T archive.zip` | Test archive integrity |

## UNZIP — Inspect and extract archives

| Command | Description |
| --- | --- |
| `unzip archive.zip` | Extract into the current directory |
| `unzip archive.zip -d output/` | Extract into a destination directory |
| `unzip -l archive.zip` | List archive entries and sizes |
| `unzip -t archive.zip` | Test archive integrity without extracting |
| `unzip -o archive.zip` | Overwrite existing files without prompting |
| `unzip -n archive.zip` | Never overwrite existing files |
| `unzip -q archive.zip` | Suppress normal output |
| `unzip archive.zip file.txt` | Extract a specific entry |
| `unzip archive.zip "*.py"` | Extract entries matching a pattern |
| `unzip archive.zip -x "*.log"` | Exclude matching entries during extraction |
| `unzip -p archive.zip file.txt` | Write one entry to standard output |

## Common compression options

| ZIP option | Meaning |
| --- | --- |
| `-0` | No compression |
| `-1` | Fastest compression |
| `-6` | Default compression level |
| `-9` | Maximum compression; may be slower |
| `-r` | Recurse through directories |
| `-x` | Exclude matching archive paths |
| `-y` | Store symbolic links as links instead of following their targets (Unix) |

## Practical examples

### Archive a project directory

Run from the parent directory. Use a new archive filename: updating an existing archive can retain old entries.

```bash
zip -r -9 project-source.zip project/ \
    -x '*/.git/*' '*/node_modules/*' \
       '*/.venv/*' '*/__pycache__/*' \
       '*/.env' '*/.env.*' \
       '*/secrets/*' '*.pem' '*.key' '*.log'
```

Patterns are quoted so that ZIP, not the shell, handles matching. This exclusion list is not a comprehensive secret scanner; customize it for your project.

### Archive the contents without the parent directory

```bash
cd project/
zip -r ../project.zip .
```

### Make a timestamped backup

```bash
zip -r "backup-$(date +%Y-%m-%d_%H-%M-%S).zip" project/
```

### Inspect and safely extract

```bash
unzip -l project.zip
unzip -t project.zip
mkdir -p extracted/
unzip -n project.zip -d extracted/
```

### Check archive size

```bash
ls -lh project.zip
```

## Precautions and troubleshooting

- `zip` updates an existing archive by default; excluded files already present may remain. Start with a new archive for a clean snapshot.
- `zip -d` modifies the archive; `unzip -o` overwrites destination files. Back up important data first; prefer `unzip -n` when unsure.
- Info-ZIP `zip -e` uses legacy ZIP encryption and is not appropriate for protecting sensitive data against a capable attacker. Never pass passwords as command-line arguments.
- Inspect archives before sharing. Exclusion patterns alone cannot guarantee that credentials, database dumps or private files are absent.
- Extract untrusted archives only in a controlled, disposable location with limited privileges and sufficient disk space; inspect paths and symlinks.
- If ZIP reports `Nothing to do!`, check your current directory and source paths. If UNZIP reports a corrupt archive, run `unzip -t` and obtain a fresh copy if needed.
- A successful integrity test checks archive data, not whether the archive is safe or contains the intended files.

## References and validation

Local Info-ZIP manuals: `man zip`, `man unzip`; command help: `zip -h`, `unzip -h`.

**Verified in a disposable Linux environment (5 December 2026):** Info-ZIP Zip 3.0 and UnZip 6.00. Tested recursive compression with exclusions, archive integrity checks, listing, destination extraction, overwrite and no-overwrite behavior, pattern extraction, standard-output extraction, archiving directory contents, adding and deleting entries. All representative checks passed.

**Not tested:** password prompts, symbolic-link handling, package installation, timestamped backup and other operating systems.

## Documentation attribution

Prepared with **Project Documentation OS** — Technical Documentation, Knowledge Management and its documentation quality gate.
