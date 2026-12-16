# Hubei Systems Lab V7 for OpenCode

An open-source Agent Skill for debugging native and mobile projects, building RP2350 USB peripherals, testing C++ and Rust changes, and measuring computer vision and simulation results. It includes reference workflows and optional Python utilities for preflight checks, build-manifest comparisons, and manual evaluations.

## Install in OpenCode

1. Download the `opencode` branch or clone it with `git clone --branch opencode --single-branch https://github.com/hubeix/hubei-systems-lab.git`.
2. Copy the inner `hubei-systems-lab` folder into `%USERPROFILE%\.config\opencode\skills` on Windows or `~/.config/opencode/skills` on macOS and Linux. For one project, use `.opencode/skills` inside that project instead.
3. In an OpenCode chat, mention `@hubei-systems-lab` before your request.

Try `@hubei-systems-lab Help me diagnose why my Windows app crashes after an update. I have a local dump and symbols.`

For installation details and local checks, see the [skill README](hubei-systems-lab/README.md). See [source provenance](hubei-systems-lab/references/sources.md) for pinned upstream references and included excerpts. [OpenCode skill documentation](https://opencode.ai/docs/skills/)

## License

[MIT](LICENSE). The included Jeffallan excerpts retain their [upstream MIT notice](hubei-systems-lab/references/upstream/JEFFALLAN-LICENSE.txt).
