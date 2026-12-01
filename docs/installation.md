# Installing skills

Each skill is a directory containing `SKILL.md` and any supporting files. Copy the **whole directory** for the skill you want; don't overwrite an existing skill with the same name without checking it first.

For a personal installation available across projects:

- **Claude Code:** copy the skill directory into `~/.claude/skills/`.
- **Codex:** copy the skill directory into `~/.agents/skills/`.

For example, after cloning this repository, you can copy `skills/review` to the appropriate directory above. To update a copied skill, review the changes and copy the new version over your installed copy. Changes to this repository do not automatically update copies.

These locations are for local coding agents, not automatic installation into every Claude or ChatGPT product. Some skills may depend on tool-specific capabilities; check their compatibility and requirements before use. Consult the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) and [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills) for current installation options.
