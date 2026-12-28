<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Fairwarn/.github/main/profile/fairwarn-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Fairwarn/.github/main/profile/fairwarn-banner-light.svg">
    <img width="100%" alt="Fairwarn. Small, deterministic, open-source security tools." src="https://raw.githubusercontent.com/Fairwarn/.github/main/profile/fairwarn-banner-light.svg">
  </picture>
</p>

# Fairwarn

Fairwarn builds small, deterministic, open-source security tools with plain-English output and strict boundaries.

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Fairwarn/fairtail/main/assets/brand/fairtail-icon-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Fairwarn/fairtail/main/assets/brand/fairtail-icon-light.svg"><img src="https://raw.githubusercontent.com/Fairwarn/fairtail/main/assets/brand/fairtail-icon-light.svg" width="20" height="20" align="absmiddle" alt=""></picture> **[Fairtail](https://github.com/Fairwarn/fairtail)** (flagship) - turns a fresh Debian or Ubuntu VPS into a zero-public-port, Tailscale-only server with prove-before-close SSH checks and automatic 75-second rollback
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Fairwarn/.github/main/profile/fairwarn-logo-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Fairwarn/.github/main/profile/fairwarn-logo-light.svg"><img src="https://raw.githubusercontent.com/Fairwarn/.github/main/profile/fairwarn-logo-light.svg" width="20" height="20" align="absmiddle" alt=""></picture> **[Fairwarn](https://github.com/Fairwarn/fairwarn)** - runs 27 passive security checks on a public website and writes a plain-English HTML, PDF, or JSON report with standards citations (`v0.4.0`, stable)

## Open source

Fairtail is released under the [MIT License](https://github.com/Fairwarn/fairtail/blob/main/LICENSE). Fairwarn is released under [AGPL-3.0-or-later](https://github.com/Fairwarn/fairwarn/blob/main/LICENSE). If you find a bug, open an issue. If you want to fix one, open a pull request.

## Security and boundaries

Every tool in this organization documents what it does and what it will not do:

- **Deterministic by default:** fixed code produces every check, config file, and report.
- **No telemetry:** nothing phones home.
- **Fairtail** never asks for a Tailscale admin token, never edits live tailnet policies, and never closes public SSH until a fresh Tailscale SSH login succeeds. A 75-second `systemd-run` rollback timer restores access automatically if post-lockdown checks fail.
- **Fairwarn** runs strictly passive checks (DNS, TLS handshake, homepage GET, and browser-loaded resources only) with zero path guessing or probing.
- **Signed releases:** release binaries ship with `.sha256` checksums and verification instructions.

Report security issues privately to `security@fairwarn.org`. See [SECURITY.md](https://github.com/Fairwarn/.github/blob/main/SECURITY.md).

## Contributing

Feedback, bug reports, and small focused pull requests are welcome. Read the [contributing guide](https://github.com/Fairwarn/.github/blob/main/CONTRIBUTING.md) and [code of conduct](https://github.com/Fairwarn/.github/blob/main/CODE_OF_CONDUCT.md) before opening a pull request.

## Website

- [fairwarn.org](https://fairwarn.org)
