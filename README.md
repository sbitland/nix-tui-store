# nix-tui-store

A small terminal UI for browsing and installing packages from your current Nix/NixOS `nixpkgs` repositories.

Built as a single Python script (standard library only, uses `curses`) so it runs on a typical NixOS system without extra Python dependencies.

## Features

- Browse/search packages from `nixpkgs` using `nix search nixpkgs --json <query>`
- View package attribute, name, version, and description
- Three install actions per package:
  - **Try it out** (temporary shell): `nix-shell -p <package>`
  - **Single-user install**: `nix-env -iA nixpkgs.<package>`
    - Falls back to `nix profile install nixpkgs#<package>` if your profile is not compatible with `nix-env`
  - **System-wide install** (NixOS): adds the package to `environment.systemPackages` in `configuration.nix`

## Safety / sudo lock

The **system-wide install** option is locked unless the script is run as root (e.g. with `sudo`).

This is intentional because it edits `/etc/nixos/configuration.nix` (or `$NIXOS_CONFIG` if it points to a `.nix` file).

## Requirements

- Nix with flakes/`nix` command available (`nix search`, `nix-shell`)
- Python 3 (for the TUI)
- A NixOS/nixpkgs channel or flake reference available as `nixpkgs` (matches the current system setup)

## Install

Copy the script to `~/.local/bin` and make it executable:

```bash
mkdir -p ~/.local/bin
cp nix-tui-store ~/.local/bin/nix-tui-store
chmod +x ~/.local/bin/nix-tui-store
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

Run as your normal user:

```bash
nix-tui-store
```

Run with sudo to enable the system-wide install option:

```bash
sudo nix-tui-store
```

### Keys

**Search screen**
- Type: enter a search query
- `Enter`: run search
- `Up` / `Down`: select a package
- `Tab` / `Right`: open package details/actions
- `Backspace`: delete character
- `Esc`: clear query / quit
- `q`: quit (when query is empty)

**Package details**
- `t`: try in a temporary shell (`nix-shell -p <package>`)
- `i`: install for current user (`nix-env -iA nixpkgs.<package>`)
- `s`: add to `environment.systemPackages` in `configuration.nix` (root only)
- `S`: add to config and run `nixos-rebuild switch` (root only)
- `b` / `Esc`: back

## Notes

- Search results come from `nix search nixpkgs --json`, so they reflect the `nixpkgs` your Nix installation resolves.
- The config editor looks for an `environment.systemPackages = [ ... ];` block and inserts the selected attribute.
- A backup file (`configuration.nix.nix-tui-store.bak`) is created on the first edit (if it doesn't already exist).
- After a system-wide config change, apply it with:

```bash
sudo nixos-rebuild switch
```

## License

MIT (feel free to change/adapt for your setup).
