# Hubei Systems Lab

An open-source Agent Skill for debugging native and mobile projects, building RP2350 USB peripherals, testing C++ and Rust changes, and measuring computer vision and simulation results. It includes reference workflows and optional Python utilities for preflight checks, build-manifest comparisons, and manual evaluations.

## Install in Codex

1. Download or clone this repository.
2. Copy the inner `hubei-systems-lab` folder to your Codex user skills directory. On Windows, use `%USERPROFILE%\.agents\skills`. On macOS and Linux, use `~/.agents/skills`.
3. Start a new Codex session if the skill picker needs to refresh. Type `$hubei-systems-lab` to invoke the skill explicitly.

Try `$hubei-systems-lab Help me diagnose why my Windows app crashes after an update. I have a local dump and symbols.`

For Claude Code setup and local checks, see the [skill README](hubei-systems-lab/README.md). See [source provenance](hubei-systems-lab/references/sources.md) for pinned upstream references and included excerpts. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills)

## License

[MIT](LICENSE). The included Jeffallan excerpts retain their [upstream MIT notice](hubei-systems-lab/references/upstream/JEFFALLAN-LICENSE.txt).
