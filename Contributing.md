# Contributing

Thank you for your interest in contributing! This page provides a quick overview.
For the full contributing guide, please see
[CONTRIBUTING.md](https://github.com/sravioli/wezterm/blob/main/.github/contributing.md).

## Quick links

- [Report a bug](https://github.com/sravioli/wezterm/issues/new)
- [Suggest an enhancement](https://github.com/sravioli/wezterm/issues)
- [Code of Conduct](https://github.com/sravioli/wezterm/blob/main/code_of_conduct.md)

## Getting started

1. **Fork** the repository.
2. **Create a branch** from `main`: `git switch -c feat/my-feature`
3. Make your changes.
4. **Commit** using [Conventional Commits](https://www.conventionalcommits.org)
   (enforced via [cocogitto](https://github.com/cocogitto/cocogitto)).
5. **Push** and open a Pull Request.

## What can you contribute?

### Colorschemes

Add a `.lua` file to `picker/assets/colorschemes/`. The file must export
`get()` and `activate()` functions. See
[Customization - Adding a colorscheme](Customization#adding-a-colorscheme) for
the full template.

### Font families

Add a `.lua` file to `picker/assets/fonts/`. See
[Customization - Adding a font family](Customization#adding-a-font-family).

### Pickers

Create a new picker in `picker/` with its assets in `picker/assets/<name>/`.
See [Customization - Creating custom pickers](Customization#creating-custom-pickers).

### Bug fixes and features

1. Check [open issues](https://github.com/sravioli/wezterm/issues) for
   something to work on.
2. For new features, open an issue first to discuss the approach.
3. Follow the code style described below.

## Code style

### Lua conventions

- **Indentation:** 2 spaces.
- **Naming:** `snake_case` for variables and functions, `PascalCase` for
  classes/modules (e.g., `Config`, `Picker`, `Layout`).
- **Type annotations:** Use LuaCATS `@class`, `@param`, `@return`, `@field`
  annotations for all public APIs. The documentation is auto-generated from
  these.
- **Module pattern:** Modules typically create a local `M = {}` table, populate
  it, and `return M`.
- **Lazy loading:** Prefer `require` inside functions for heavy dependencies,
  or use the `__index` metamethod pattern (see `utils/fn/init.lua`).

### Commit messages

This project uses **Conventional Commits**:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

**Types used in this project:**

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
