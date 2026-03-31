# Platform Setup

This configuration is cross-platform and includes platform-specific features for
Windows, Linux, and macOS. This page documents the differences and setup
requirements for each.

---

## Windows

### Default program

On Windows, the default shell is set to **PowerShell 7** (pwsh) with:

```lua
default_prog = { "pwsh", "-NoLogo", "-ExecutionPolicy", "RemoteSigned", "-NoProfileLoadTime" }
```

If PowerShell 7 is not installed, WezTerm will fall back to the system default
(usually PowerShell 5 or CMD).

### Launch menu

The config provides a launch menu (`Shift+Alt+T`) with these entries:

| Entry          | Command                                                         |
| -------------- | --------------------------------------------------------------- |
| PowerShell V7  | `pwsh -NoLogo -ExecutionPolicy RemoteSigned -NoProfileLoadTime` |
| PowerShell V5  | `powershell`                                                    |
| Command Prompt | `cmd.exe`                                                       |
| Git Bash       | `sh -l`                                                         |

### WSL domains

Two WSL domains are pre-configured:

```lua
wsl_domains = {
  {
    name = "WSL:Ubuntu",
    distribution = "Ubuntu",
    username = "sravioli",
    default_cwd = "~",
    default_prog = { "bash", "-i", "-l" },
  },
  {
    name = "WSL:Alpine",
    distribution = "Alpine",
    username = "sravioli",
    default_cwd = "/home/sravioli",
  },
}
```

> **Important:** Change the `username` values to match your WSL setup. Use the
> [override system](Customization#using-the-override-system) to avoid editing
> core files:
>
> ```lua
> -- overrides/config/init.lua
> return {
>   wsl_domains = {
>     { name = "WSL:Ubuntu", distribution = "Ubuntu", username = "your-user" },
>   },
> }
> ```

To verify your WSL distributions:

```powershell
wsl --list --verbose
```

WSL domains appear in the launcher menu (right-click the new tab button or press
`Shift+Alt+T`).

### GPU configuration (Windows)

The default GPU backend is **WebGpu** with automatic adapter selection. On
Windows, this typically selects:

- **DirectX 12** (via the D3D12 backend) on modern hardware
- **Vulkan** if available and preferred

The GPU auto-picker (`picker/assets/gpus/gpus.lua`) enumerates available adapters
via `wezterm.gui.enumerate_gpus()` and selects the best one. Battery-aware power
preference is also applied:

| Battery level | Power preference    |
| ------------- | ------------------- |
| &ge; 35%      | `"HighPerformance"` |
| < 35%         | `"LowPower"`        |

If you experience rendering issues, you can override the GPU backend:

```lua
-- overrides/config/init.lua
return {
  front_end = "OpenGL",
  -- Or force a specific adapter:
  -- webgpu_preferred_adapter = { ... }
}
```

Use the **GPU picker** (`<leader>p` then a custom key if you add one, or via the
command palette) to interactively select a different adapter.

### Windows paths

The config uses `$env:USERPROFILE/.config/wezterm` as the installation path on
Windows. Path separators are handled by the [warp.wz](https://github.com/sravioli/warp.wz) filesystem module which detects the
platform and uses `\\` on Windows.

---

## Linux

### Default program

On Linux, no `default_prog` is set — WezTerm uses your system default shell
(typically `bash` or `zsh`).

### SSH domains

The `ssh_domains` table in `config/general.lua` is empty by default. To add SSH
targets:

```lua
-- overrides/config/init.lua
return {
  ssh_domains = {
    {
      name = "my-server",
      remote_address = "server.example.com",
      username = "user",
    },
  },
}
```

SSH domains will appear in the launcher menu and can be accessed via the new tab
button (right-click).

### GPU configuration (Linux)

WezTerm's WebGpu backend on Linux works with:

| Display server | Recommended backend | Notes                                              |
| -------------- | ------------------- | -------------------------------------------------- |
| **Wayland**    | WebGpu (Vulkan)     | Best performance when Vulkan drivers are available |
| **X11**        | WebGpu or OpenGL    | OpenGL is a reliable fallback                      |

**NVIDIA users:** Ensure you have the proprietary NVIDIA drivers installed.
Nouveau drivers may cause rendering issues with WebGpu.

**AMD/Intel users:** Mesa drivers with Vulkan support (via `vulkan-intel` or
`amdvlk` / `vulkan-radeon`) provide the best WebGpu experience.

If you experience graphical glitches:

```lua
-- overrides/config/init.lua
return {
  front_end = "OpenGL",
  webgpu_force_fallback_adapter = true,
}
```

### Fonts on Linux

Ensure Nerd Font variants are installed via your package manager or manually
placed in `~/.local/share/fonts/`:

```sh
# After installing fonts, rebuild the cache:
fc-cache -fv
```

---

## macOS

### Default program

On macOS, no `default_prog` is set — WezTerm uses your system default shell
(typically `zsh`).

### SSH domains

Same as Linux — the `ssh_domains` table is empty by default. Add targets via
[overrides](Customization#using-the-override-system).

### GPU configuration (macOS)

| Hardware                        | Backend          | Notes                                    |
| ------------------------------- | ---------------- | ---------------------------------------- |
| **Apple Silicon (M1/M2/M3/M4)** | WebGpu (Metal)   | Best performance, selected automatically |
| **Intel Mac**                   | WebGpu or OpenGL | Metal still works; OpenGL is fallback    |

The GPU auto-picker will prefer the Metal backend on Apple Silicon. No manual
configuration should be needed.

If you encounter issues:

```lua
-- overrides/config/init.lua
return {
  front_end = "OpenGL",
}
```

### Fonts on macOS

Install fonts via Homebrew:

```sh
brew install --cask font-fira-code-nerd-font
```

Or download manually from [nerdfonts.com](https://www.nerdfonts.com) and install
via Font Book.

Monaspace fonts:

```sh
brew install --cask font-monaspace
```

---

## Platform detection

The config automatically detects the running platform via the [warp.wz](https://github.com/sravioli/warp.wz) filesystem
module's `platform()` function, which parses `wezterm.target_triple`:

| Triple contains | Platform | Path separator |
| --------------- | -------- | -------------- |
| `windows`       | Windows  | `\`            |
| `apple`         | macOS    | `/`            |
| `linux`         | Linux    | `/`            |

This value is memoized — it's resolved once and cached for the lifetime of the
WezTerm process. Platform-specific code paths use `fs.is_win` (cached boolean)
for fast checks without function call overhead.
