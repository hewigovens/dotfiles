# Working in this dotfiles repo

These instructions apply to this repository. See [README.md](README.md) for setup.

## Repository layout

| Location | What belongs here |
| --- | --- |
| Repository root | Shared tool settings such as `.vimrc`, `.gitconfig`, `jj.config.toml`, `.tmux.conf`, `ghostty_config`, and `claude.settings.json`. `Brewfile` declares dependencies and `install.sh` links configs. |
| `fish/` | Shell startup, Fisher plugins, and Tide prompt settings. Numbered files in `conf.d/` define the environment, aliases, and functions. |
| `kbd/` | Keyboard layouts and Karabiner mappings. |
| `shader/` | Terminal shaders. |
| `squirrel/` | Squirrel input method settings. |
| `z/` | Zellij configuration and layouts. |
| `agents/` (optional) | The gitignored `agents/AGENTS.md` holds personal instructions shared across projects. |

## Version control

- Use Jujutsu (`jj`) by default. This checkout has both `.jj/` and `.git/`, so a detached Git HEAD is normal. Use Git directly for operations that require it, such as submodule management.
- Start with `jj status` and `jj diff` to identify existing edits. Jujutsu automatically includes working-copy changes. For a request like “commit the vimrc,” use `jj commit -m "Update Vim configuration" .vimrc` to leave other files in the working copy. Use `jj commit -i` if unrelated edits share the same file.
- When pushing, check `jj log` and `jj bookmark list`. Move the intended bookmark to the reviewed commit if needed, then use `jj git push --bookmark <name>`.

## Editing configuration

- Edit the source file in this checkout. [install.sh](install.sh) lists the symlink destinations and assumes the checkout lives at `~/dotfiles`. A change to an already-linked file is immediately visible on disk. When adding a new link, use the existing `link` helper.
- MacVim and terminal Vim share `.vimrc`. Declare plugins in the existing vim-plug block and keep filetype-specific shortcuts buffer-local. Check existing mappings before assigning a key.
- Fish loads the numbered files in `fish/conf.d/` in order, then sources the gitignored `local.fish` for machine-specific overrides. Follow the existing macOS/Linux split for platform-specific behavior. Fisher plugins belong in `fish/fish_plugins`.
- The root `.gitignore` also serves as the user's global Git ignore file after installation. Check the effect on other repositories when adding a pattern.

## Checking changes

- Run `bash -n install.sh` for installer edits, `fish -n path/to/changed.fish` for Fish syntax, or `jq empty path/to/changed.json` for JSON. Follow syntax checks with a focused check of the behavior you changed.
- For Vim changes, start a fresh MacVim process and exercise the actual filetype, command, or key sequence. Check terminal Vim too when changing a shared mapping.
- For installer behavior, run `bash install.sh` against a disposable home with the checkout available at `~/dotfiles`. A normal run can move existing files to `.bak`, refresh Fisher plugins over the network, and apply Tide preferences.
