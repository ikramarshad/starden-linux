# Starden for Linux (free)

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/ikramarshad)

Keep photos, videos and files in **one encrypted vault file** that works fully offline. No account, no server, no
tracking, no ads. A vault made on Linux also opens in Starden on Windows and Android, and the other way round.

<p align="center"><img src="screenshots/05-vault.png" alt="An open Starden vault with a folder, a text file and a photo" width="760"></p>

- **Version:** 1.0.2 · **License:** free to use, see [LICENSE](LICENSE) · **Source code:** on request, see [below](#source-code)
- **Download:** the [packages](packages) folder (`.rpm`, `.deb` and portable `.tar.gz`), direct links below
- **Tested on:** Red Hat Enterprise Linux 9 and 10 (Rocky Linux 9 and 10), Ubuntu 24.04
- **Older versions:** [1.0.1](https://github.com/ikramarshad/starden-linux/tree/72650976740efdf38b623b133ef6f06024c5b915/packages) stays available

## New in 1.0.2

Organize files **inside** the vault, without taking them out first:

- **Cut, copy and paste** (Ctrl+X, Ctrl+C, Ctrl+V), also on the right-click menu. A cut only changes the vault's
  list of files, so it is instant; a copy is encrypted again as a file of its own.
- **Move to folder:** pick a folder from the vault's folder tree, or make a new one on the way.
- **File information** (Alt+Enter): name, type, size, also of a whole folder with everything inside it, what a
  folder holds, where it is, and its date.
- **Rename** (F2), remove (Delete) and select all (Ctrl+A).
- The clipboard is Starden's own: file names never reach the desktop's clipboard, and it is emptied when the vault
  locks.
- Command line: new `mv`, `cp` and `stat` commands.

Vaults stay compatible: 1.0.1 and 1.0.2 open the same files.

## Which download?

| You want | Pick | Download |
|---|---|---|
| The app, nothing else to install | **starden** (full): carries its own Java, ~85 MB | [.rpm](https://github.com/ikramarshad/starden-linux/raw/main/packages/full/starden-1.0.2-1.x86_64.rpm) · [.deb](https://github.com/ikramarshad/starden-linux/raw/main/packages/full/starden_1.0.2_amd64.deb) · [.tar.gz](https://github.com/ikramarshad/starden-linux/raw/main/packages/full/starden-1.0.2-x86_64.tar.gz) |
| The app, using the system's Java 21+ | **starden-light**: ~50 MB, see [requirements-light.txt](requirements-light.txt) | [.rpm](https://github.com/ikramarshad/starden-linux/raw/main/packages/light/starden-light-1.0.2-1.x86_64.rpm) · [.deb](https://github.com/ikramarshad/starden-linux/raw/main/packages/light/starden-light_1.0.2_amd64.deb) · [.tar.gz](https://github.com/ikramarshad/starden-linux/raw/main/packages/light/starden-light-1.0.2-x86_64.tar.gz) |
| A server or a terminal, no screen | **starden-cli**: command line only, ~21 MB | [.rpm](https://github.com/ikramarshad/starden-linux/raw/main/packages/command-line/starden-cli-1.0.2-1.x86_64.rpm) · [.deb](https://github.com/ikramarshad/starden-linux/raw/main/packages/command-line/starden-cli_1.0.2_amd64.deb) · [.tar.gz](https://github.com/ikramarshad/starden-linux/raw/main/packages/command-line/starden-cli-1.0.2-x86_64.tar.gz) |

Each comes as `.rpm` (Red Hat 9+, Rocky, Alma, Fedora), `.deb` (Debian, Ubuntu) and `.tar.gz` (any distribution
with glibc 2.29 or newer, nothing to install). `starden` and `starden-light` can't be installed together.

```bash
# Red Hat / Rocky / Alma / Fedora
sudo dnf install ./starden-1.0.2-1.x86_64.rpm
# Debian / Ubuntu
sudo apt install ./starden_1.0.2_amd64.deb
# Portable: unpack anywhere and run
tar xzf starden-1.0.2-x86_64.tar.gz && ./Starden/bin/Starden
```

Checksums and VirusTotal reports for every file: see [below](#checksums-and-virus-scans).

## Checksums and virus scans

The VirusTotal results for version 1.0.2 will be added here once the files have been checked. The `.tar.gz` files
hold the same programs as the `.rpm` and `.deb` and aren't uploaded separately, so they show only their checksum.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `starden-1.0.2-1.x86_64.rpm` | `e4a1c7f05143143e2b558b3dbfa09407d65bd3f164981ab987218c61597bdb46` | not checked yet |
| `starden_1.0.2_amd64.deb` | `221b0335a36536e5122f8abf58b2875fe8a376f7645d7f79a825de16e8409edd` | not checked yet |
| `starden-1.0.2-x86_64.tar.gz` | `ea872b25971a3fa680a22071cf7b2b25ab1156e745cef9813e59b1b1e336eae0` | not uploaded |
| `starden-light-1.0.2-1.x86_64.rpm` | `e487aaf0f4bb5013aebfeb19272476d05b16ebc45328263815f874c8d9eda16a` | not checked yet |
| `starden-light_1.0.2_amd64.deb` | `fc41973300c9a05107c9e73301a71d43baf607eb191540a63f352cbb8f8b2c26` | not checked yet |
| `starden-light-1.0.2-x86_64.tar.gz` | `38bdf2de73f5f4bc1a0ac01071fe918f9b1d0d4e3a8b2949aaf0ecd573c4b7b5` | not uploaded |
| `starden-cli-1.0.2-1.x86_64.rpm` | `7e6cab9692b11eacc3bc73316742ee2c2ccaffff13b7dbd2ac9090d1878b8cdb` | not checked yet |
| `starden-cli_1.0.2_amd64.deb` | `53b32f6d6353a21ec714d32478ae9f723b87093c87f7d98a3f47ff7b459ffa31` | not checked yet |
| `starden-cli-1.0.2-x86_64.tar.gz` | `9a69c3d896924642a3a1270dd61b5184466cd5a2f900897de478e84f4abd678e` | not uploaded |

Check a download: `sha256sum <file>` and compare with the table, or run `sha256sum -c SHA256SUMS.txt` in the
`packages` folder.

## What it does

- **One file per vault** (`.starden`). Files and folders go in; names, sizes and folders are encrypted too.
- **Basic, Strong or Maximum protection:** 1, 2 or 3 passwords. All are typed on one screen and checked together,
  so a wrong try never shows which one was wrong, and the file never shows how many there are.
- **Strong encryption:** Argon2id turns the passwords into a key (slow on purpose, so guessing is expensive), and
  every piece of every file is encrypted twice, with AES-256-GCM and ChaCha20-Poly1305. A changed or damaged piece
  is noticed. See [How it works](#how-it-works).
- **Copy or move** when adding: move deletes the originals only after the vault's copy has been checked.
- **Organize inside the vault:** cut, copy, paste, move to folder, rename and file information (with folder sizes).
- **Viewers that never write to the disk:** photos, videos, sound, PDF and text are decrypted in memory only.
- **Optional recovery key:** off unless you turn it on. It is shown once to print or write down, and opens the vault
  if you forget the passwords. Whoever has the paper can open the vault, so keep it as safe as the vault.
- **Damage handling:** spare copies of the vault's key area, a "Check vault" command, and saving the readable
  parts of a damaged file instead of losing all of it.
- **Privacy on your computer:** file names never go into the desktop's "Recent files", the password keyboard is
  your own (an on-screen keyboard is there if you want it), and the vault locks after 5 minutes without use.
- **Warns about cloud folders:** a vault inside OneDrive, Dropbox, Google Drive or Nextcloud can be damaged by a
  sync in the middle of a save, so Starden tells you when it is in one.

The free version holds **500 MB per vault**, with all the security and all the viewers. Files already in a vault can
always be opened and taken out.

## Screenshots

All taken with a test vault and made-up files.

| | |
|---|---|
| ![Start screen](screenshots/01-start.png) Start: create or open a vault | ![New vault](screenshots/02-new-vault.png) Choose 1, 2 or 3 passwords |
| ![Choosing a password](screenshots/03-choose-password.png) The star covers its eyes while you type | ![Copy or move](screenshots/04-copy-or-move.png) Copy or move, asked on every add |
| ![Photo viewer](screenshots/06-photo-viewer.png) Viewers decrypt into memory only | ![Wrong password](screenshots/07-unlock-wrong-password.png) All passwords on one screen; a wrong try never says which |
| ![Recovery key](screenshots/08-recovery-key.png) Optional recovery key, shown once (test key) | ![Settings](screenshots/09-settings.png) Settings |

## How it works

This is the design in plain words. The source code isn't published (see [Source code](#source-code)), but
nothing here depends on keeping the design secret: the security comes from the passwords and well-known
cryptography, not from hiding how it works.

### 1. Unlock: passwords become one key

```mermaid
flowchart LR
  P1[Password 1] --> A1[Argon2id<br/>256 MB, 3 passes]
  A1 --> P2[Password 2<br/>+ result]
  P2 --> A2[Argon2id]
  A2 --> P3[Password 3<br/>+ result]
  P3 --> A3[Argon2id]
  A3 --> K[Key that unwraps<br/>the vault's master key<br/>in memory only]
```

- Each password is run through **Argon2id** together with the result of the one before it, so the order matters
  and the last result is the key. Argon2id needs 256 MB of memory and several passes for every single guess,
  which makes guessing slow and expensive even on graphics cards.
- **All passwords are checked together.** Only the complete, correct list opens the vault. The file holds no
  check value for a single password, so nobody (not even the app) can test password 1 on its own.
- The file never shows how many passwords it has. With Basic (1 password) the chain is simply shorter.
- The optional **recovery key** is a second, random key (32 characters) that can unwrap the same master key. When it
  is off, its place in the file is random bytes, so the file doesn't show whether a recovery key exists.

### 2. Lock: every piece is encrypted twice and sealed

```mermaid
flowchart LR
  F[Your file] --> B[Split into<br/>64 KB pieces]
  B --> L1[Layer 1<br/>AES-256-GCM]
  L1 --> L2[Layer 2<br/>ChaCha20-Poly1305]
  L2 --> S[Sealed piece]
```

- Two different ciphers from two different designs: breaking a file would mean breaking both.
- Every piece gets its own keys and is tied to its file and its place in it. A piece that is changed, moved to
  another file, swapped, cut off, or replaced with an old copy fails its seal and is reported, never shown.
- File names, folder names and sizes are encrypted too, in the vault's own list of files (the ledger), which is
  sealed the same way and kept in two copies.

### 3. Store: one file that looks like random noise

There is no readable header, name or marker in a `.starden` file. A made-up example of what the first bytes of any
vault look like:

```text
example only, not a real vault:
00000000  7c 1e 04 bd e8 2f 5a 90  1c 6e b3 7d 22 f8 e0 15  ||....../Z..n.}"...|
00000010  9a c4 d9 b2 6f 13 8e 47  0c 5d a1 f9 3b 68 4e 02  |....o..G.]..;hN.|
```

- **Safe saving:** a change is written, synced, read back and checked before it counts, and the previous complete
  state is kept until then. A crash or power cut in the middle of a save doesn't ruin the vault.
- **Spare copies** of the small key area at the start of the file are kept inside the file, so damage there is
  repaired when the vault opens.
- Only the changed pieces are rewritten, so saving stays fast even for a big vault. "Make the file smaller" gives
  freed space back.

### 4. Use: nothing readable is left behind

- Photos, videos, sound, PDF and text open in **viewers that decrypt into memory**. Videos are decrypted piece by
  piece as they play, through a local address with a random secret that only the app knows.
- After 5 minutes without use the vault locks and the keys are wiped from memory.
- Starden never connects to the internet for your files: no account, no server, no telemetry.

### What it can't protect against

Being honest about the limits matters for a security app:

- A computer that already runs malware (a keylogger or screen recorder) can see what you type and what you open.
- Files you take out of the vault are normal, unencrypted files again.
- Files deleted with "move" may still be found on the disk by recovery tools, especially on SSDs.
- A forgotten password can't be recovered, unless you turned on the recovery key.

## Command line (starden-cli)

For servers and terminals. Start it with no arguments and type everything at its own `starden>` prompt, not on the
shell's command line: what you type in the shell is saved in its history and visible in the list of running programs.
Starden keeps no history and never shows passwords.

```
$ starden-cli
starden> create ~/vaults/Work
starden> open ~/vaults/Work.starden
Work:/> add ~/Documents/contracts
Work:/> ls
Work:/> extract contracts ~/out
Work:/> verify
Work:/> lock
```

Other commands: `cd`, `mkdir`, `rm`, `mv` (move or rename), `cp` (copy inside the vault), `stat` (size and date), `info`, `passwords`, `recoverykey on|new|off`, `openkey` (open with the
recovery key), `recover` (save the readable parts of a damaged file), `clear`, `help`, `exit`.

## Good to know

- **Forgotten passwords can't be recovered**, by you or anyone else, unless you turned on the recovery key.
- **Keep a copy.** One file is easy to back up: use "Save a copy" (or copy the file while the vault is locked) to a
  USB stick or another disk.
- **Linux can't block screenshots.** On X11 every program can read the screen, so Starden can't hide its window
  from screen capture here, unlike on Windows and Android.
- **Video on Red Hat, Rocky and Alma:** MP4/H.264 playback inside the app needs `ffmpeg-libs` from RPM Fusion.
  Without it, take the video out of the vault and play it in another player.
- **Hidden vault** (a second set of passwords for a second space in the same file) is part of Starden Pro on
  Windows and Android. Pro is sold separately on each platform and isn't available for Linux yet.

## Other platforms

- **Windows:** Starden in the Microsoft Store (free, with an optional Pro upgrade).
- **Android:** Starden on Google Play (free, with an optional Pro upgrade).

## Source code

This repository holds the free Linux packages and their documentation, not the source code. If you need the source
code (for an audit, a company or a project of your own), get in touch by opening an [issue](../../issues).

## Questions and problems

Open an [issue](../../issues). For a security problem, please use **Security → Report a vulnerability** in this
repository instead of a public issue. Never attach a vault file or share a password.

## Support

Starden for Linux is free. If it's useful to you, you can support my work on
[GitHub Sponsors](https://github.com/sponsors/ikramarshad) ❤ (one-time from $3 or monthly from $2).
