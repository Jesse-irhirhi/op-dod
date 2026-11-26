# termux-tools

A small command-line toolbox for Termux. Currently has one command, `fill`,
which duplicates files from a source folder into a destination folder,
repeatedly, until the duplicates reach a target size you choose — with a
safety floor so it never actually runs your device down to 0 bytes free.

## Why

Sometimes you want to deliberately consume a known amount of storage on an
Android device (testing low-storage behavior, reserving space so other apps
can't eat it, etc.) by duplicating real files you already have, rather than
writing junk/random data.

## Requirements

- [Termux](https://termux.dev/) (or any Linux environment with Python 3)
- Python 3 (`pkg install python` on Termux, if not already installed)

No external Python packages are required — only the standard library.

## Install

```sh
git clone https://github.com/<your-username>/termux-tools.git
mkdir -p ~/bin
cp termux-tools/bin/tools ~/bin/tools
chmod +x ~/bin/tools
```

Make sure `~/bin` is on your `PATH`. Add this to `~/.bashrc` (or `~/.zshrc`)
if it isn't already there:

```sh
export PATH="$HOME/bin:$PATH"
```

Then `source ~/.bashrc` (or restart Termux).

On Termux, if you want to point `fill` at shared storage (Downloads, DCIM,
etc.) rather than Termux's own private storage, run this once and allow the
permission prompt:

```sh
termux-setup-storage
```

## Usage

```sh
tools fill <source_dir> <dest_dir> [target_size] [buffer_size] [-y] [--dry-run]
```

- `source_dir` — folder whose files get duplicated. Only files directly
  inside it are used; it does not recurse into subfolders.
- `dest_dir` — folder the duplicates are written into (created if missing).
- `target_size` — how much space the duplicates should take up in total,
  e.g. `500M`, `2G`, `1024` (plain numbers are MB). If omitted, you'll be
  asked for it interactively.
- `buffer_size` — stop early if real free space on the device drops to this
  much (default `200M`). This is a safety net independent of `target_size`,
  so you never run storage down to 0 bytes free even if you ask for more
  than actually fits.
- `-y`, `--yes` — skip the confirmation prompt.
- `--dry-run` — show what would happen (source size, estimated passes)
  without copying anything.

### Examples

```sh
# Ask interactively for the target size
tools fill ~/storage/shared/DCIM/Camera ~/storage/shared/duplicates

# Duplicate until ~2GB of copies exist, non-interactively
tools fill ~/storage/shared/DCIM/Camera ~/storage/shared/duplicates 2G -y

# Preview without copying anything
tools fill ~/storage/shared/DCIM/Camera ~/storage/shared/duplicates 2G --dry-run
```

While running, you'll see a live progress bar:

```
[##########..................]  38%  1.9MB/5.0MB  files:4  1.9MB/s  eta:1s  free:11.4MB
```

### Resuming

`fill` is safe to interrupt with Ctrl+C. Re-running the exact same command
later picks up where it left off — it recognizes duplicates it already made
(named `<n>_<original filename>` in `dest_dir`) and continues counting
towards the same target instead of starting over or renaming over existing
files.

### Clearing duplicates

```sh
tools clear <dest_dir>
```

Deletes everything `fill` put in `dest_dir`, after asking you to confirm.
This is how you give the space back.

## Notes / caveats

- `fill` can overshoot `target_size` by up to the size of one source file,
  since it checks progress between files, not mid-copy.
- The safety floor (`buffer_size`) is checked via free space reported by the
  OS; on a filesystem with reserved blocks for the root user (e.g. ext4),
  a root process can sometimes write slightly past what `df`-style tools
  report as "0 available." This doesn't apply to normal (non-root) Termux
  usage.
- `source_dir` and `dest_dir` can't be the same folder (refused on purpose,
  to avoid duplicating duplicates on repeated runs).

## License

MIT — see [LICENSE](LICENSE).
