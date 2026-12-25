# Contributing to claude-blender-skills

Thank you for being here. Whether you model, rig, animate, light, render or write tools, your hard-won Blender knowledge can save someone else hours. First pull requests are welcome.

## Ways to help

- Submit a new skill (geometry nodes, rigging, UVs, compositing, export pipelines and more)
- Fix a `bpy` call that broke in a newer Blender release
- Share test results from your OS, GPU and Blender version
- Improve a description so Claude picks the skill at the right time

Not sure your idea fits? Open an issue and ask.

## Add a skill

1. Fork the repository and create a branch such as `skill/blender-uv-unwrap`.
2. Create `skills/<skill-name>/SKILL.md`.
3. Test it (see below).
4. Add a row to the table and an entry to the structure tree in `README.md`.
5. Open a pull request.

### Naming and frontmatter

- Use lowercase letters, numbers and hyphens, up to 64 characters.
- Start with `blender-`, and make the folder name match `name`.
- In `description` (up to 1024 characters), say what the skill does **and** when Claude should use it.

### Template

````markdown
---
name: blender-your-skill
description: What it does. Use when the user asks to ... or mentions ...
---

# Skill title

## Execution rules
1. Check `bpy.app.version` before using version-specific API.
2. ...

## API pitfalls
| Wrong | Right | Versions |
|-------|-------|----------|

## Verify
How Claude confirms the result worked.

## Example prompts
- “...”
````

## Guidelines

- **One job per skill.** Keep `SKILL.md` under 500 lines and move long reference material to `references/`.
- **Keep it self-contained.** People may install a single folder.
- **Prefer `bpy.data` over `bpy.ops`** where practical, since operators depend on context.
- **Do not destroy work.** No deleting objects, overwriting `.blend` files or changing preferences unless the user asks.
- **No surprises.** No hidden network calls, downloads, telemetry or obfuscated code.
- **Share only what you may share.** Do not include paid add-on code or assets you cannot license under MIT.

## Testing checklist

Put this in your pull request and mark what you actually ran. Partial testing is fine if you say so.

```markdown
- [ ] Tested on Blender version(s):
- [ ] OS and GPU:
- [ ] Ran headless with `--background --python-exit-code 1` (or explain why not)
- [ ] Claude picked up the skill from a plain-language prompt
- [ ] Example prompt used:
```

## Reporting a bug

Include your Blender version, OS, GPU, the prompt you used and the full traceback.

## Community

Be kind, assume good intent and give constructive reviews. Everyone was new to Blender once.

By contributing, you agree that your work is released under the repository’s MIT License.
