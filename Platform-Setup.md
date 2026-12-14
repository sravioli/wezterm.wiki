# Platform setup

The config runs on Windows, Linux, and macOS. This page covers the setup details
that differ by platform.

---

## Windows

### Default program

On Windows, the config sets the default shell to PowerShell 7 (pwsh):

```lua
default_prog = { "pwsh", "-NoLogo", "-ExecutionPolicy", "RemoteSigned", "-NoProfileLoadTime" }
```

If PowerShell 7 is not installed, WezTerm will use the system default instead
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

The config defines two WSL domains:

```lua
wsl_domains = {
  {
    name = "WSL:Ubuntu",
    distribution = "Ubuntu",
    default_cwd = "~",
    default_prog = { "bash", "-i", "-l" },
  },
  {
    name = "WSL:Alpine",
    distribution = "Alpine",
    default_cwd = "~",
  },
}
```

> No `username` is set, so WezTerm uses the distribution's default user. To
> change the distributions or set a user, use an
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

To list your WSL distributions:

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

If you see rendering issues, change the front end:

```lua
-- overrides/gpu.lua
---@type Override
return {
  config = function(config)
    config.front_end = "OpenGL"
  end,
}
```

To select a different adapter, open the GPU picker with `<leader>p` then `g`,
or run `Lantern: GPU` from the command palette.

### Windows paths

The config uses `$env:USERPROFILE/.config/wezterm` as the installation path on
Windows. The [warp.wz](https://github.com/sravioli/warp.wz) filesystem module
accepts both `\` and `/`, and returns paths with `/` (`fs.home` included).

---

## Linux

### Default program

On Linux, the config sets no `default_prog`, so WezTerm uses your system
default shell (typically `bash` or `zsh`).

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

SSH domains appear in the launcher menu. Right-click the new tab button to open
it.

### GPU configuration (Linux)

WezTerm's WebGpu backend on Linux works with:

| Display server | Recommended backend | Notes                                              |
| -------------- | ------------------- | -------------------------------------------------- |
| Wayland        | WebGpu (Vulkan)     | Best performance when Vulkan drivers are available |
| X11            | WebGpu or OpenGL    | OpenGL is a reliable fallback                      |

NVIDIA users: install the proprietary NVIDIA drivers. Nouveau drivers may
cause rendering issues with WebGpu.

AMD/Intel users: Mesa drivers with Vulkan support (via `vulkan-intel` or
`amdvlk` / `vulkan-radeon`) give the best WebGpu results.

If you see graphical glitches, change the front end:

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

Install the Nerd Font variants with your package manager, or put them manually
in `~/.local/share/fonts/`:

```sh
# After installing fonts, rebuild the cache:
fc-cache -fv
```

---

## macOS

### Default program

On macOS, the config sets no `default_prog`, so WezTerm uses your system
default shell (typically `zsh`).

### SSH domains

As on Linux, the `ssh_domains` table is empty by default. Add targets with
an [override file](Customization#override-files).

### GPU configuration (macOS)

| Hardware                        | Backend          | Notes                                    |
| ------------------------------- | ---------------- | ---------------------------------------- |
| **Apple Silicon (M1/M2/M3/M4)** | WebGpu (Metal)   | Best performance, selected automatically |
| **Intel Mac**                   | WebGpu or OpenGL | Metal still works, OpenGL is the fallback |

WezTerm picks the Metal adapter on its own. You should not need manual
configuration. If you see issues, set `front_end = "OpenGL"` as shown under
[Linux](#gpu-configuration-linux).

### Fonts on macOS

Install fonts with Homebrew:

```sh
brew install --cask font-fira-code-nerd-font
```

You can also download them from [nerdfonts.com](https://www.nerdfonts.com) and
install them with Font Book.

Monaspace fonts:

```sh
brew install --cask font-monaspace
```

---

## Platform detection

The config detects the running platform automatically with the
[warp.wz](https://github.com/sravioli/warp.wz) filesystem module's
`platform()` function, which parses `wezterm.target_triple`:

| Triple contains | Platform |
| --------------- | -------- |
| `windows`       | Windows  |
| `apple`         | macOS    |
| `linux`         | Linux    |

warp computes `fs.is_win` once, when it loads. Platform-specific code, such
as the Windows shells and WSL domains in `config/general.lua`, checks it.
