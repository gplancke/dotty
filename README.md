# Dotty

Set up a Mac or Linux machine with Ansible, Homebrew, Mise and chezmoi.

## Bootstrap a machine

Open a terminal as your regular user. You’ll need internet access, `curl`, sudo access and the Dotty vault password.

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/gplancke/dotty/main/bootstrap.sh)"
```

[Read the script](bootstrap.sh) before running it. It installs missing prerequisites, clones or updates Dotty in `~/.local/share/dotty` and installs the Ansible collections.

1. Choose **1** for dev, **2** for full or **3** for minimal.
2. Enter **y** for desktop apps or press **Enter** to skip them. For a development machine, pressing **Enter** at both prompts selects dev without the desktop apps.
3. Enter the **vault password** to decrypt the key for your dotfiles. At the Ansible **BECOME password** prompt, enter your local sudo password.

Check the final summary for skipped packages, then open a new terminal so Homebrew and Mise are on your PATH.

## What each mode installs

Each row adds to the one above it. The [Homebrew and Mise lists](roles/user-packages/vars/main.yml) and [system package lists](roles/system-packages/vars/main.yml) have the exact packages for each OS.

| Mode | What you get |
| --- | --- |
| **minimal** • 3 | Build tools, user directories, chezmoi dotfiles, Homebrew and Mise. Includes age, fd, fzf, jq, ImageMagick, zoxide, Go, Node.js, npm, Python, uv and nightly Rust. Skips shell customization and plugins. |
| **dev** • 1, default | Adds Git LFS, GitHub CLI, Docker CLI, uncloud (`uc`), Perseus Kluster (`pk`), Neovim, tmux, Nushell, Starship, Bun, pnpm, TypeScript, Ruff and language servers. Configures the shell, plugins and themes. |
| **full** • 2 | Adds Flutter, Java, Ruby, DuckDB, Fossil, lazydocker, Trivy, ttyd and other platform tools. Choose **y** at the GUI prompt for the desktop apps below. |

**Desktop apps.** With full mode and GUI enabled, macOS gets Bitwarden, Obsidian, Tailscale, Raycast, Ghostty, AltTab and OrbStack. Linux gets Bitwarden and Obsidian via Flatpak. The GUI prompt controls this list only. Developer casks such as Claude Code, Codex and fonts are selected by mode even when you answer **n**.

**Docker.** On Linux, Dotty also installs Docker Engine in minimal mode unless running inside a container. On macOS, the CLI needs a runtime such as OrbStack or Colima. Dotty does not install Docker Desktop.

## Common tasks

### Update a machine or change modes

Run the [bootstrap command](#bootstrap-a-machine) again. It pulls the latest changes and asks you to choose a mode. Switching to a smaller mode leaves previously installed tools in place. If the summary lists a failed package, rerun the command to retry it.

### Apply a local checkout

To test edits without pulling from GitHub, run this from your Dotty checkout. Replace the first line if you cloned it elsewhere.

```sh
cd ~/.local/share/dotty
make galaxy
ansible-playbook site.yml --ask-vault-pass --ask-become-pass -e install_mode=dev -e install_gui=false
```

If you already keep the vault password in a private file, you can use the [Makefile](Makefile) instead. It defaults to `~/.dotty-vault-pass`, `MODE=dev` and **GUI enabled**. Override the file with `VAULT_FILE=/path/to/file`. Keep it outside the repository and readable only by you.

```sh
make apply MODE=dev GUI=false
```

### Refresh dotfiles or plugins

From the checkout, run just the role you need. Use the same mode you chose during setup.

```sh
ansible-playbook site.yml --ask-vault-pass -e install_mode=dev --tags chezmoi
ansible-playbook site.yml --ask-vault-pass -e install_mode=dev --tags plugins
```

### Check or upgrade Perseus Kluster

Dev and full add and trust `saasak/tap`. Use the full formula name because Homebrew core’s `pk` is a different program.

```sh
pk --version
pk perseus doctor
brew upgrade saasak/tap/pk
```

If the version looks wrong, run `type -a pk` to see which copy your shell uses.

### Add a package

Edit [user packages](roles/user-packages/vars/main.yml) for Homebrew or Mise, or [system packages](roles/system-packages/vars/main.yml) for native packages and desktop apps. Put a shared tool in the smallest mode that needs it. Apply your checkout using the commands above.

## Platform notes

- **macOS** supports Intel and Apple Silicon. Bootstrap installs missing Xcode Command Line Tools and installs Rosetta on Apple Silicon. These steps can prompt for sudo before Ansible starts.
- **Linux** supports Debian/Ubuntu, Fedora/Red Hat, Arch and Alpine families. Some packages and Homebrew casks are platform-specific.
- **Nix** is disabled by default. See [feature flags](group_vars/all/main.yml) and [playbook order](site.yml) for the full configuration.
