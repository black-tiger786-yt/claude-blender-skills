# claude-blender-skills

![Blender](https://img.shields.io/badge/Blender-4.2%20LTS%20%7C%205.x-E87D0D?logo=blender&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-Skills-D97757)
![License](https://img.shields.io/badge/License-MIT-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

Five Claude Skills that help Claude write safer, version-aware Blender Python (`bpy`) for scene building, animation and rendering on modest GPUs.

Blender’s Python API changed a lot between 4.x and 5.x. A script written from old examples can fail on `action.fcurves`, `scene.node_tree` or the EEVEE engine name. These skills tell Claude what to check before it writes code.

## The skills

| # | Skill | What it does | Example prompt |
|---|-------|--------------|----------------|
| 1 | `blender-bpy-compat` | Detects the Blender version and avoids common 4.x/5.x API breakage | “This add-on script fails on Blender 5. Fix it and keep 4.2 support.” |
| 2 | `blender-scene-builder` | Builds organized scenes with collections, instancing, cameras and lights | “Build a low-poly forest clearing with a camera and three-point lighting.” |
| 3 | `blender-procedural-materials` | Creates node materials without image textures where possible | “Make a worn painted-metal material using only procedural nodes.” |
| 4 | `blender-animation` | Keyframes, easing, loops and camera moves, including slotted Actions | “Animate a 4-second looping turntable of the selected object at 30 fps.” |
| 5 | `blender-low-vram-render` | Tunes Cycles and EEVEE for limited GPU memory | “My 6 GB GPU runs out of memory on this scene. Make it render.” |

## Requirements

- [Claude Code](https://code.claude.com/docs/en/skills)
- Blender 4.2 LTS or newer
- For Claude to run scripts itself, the `blender` executable on your `PATH`

## Installation

Replace `black-tiger786-yt` with the GitHub account that hosts this repository.

### Option A: plugin marketplace (recommended)

Run these inside Claude Code:

```text
/plugin marketplace add black-tiger786-yt/claude-blender-skills
/plugin install blender-skills@claude-blender-skills
```

Plugin skills are namespaced, for example `/blender-skills:blender-animation`.

### Option B: copy into your personal skills (all projects)

macOS and Linux:

```bash
git clone https://github.com/black-tiger786-yt/claude-blender-skills.git
mkdir -p ~/.claude/skills
cp -r claude-blender-skills/skills/* ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/black-tiger786-yt/claude-blender-skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force claude-blender-skills\skills\* "$HOME\.claude\skills\"
```

### Option C: one project only

From your project’s root, with the repository cloned alongside it:

```bash
mkdir -p .claude/skills
cp -r ../claude-blender-skills/skills/* .claude/skills/
```

## Usage

Describe your task in plain language and Claude loads a matching skill when it is relevant. You can also call one directly. With option B or C:

```text
/blender-low-vram-render optimize shot_03.blend for an 8 GB GPU
```

To run a generated script without opening the Blender window:

```bash
blender --background scene.blend --python-exit-code 1 --python script.py
```

Argument order matters: Blender processes arguments from left to right, so the `.blend` file and `--python-exit-code` come before `--python`.

## Repository structure

```text
claude-blender-skills/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── skills/
│   ├── blender-bpy-compat/
│   │   └── SKILL.md
│   ├── blender-scene-builder/
│   │   └── SKILL.md
│   ├── blender-procedural-materials/
│   │   └── SKILL.md
│   ├── blender-animation/
│   │   └── SKILL.md
│   └── blender-low-vram-render/
│       └── SKILL.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Safety

Skills can lead Claude to run Python on your computer. Read a skill before installing it, review generated scripts, and keep a backup of your `.blend` files.

## Contributing

New skills and fixes are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

*This is a community project. It is not affiliated with or endorsed by Anthropic or the Blender Foundation.*
