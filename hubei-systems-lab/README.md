# Hubei Systems Lab V7

تضم مراجع الأنظمة والذاكرة والمتحكمات، وأدوات الفحص والتقييم وتدقيق ملفات البناء. تتضمن خطوات مستفادة من مراجع GitHub للتشخيص وUSB HID والرؤية الحاسوبية وتطوير C++ وRust، ومقتطفين من مراجع Jeffallan مع رخصتهما. [المصادر والإصدارات المستخدمة](references/sources.md)

## Installation (Windows)
Extract the archive. If an older copy is installed, move it to a backup location outside the skills directory before copying the extracted `hubei-systems-lab` folder. Keep one copy per host and place `SKILL.md` directly inside that folder.
- Claude Code: `%USERPROFILE%\.claude\skills\hubei-systems-lab\SKILL.md` — invoke `/hubei-systems-lab`.
- Codex: `%USERPROFILE%\.agents\skills\hubei-systems-lab\SKILL.md` — invoke `$hubei-systems-lab`.
Reload the agent session if the new skill is not listed. These are local agent locations, not ChatGPT mobile upload instructions.

## Local validation (optional, from skill folder)
```powershell
python scripts/lab.py validate
python -m unittest discover -s tests -v
python scripts/lab.py preflight --project .
```
Python 3.9+ is only required for the optional scripts. No external packages or administrators required. The snapshot command requires a new JSON path and never overwrites it. Tool preflight checks PATH presence, not actual version or functionality. Snapshot reports root build manifests only, not a complete project backup.

For a behavior comparison, use the [manual evaluation method](evals/README.md) with V6 as the baseline. Package validation covers the files and local utilities. Model responses and hardware behavior require separate runs.
