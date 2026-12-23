# AGENTS — SigmaOS-system-info

SigmaOS component: **SigmaOS-system-info**.

Automated agents working on this component must:
- Maintain bash compatibility (POSIX sh where possible).
- Keep all code and documentation SigmaOS-native.
- Follow SOLID, DRY, KISS, YAGNI principles.
- Run `bash -n sigmaos-info` to verify syntax before committing.
- Keep `COMPONENT.toml`, `README.md` (`## See Also`), and `tools-sigmaos.sh` up to date.

## Build & Test

```sh
bash -n sigmaos-info
./sigmaos-info --help
./sigmaos-info --plain --no-logo
./sigmaos-info --json | python3 -m json.tool
```

## Rules

- GPL-3.0-or-later license.
- No hardcoded secrets — env vars or secret manager only.
- Fail-fast errors; secure defaults.
- Read-only diagnostics: never write to the system.
- Component manifest: `COMPONENT.toml`. Interconnect: `tools-sigmaos.sh`.

## Repository Skill

- Read `.agents/skills/sigmaos-system-info-maintenance/SKILL.md` before changing code, tests, manifests, or documentation.
- Also load `~/.agents/skills/sigmaos-universal-component-maintenance/SKILL.md` (universal rules for all SigmaOS repos).
- Also load `~/.agents/skills/sigmaos-cli-coreutils-maintenance/SKILL.md` (domain-specific rules).
- Also load `.agents/skills/sigmaos-debian-mint-parity/SKILL.md`, `.agents/skills/sigmaos-testing-and-verification/SKILL.md`, and `.agents/skills/sigmaos-docs-wiki-and-security/SKILL.md`.
