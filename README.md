# SigmaOS-system-info

System information display for SigmaOS. Prints a fastfetch/neofetch-style
overview — OS, hostname, kernel, uptime, CPU, memory, disk, package count,
shell, session/desktop, theme, GPU, and locale — with SigmaOS branding.

- **Category:** System
- **Kind:** system_tool
- **Language:** Bash

## Usage

```sh
sigmaos-info              # full display with logo
sigmaos-info --plain      # no colors, no logo
sigmaos-info --no-logo    # keep colors, drop the logo
sigmaos-info --short      # one-line summary
sigmaos-info --json       # machine-readable JSON
```

Every probe is fail-safe: missing tools or files degrade to `unknown`
rather than failing. The tool is strictly read-only.

## See Also

- `sigmaos-doctor` — health diagnostics and remediation hints
- `sigmaos-settings` — desktop settings hub
