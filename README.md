# Clean Reactive Architecture Skills

[Agent skills](https://agentskills.io) that teach coding agents (Claude Code,
Codex, Cursor and others) Clean Reactive Architecture. The skills are
framework- and language-agnostic.

## Skills

- [clean-reactive-architecture](./clean-reactive-architecture/SKILL.md) - the
  units, their responsibilities, allowed dependencies, boundaries, the
  read/write flow, composition roots and inlined units.
- [clean-reactive-architecture-review](./clean-reactive-architecture-review/SKILL.md) -
  an architecture-only review of a PR, branch or path against that skill.
  Reports structural violations only, no bugs, UX or style. Needs
  `clean-reactive-architecture` installed too.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add clean-reactive/skills
```

Add `-g` to install for your user instead of the current project, or
`--skill clean-reactive-architecture` to pick a single skill.

Or copy a skill folder by hand into your agent's skills directory, for
example `.claude/skills/` in a project or `~/.claude/skills/` for Claude Code.

## See also

- [Documentation](https://github.com/clean-reactive/documentation) - the
  architecture, its reasoning and the development methodology.

## License

[MIT](./LICENSE)
