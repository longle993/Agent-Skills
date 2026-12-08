# Project skill registry

Agents read only the English `SKILL.md` and English support files before using a skill. Keep its Vietnamese reference copy at `references/vi.md` inside the skill directory and link to it from `SKILL.md` for people. Use a separate discoverable directory under `.agents/skills/` for each skill. Register user-supplied skills here after reviewing their scope.

## Workflow

| Skill | Use | Versions |
|---|---|---|
| `spec-driven-workflow` | Coordinate all nine stages or process a fresh-chat handoff | [EN](../.agents/skills/spec-driven-workflow/SKILL.md) · [VI](../.agents/skills/spec-driven-workflow/references/vi.md) |

Use Superpowers `brainstorming` and `grill-me` with `grilling` for Specify and Clarify when installed or explicitly requested. Use `writing-plans` for Plan, test-driven development guidance for Test and Implement, and verification guidance for Converge. Apply the stage ownership and chat boundaries in this project. Install or register external skill dependencies in the destination environment as needed.

## Business skills

Add the skill ID, its applicable domain or rule, the stage that invokes it, and links to EN and VI. Use the [business skill template](templates/skills/business/SKILL.md).

## Technical skills

- **`graphify`** — Optional external skill for architecture and dependency discovery in Plan (3) and Analyze (4). Use the [Graphify setup and scope](../docs/context/technical/README.md#graphify).

Add the skill ID, its applicable stack or task, the stage that invokes it, and links to EN and VI. Use the [technical skill template](templates/skills/technical/SKILL.md).

[Vietnamese reference](SKILLS.vi.md)
