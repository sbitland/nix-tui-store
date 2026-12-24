# nix-tui-store

A small terminal UI for browsing and installing packages from your current Nix/NixOS `nixpkgs` repositories.

Built as a single Python script (standard library only, uses `curses`) so it runs on a typical NixOS system without extra Python dependencies.

## Features

- Browse/search packages from `nixpkgs` using `nix search nixpkgs --json <query>`
- View package attribute, name, version, and description
- **Queue / "download later" list**: add multiple packages to a saved list, remove them later, then select which ones to install/try using the built-in install methods
- Multiple install / try actions per package:
  - **Try it out (nix-shell)**: `nix-shell -p <package> --run 'exec "$SHELL" -i'` (keeps the package's `bin` on `PATH` in the interactive shell)
  - **Try it out (flakes)**: `nix shell nixpkgs#<package> -c $SHELL`
  - **Single-user install (nix-env)**: `nix-env -iA nixpkgs.<package>`
    - Falls back to `nix profile install nixpkgs#<package>` if your profile is not compatible with `nix-env`
  - **Single-user install (flakes profile)**: `nix profile install nixpkgs#<package>`
  - **Home Manager (declarative)**: adds the package to `home.packages` in `home.nix`
  - **System-wide (NixOS)**: adds the package to `environment.systemPackages` in `configuration.nix`

## Safety / sudo lock

Config-editing actions are locked unless the script is run as root (e.g. with `sudo`):

- **System-wide install** edits `/etc/nixos/configuration.nix` (or `$NIXOS_CONFIG` if it points to a `.nix` file)
- **Home Manager install** edits `/etc/nixos/home.nix` (or `$NIXOS_HOME_CONFIG` if it points to a `.nix` file)

This is intentional because on a typical NixOS setup these files are root-owned.

## Requirements

- Nix with `nix-command` / flakes available (`nix search`, `nix shell`, `nix profile`, `nix-shell`)
- Python 3 (for the TUI)
- A `nixpkgs` flake/reference resolvable by your Nix installation (matches the current system setup)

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

Run with sudo to enable config-editing install options (Home Manager / system-wide):

```bash
sudo nix-tui-store
```

### Keys

**Search screen**
- Type: enter a search query
- `Enter`: run search
- `Up` / `Down`: select a package
- `Space`: add/remove selected package to the install/download list (queue)
- `L` / `Ctrl-L`: open the queue/list screen (`l` also works when the query is empty)
- `Tab` / `Right`: open package details/actions
- `Backspace`: delete character
- `Esc`: clear query / quit
- `q`: quit (when query is empty)

**Package details**
- `a` / `Space`: add/remove package from the queue
- `t`: try in a temporary shell (`nix-shell -p <package> --run 'exec "$SHELL" -i'`)
- `f`: try with flakes (`nix shell nixpkgs#<package> -c $SHELL`)
- `i`: install for current user (`nix-env -iA nixpkgs.<package>`)
- `p`: install with flakes profile (`nix profile install nixpkgs#<package>`)
- `h`: add to `home.packages` in `home.nix` (root/sudo only)
- `s`: add to `environment.systemPackages` in `configuration.nix` (root/sudo only)
- `S`: add to config and run `nixos-rebuild switch` (root/sudo only)
- `b` / `Esc`: back

**Queue / download-later list**
- `Space`: mark/unmark a package
- `a`: mark/unmark all
- `n`: clear marks
- `d` / `Del`: remove marked (or current) package(s) from the list
- `Enter`: choose an action for marked package(s) (download/build only, try, install, add to HM/system config, etc.)
- `b` / `Esc`: back

The queue is saved to `~/.local/share/nix-tui-store/queue.json` (or under `$XDG_DATA_HOME`), so you can add packages now and come back later.

## Notes

- Search results come from `nix search nixpkgs --json`, so they reflect the `nixpkgs` your Nix installation resolves.
- The config editor looks for an active `environment.systemPackages = [ ... ];` or `home.packages = [ ... ];` block and inserts the selected attribute. Commented-out example blocks are ignored.
- A backup file (`*.nix-tui-store.bak`) is created on the first edit (if it doesn't already exist).
- After a system-wide or NixOS Home-Manager-module change, apply it with:

```bash
sudo nixos-rebuild switch
```

- For standalone Home Manager setups, apply with:

```bash
home-manager switch
```

## License

MIT (feel free to change/adapt for your setup).
