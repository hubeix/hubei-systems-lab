# Hubei Systems Lab V7 for OpenCode

تضم مراجع الأنظمة والذاكرة والمتحكمات، وأدوات الفحص والتقييم وتدقيق ملفات البناء. تتضمن خطوات مستفادة من مراجع GitHub للتشخيص وUSB HID والرؤية الحاسوبية وتطوير C++ وRust، ومقتطفين من مراجع Jeffallan مع رخصتهما. [المصادر والإصدارات المستخدمة](references/sources.md)

## Install and use in OpenCode 2.x

Copy `hubei-systems-lab` so `SKILL.md` sits directly inside it at one of these locations.

- All projects on Windows — `%USERPROFILE%\.config\opencode\skills\hubei-systems-lab` by default.
- All projects on macOS or Linux — `~/.config/opencode/skills/hubei-systems-lab` by default.
- One project — `<project>/.opencode/skills/hubei-systems-lab`.

Use `opencode debug paths config` to locate your global configuration if it differs from the default. In a project chat, type `@hubei-systems-lab` followed by the task. OpenCode can also select this skill for matching work if the agent's skill permissions allow it. A native global copy takes precedence over a shared `.agents/skills` copy with the same ID. [OpenCode skill documentation](https://opencode.ai/docs/skills/)

If a running OpenCode session has not picked up the copy, reload OpenCode's configuration or open a new session. [OpenCode CLI documentation](https://opencode.ai/docs/cli/)

## Local validation (optional, from skill folder)
```powershell
python scripts/lab.py validate
python -m unittest discover -s tests -v
python scripts/lab.py preflight --project .
```
Python 3.9+ is only required for the optional scripts. No external packages or administrators required. The snapshot command requires a new JSON path and never overwrites it. Tool preflight checks PATH presence, not actual version or functionality. Snapshot reports root build manifests only, not a complete project backup.

For a behavior comparison, use the [manual evaluation method](evals/README.md) with V6 as the baseline. Package validation covers the files and local utilities. Model responses and hardware behavior require separate runs.
