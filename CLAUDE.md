# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **chezmoi-based dotfiles repository** for managing personal machine configurations across macOS and Ubuntu systems. Chezmoi is a dotfiles manager that uses templates to handle differences between machines and operating systems.

## Key Concepts

### Chezmoi Naming Conventions

Files in the `home/` directory use special prefixes:
- `dot_` → `.` (hidden files, e.g., `dot_zshrc` → `.zshrc`)
- `private_` → files that should have restrictive permissions
- `.tmpl` suffix → template files that use Go templates with chezmoi data

Example: `home/dot_zshrc.tmpl` becomes `~/.zshrc` with templated sections processed.

### Repository Structure

- **`home/`**: Source state directory (root defined by `.chezmoiroot`)
  - `.chezmoi.toml.tmpl`: Configuration template with user prompts
  - `.chezmoiscripts/`: Scripts that run during `chezmoi apply`
    - `common/`: Cross-platform scripts
    - `ubuntu/`: Ubuntu-specific scripts
    - Scripts prefixed with `run_once_NN-` execute once (chezmoi tracks execution)
  - `.chezmoitemplates/`: Template partials used in other templates

- **`install/`**: Installation scripts organized by platform
  - `common/`: Cross-platform installations (oh-my-zsh, fzf)
  - `macos/`: macOS-specific scripts
  - `ubuntu/`: Ubuntu-specific scripts
    - `common/`: Base packages for all Ubuntu systems
    - `client/`: GUI applications for desktop Ubuntu

- **`setup.sh`**: Bootstrap script for setting up a new machine

## Common Commands

### Working with Chezmoi

```bash
# Apply changes from source directory to home directory
chezmoi apply

# Preview what would change without applying
chezmoi diff

# Open an editor to modify a file in the source state
chezmoi edit ~/.zshrc

# See what file in the source state corresponds to a target file
chezmoi source-path ~/.zshrc

# Re-run scripts (useful after modifying run_once scripts)
chezmoi state delete-bucket --bucket=scriptState
chezmoi apply

# View current chezmoi data/variables
chezmoi data

# Add a new file to chezmoi management
chezmoi add ~/.config/newfile

# Pull latest changes and apply
chezmoi update

# Re-add a file (updates source state from home directory)
chezmoi re-add ~/.config/somefile

# Convert binary plists to XML after re-adding (required for proper git diffs)
find home/private_Library -name "*.plist" -type f -exec sh -c 'file "$1" | grep -q "binary" && plutil -convert xml1 "$1" && echo "Converted: $1"' _ {} \;

# Helper functions (defined in .zshrc)
chezmoi-readd-plist ~/Library/Preferences/com.knollsoft.Rectangle.plist  # Re-add plist and auto-convert
chezmoi-convert-plists  # Convert all plists in source state to XML
chezmoi-diff-clean  # Show diff excluding plist files with no content changes
```

### Development Workflow

When making changes to dotfiles:

1. **Edit source files**: Either edit directly in `~/.local/share/chezmoi/home/` or use `chezmoi edit`
2. **Test changes**: Use `chezmoi diff` to preview
3. **Apply changes**: Run `chezmoi apply` to update your home directory
4. **Commit changes**: Standard git workflow in `~/.local/share/chezmoi/`

### Testing Setup Scripts

```bash
# Test setup.sh with debug output
DOTFILES_DEBUG=1 bash setup.sh

# Test specific installation scripts
bash install/ubuntu/common/misc.sh

# Test a run_once script
bash home/.chezmoiscripts/common/run_once_02-install-fzf.sh.tmpl
```

## Architecture

### Cross-Platform Configuration

The repository supports both macOS and Ubuntu through:

1. **Template conditionals** in `.tmpl` files:
   ```
   {{ if eq .chezmoi.os "darwin" -}}
   # macOS-specific config
   {{ else if eq .chezmoi.os "linux" -}}
   # Linux-specific config
   {{ end -}}
   ```

2. **Chezmoi variables** defined in `.chezmoi.toml.tmpl`:
   - `system`: "client" or "server" (determines GUI installation)
   - `install_gui`: "yes" or "no"
   - `email`: User's email for git config

3. **Platform-specific ignore patterns** in `.chezmoiignore`

### Installation Flow

When setting up a new machine using `setup.sh`:

1. Detects OS type (macOS/Linux)
2. Installs Homebrew (macOS) or base packages (Ubuntu)
3. Downloads and runs chezmoi
4. Chezmoi clones this repo to `~/.local/share/chezmoi`
5. Prompts for user data (email, system type)
6. Copies files from `home/` to `~/` with transformations
7. Executes scripts in `.chezmoiscripts/` in order

### Key Tools Managed

- **Shell**: zsh with Oh My Zsh, Powerlevel10k theme
- **Version Control**: git with delta diff tool, custom difftool for SVG (lukaj) and KiCad
- **CLI Tools**: fzf, zoxide/autojump, thefuck, nvm, cargo
- **Python**: miniconda (macOS)
- **Containers**: Docker (Ubuntu client)

## Important Notes

- **Modified files**: Always edit in the source state (`~/.local/share/chezmoi/home/`), not in `~/`
- **Secrets**: Encryption with age is planned (TODO in config) but not yet implemented
- **Plist files**: Must be stored as XML (not binary) in the source state for proper git diffs
  - After using `chezmoi re-add` on plist files, convert them: `find home/private_Library -name "*.plist" -type f -exec sh -c 'file "$1" | grep -q "binary" && plutil -convert xml1 "$1"' _ {} \;`
  - Git's textconv (configured in `.gitattributes`) only affects diff display, not storage format
  - Chezmoi's textconv (configured in `.chezmoi.toml.tmpl`) converts binary plists to XML for comparison
  - **Expected behavior**: `chezmoi diff` may show plist filenames without content - this means textconv is working and files are equivalent
  - Use `chezmoi verify` to confirm all files match (no output = everything is correct)
  - Use `chezmoi-diff-clean` helper function to hide plist files with no content changes
- **Private files**: Application preferences in `home/private_Library/` for macOS apps (Cursor, Claude, SourceTree, Alfred, Rectangle)

## Platform Differences

### macOS
- Homebrew for package management
- Uses autojump instead of zoxide
- Conda environment for Python
- Manages macOS-specific app preferences (plist files)

### Ubuntu
- apt for package management
- Uses zoxide for directory jumping
- Separate scripts for server vs client (GUI) installations
- Docker installation for client systems
