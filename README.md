# Prototype Builder

An Agent Skill that turns Figma screens into a single, polished, interactive mobile prototype. Paste one or more Figma links and Claude builds a clickable prototype that follows what the design contains. No product, brand or market context is baked in.

<!-- Add a demo GIF or screenshots here, for example docs/media/demo.gif -->

## What you get

- **A realistic 3D iPhone.** The device is built with CSS 3D, with depth, hardware details, glass reflections and soft shadows. It faces front when you hover the screen, so taps stay accurate. The screen itself is live DOM, so every interaction is real.
- **A touch cursor.** Over the device the cursor becomes a touch dot that reacts to presses and tappable elements, with a pointer fallback.
- **A contextual config panel.** Sections are named after the thing you are testing (for example "Nudge" or "Request"), and each section holds every related control: variants, values, behavior and copy presets. There is no generic Device section.
- **Full-flow autoplay.** A pinned bar plays the whole happy path from the first screen to the last with a virtual finger. It has step controls, speed, and a "Play all cases" mode. Real input interrupts it cleanly.
- **Command-click text editing.** Hold Cmd (Mac) or Ctrl (Windows), hover any text, and click to open a modal that shows and edits the text in both EN and ID, with live preview and variables.
- **Variants.** Compare alternative layouts or interactions from a dropdown, with the Figma design as the default.
- **Engineer handover notes.** Minimized by default, with Figma node IDs, behavior rules, timings and open questions.
- **A polished tool chrome.** The config panel uses Geist, custom controls instead of native HTML elements, and restrained motion. It never touches the look of the device screen.

## Requirements

- Claude.ai or Claude Code with Skills available.
- The **Figma connector** (MCP) enabled, so Claude can read your frames, tokens and assets.
- For exact Figma assets, allow `www.figma.com` in the sandbox network settings. Without it, the skill asks for exported assets or recreates icons with simple shapes and tells you so.
- Publishing the result as a hosted page uses the Artifact feature in Claude.ai. In other environments the skill can output a single HTML file.

## Install

**Claude.ai**
1. Download `prototype-builder.skill` (or zip the `skills/prototype-builder` folder) from the latest release.
2. Open Settings, then Capabilities, then Skills, and choose Upload skill.
3. Turn the skill on. If Skills does not show up, check that code execution and file creation are enabled for your account.

**Claude Code**
Copy `skills/prototype-builder` into your skills directory, for example `~/.claude/skills/prototype-builder` for all projects or `.claude/skills/prototype-builder` for one project. Check the current Claude Code docs if the location has changed.

**Other tools that support Agent Skills**
The skill follows the open Agent Skills format (a folder with a `SKILL.md`), so it should load anywhere that format is supported. Features that rely on Claude.ai, such as publishing an Artifact, degrade to a single HTML file.

## Use

Call the skill and paste Figma links. That is all it needs.

```
Use prototype-builder on these screens:
https://www.figma.com/design/XXXX/My-App?node-id=12-345
https://www.figma.com/design/XXXX/My-App?node-id=12-678
```

More prompts are in [docs/example-prompts.md](docs/example-prompts.md).

If your request is ambiguous (several approaches, missing states), the skill asks a few multiple choice questions first. For larger builds it posts a short plan and waits for a go.

### Controls in the prototype

| Action | How |
|---|---|
| Restart | Press `R` or use the restart button in the panel |
| Play or pause autoplay | Press `Space` or use the bar at the top of the panel |
| Toggle the config panel | Press `C` or use the floating handle |
| Close a sheet, popover or modal | Press `Esc` |
| Edit any text in EN and ID | Hold Cmd or Ctrl, hover the text, click |

## How the config panel is organized

The skill names sections after the project's own concepts and groups everything related in one place. A sticky summary becomes a "Nudge" section, a form becomes "Request", a returning vs new user switch becomes "User". Sections tied to the visible screen get an active dot and open automatically. Sections show a dot when they differ from default and can be reset on their own.

## Extending with your own context

The skill is intentionally domain neutral. To add brand or product rules, write a small domain skill that:
1. Tells Claude to load `prototype-builder` first.
2. Adds your defaults (fonts, tokens, currency, locale, copy rules, product facts).
3. Lists config section blueprints for your recurring flows.

Where the two disagree, let your skill win on content and let `prototype-builder` win on engine behavior (device, config chrome, autoplay, text inspector).

You can also edit `SKILL.md` directly to change the language pair, the chrome font, the accent color or the shortcuts.

## Limitations

- Output quality follows the quality of the Figma file (clean frames, named layers, tokens help a lot).
- The 3D device is CSS 3D, not WebGL. It looks realistic but is not a true model.
- Very large flows may need more than one pass. Ask Claude to expand a specific part.
- Published pages cannot load remote images or call other sites, so assets are embedded. Large files can hit the size limit.

## Repo layout

```
prototype-builder/
  README.md
  LICENSE
  CHANGELOG.md
  CONTRIBUTING.md
  skills/
    prototype-builder/
      SKILL.md          the skill (the only required file)
  docs/
    example-prompts.md
    media/              demo GIFs and screenshots for this README
  dist/                 built .skill package, attach it to releases
```

The skill folder contains only `SKILL.md`. The README lives at the repo root, not inside the skill folder.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

- Geist is a typeface by Vercel, available on Google Fonts under the SIL Open Font License.
- The chrome motion rules are inspired by Emil Kowalski's writing on design engineering. This project is not affiliated with or endorsed by him.
- Agent Skills is an open format published by Anthropic. This project is independent and not affiliated with Anthropic or Figma.

## License

[MIT](LICENSE)
