# Shared Agent Toolkit

A shared collection of personal skills and agent workflows from people who like working together. These are the things we reach for when reviewing, building, debugging, and learning with coding agents.

This is a collection, not a single prescribed way to work. Different takes on the same job are welcome.

## Skills

| Skill | What it does | Compatibility |
| --- | --- | --- |
| [review](skills/review/SKILL.md) | Reviews a change for concrete bugs and contract breaks. | Portable draft; Claude Code and Codex testing welcome. |
| [grill-me](skills/grill-me/SKILL.md) | Stress-tests a plan in rounds of numbered questions, each with a recommended answer. | Claude Code. Adapted from Matt Pocock. |
| [wait-what](skills/wait-what/SKILL.md) | Makes the agent re-pitch a message that didn't land, in plain language. | Claude Code; only runs when invoked. Adapted from Matt Pocock. |
| [prototype](skills/prototype/SKILL.md) | Builds a throwaway prototype: a clickable logic demo or switchable UI variants. | Claude Code. Adapted from Matt Pocock. |
| [to-questionnaire](skills/to-questionnaire/SKILL.md) | Turns a decision you can't answer alone into a questionnaire for someone else. | Claude Code; only runs when invoked. Adapted from Matt Pocock. |
| [tdd](skills/tdd/SKILL.md) | Red-green test-first loop with rules for where tests go and what makes one worth keeping. | Claude Code. Adapted from Matt Pocock. |
| [codebase-design](skills/codebase-design/SKILL.md) | Vocabulary and method for designing deep modules and choosing seams. | Claude Code. Adapted from Matt Pocock. |

The first review skill is adapted from an existing personal workflow, with project-specific details removed. Please share your own favorites and improve it with real-world experience.

## Getting started

Browse the skills, pick one that sounds useful, and follow the [installation guide](docs/installation.md). Review a skill and any scripts it includes before installing it.

Skills are focused instructions an agent can use for a task. [Harnesses](harnesses/README.md) can contain broader setups or workflows that bring multiple pieces together.

## Contributing

Have a favorite skill, an alternative approach, or a useful harness? We'd love to see it. See [CONTRIBUTING.md](CONTRIBUTING.md) for the few details that help others try it.
