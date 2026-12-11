# Platform setup

The config runs on Windows, Linux, and macOS. This page covers the setup details
that differ by platform.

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

> Change the `username` values to match your WSL setup. Use an
> [override file](Customization#override-files) instead of editing
> `config/general.lua`:
>
> ```lua
> -- overrides/wsl.lua
> ---@type Override
> return {
>   config = function(config)
>     config.wsl_domains = {
>       { name = "WSL:Ubuntu", distribution = "Ubuntu", username = "your-user" },
>     }
>   end,
> }
> ```

To verify your WSL distributions:

```powershell
wsl --list --verbose
```

WSL domains appear in the launcher menu (right-click the new tab button or press
`Shift+Alt+T`).

### GPU configuration (Windows)

The front end is WebGpu, and WezTerm picks the adapter. On Windows this is
usually:

- DirectX 12 (via the D3D12 backend) on modern hardware
- Vulkan if available and preferred

[Lantern](https://github.com/sravioli/lantern.wz)'s GPU picker lists the
adapters from `wezterm.gui.enumerate_gpus()` when it opens, and remembers the
one you choose. The power preference follows the battery, once per config
load:

| Battery level | Power preference    |
| ------------- | ------------------- |
| &ge; 35%      | `"HighPerformance"` |
| < 35%         | `"LowPower"`        |

If you experience rendering issues, change the front end:

```lua
-- overrides/gpu.lua
---@type Override
return {
  config = function(config)
    config.front_end = "OpenGL"
  end,
}
```

Use that GPU selector with `<leader>p` then `g`, or launch `Lantern: GPU` from
the command palette, to interactively select a different adapter.

### Windows paths

The config uses `$env:USERPROFILE/.config/wezterm` as the installation path on
Windows. Path separators are handled by the
[warp.wz](https://github.com/sravioli/warp.wz) filesystem module, which detects
the platform and uses `\\` on Windows.

---

## Linux

### Default program

On Linux, no `default_prog` is set - WezTerm uses your system default shell
(typically `bash` or `zsh`).

### SSH domains

The `ssh_domains` table in `config/general.lua` is empty by default. To add SSH
targets:

```lua
-- overrides/ssh.lua
---@type Override
return {
  config = function(config)
    config.ssh_domains = {
      {
        name = "my-server",
        remote_address = "server.example.com",
        username = "user",
      },
    }
  end,
}
```

SSH domains will appear in the launcher menu and can be accessed via the new tab
button (right-click).

### GPU configuration (Linux)

WezTerm's WebGpu backend on Linux works with:

| Display server | Recommended backend | Notes                                              |
| -------------- | ------------------- | -------------------------------------------------- |
| Wayland        | WebGpu (Vulkan)     | Best performance when Vulkan drivers are available |
| X11            | WebGpu or OpenGL    | OpenGL is a reliable fallback                      |

NVIDIA users: ensure you have the proprietary NVIDIA drivers installed.
Nouveau drivers may cause rendering issues with WebGpu.

AMD/Intel users: Mesa drivers with Vulkan support (via `vulkan-intel` or
`amdvlk` / `vulkan-radeon`) provide the best WebGpu experience.

If you experience graphical glitches:

```lua
-- overrides/gpu.lua
---@type Override
return {
  config = function(config)
    config.front_end = "OpenGL"
  end,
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

On macOS, no `default_prog` is set - WezTerm uses your system default shell
(typically `zsh`).

### SSH domains

Same as Linux - the `ssh_domains` table is empty by default. Add targets with
an [override file](Customization#override-files).

### GPU configuration (macOS)

| Hardware                        | Backend          | Notes                                    |
| ------------------------------- | ---------------- | ---------------------------------------- |
| **Apple Silicon (M1/M2/M3/M4)** | WebGpu (Metal)   | Best performance, selected automatically |
| **Intel Mac**                   | WebGpu or OpenGL | Metal still works; OpenGL is fallback    |

WezTerm picks the Metal adapter on its own. No manual configuration should be
needed. If you encounter issues, set `front_end = "OpenGL"` as shown under
[Linux](#gpu-configuration-linux).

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

The config automatically detects the running platform via the
[warp.wz](https://github.com/sravioli/warp.wz) filesystem module's
`platform()` function, which parses `wezterm.target_triple`:

| Triple contains | Platform | Path separator |
| --------------- | -------- | -------------- |
| `windows`       | Windows  | `\`            |
| `apple`         | macOS    | `/`            |
| `linux`         | Linux    | `/`            |

`fs.is_win` is computed once, when warp loads. Platform-specific code, such
as the Windows shells and WSL domains in `config/general.lua`, checks it.
