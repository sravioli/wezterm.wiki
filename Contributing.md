# Contributing

This is the short version. For the full contributing guide, see
[CONTRIBUTING.md](https://github.com/sravioli/wezterm/blob/main/.github/contributing.md).

## Quick links

- [Report a bug](https://github.com/sravioli/wezterm/issues/new)
- [Suggest a change](https://github.com/sravioli/wezterm/issues)
- [Code of Conduct](https://github.com/sravioli/wezterm/blob/main/.github/code_of_conduct.md)

## Getting started

1. Fork the repository.
2. Create a branch from `main`: `git switch -c feat/my-feature`
3. Make your changes.
4. Commit using [Conventional Commits](https://www.conventionalcommits.org)
   (enforced via [cocogitto](https://github.com/cocogitto/cocogitto)).
5. Push and open a Pull Request.

## What can you contribute?

### Colorschemes, fonts and pickers

The built-in themes, fonts and pickers live in
[lantern.wz](https://github.com/sravioli/lantern.wz): contribute them there.
Each choice is a flame module that exports `glow()` and `ignite()`. To try one
locally first, see
[Customization - Custom Lantern pickers](Customization#custom-lantern-pickers).

### Plugins

The status bar, key bindings, workspaces and the other features come from the
plugins listed in [Architecture](Architecture#plugins). Report bugs and send
changes to the plugin's own repository.

### Bug fixes and features

1. Check [open issues](https://github.com/sravioli/wezterm/issues) for
   something to work on.
2. For new features, open an issue first to discuss the approach.
3. Follow the code style described below.

## Code style

### Lua conventions

- Indentation: 2 spaces.
- Naming: `snake_case` for variables and functions, `PascalCase` for
  class-like types (e.g., `Config`, `Ribbon`, `Lantern.Wick`).
- Type annotations: use LuaCATS `@class`, `@param`, `@return`, `@field`
  annotations for all public APIs. The documentation is auto-generated from
  these.
- Module pattern: modules typically create a local `M = {}` table, populate
  it, and `return M`.
- Lazy loading: prefer `require` inside functions for heavy dependencies,
  or use plugin-level cached discovery when a feature depends on filesystem
  scans.
- Format with [StyLua](https://github.com/JohnnyMorganz/StyLua): `stylua .`
  uses the repository's `.stylua.toml`.

### Commit messages

This project uses **Conventional Commits**:

```text
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

Types used in this project:

| Type       | Description                 | Appears in changelog |
| ---------- | --------------------------- | -------------------- |
| `feat`     | New feature                 | Yes                  |
| `fix`      | Bug fix                     | Yes                  |
| `refactor` | Code restructuring          | Yes                  |
| `perf`     | Performance improvement     | Yes                  |
| `style`    | Formatting, no logic change | Yes                  |
| `docs`     | Documentation only          | Yes                  |
| `test`     | Adding or updating tests    | Yes                  |
| `ci`       | CI/CD changes               | Yes                  |
| `chore`    | Maintenance tasks           | No                   |
| `hotfix`   | Urgent fix                  | Yes                  |
| `release`  | Release preparation         | No                   |

You can install [cocogitto](https://github.com/cocogitto/cocogitto) to validate
your commits before pushing:

```sh
cog check
```

## Project structure

See the [Architecture](Architecture) page for a detailed module breakdown,
config load order, and design patterns used throughout the project.
