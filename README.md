# Skills

Agent skills maintained by [Zac Hamann](https://zhamann.com), who uses them to build [beka](https://github.com/zhamann/beka), [jethro](https://github.com/zhamann/jethro), [yehi](https://github.com/zhamann/yehi), and [manna](https://github.com/zhamann/manna). Install one with:

```bash
npx skills add zhamann/skills --skill <name>
```

| Skill | What it does |
|---|---|
| [`prompt`](./prompt/SKILL.md) | Create, review, debug, and refactor prompts, system instructions, and skills as clear, minimal specifications. When a model misbehaves, the skill rewrites the principle the model misread instead of adding a one-off exception. |
| [`code`](./code/SKILL.md) | Write, fix, review, and refactor code as a clear, minimal expression of intended behavior. A bug fix corrects the rule the code got wrong instead of patching the one case that failed, and no abstraction goes in until the code needs it. |
| [`write`](./write/SKILL.md) | Write prose people want to read, with a real point of view and a voice suited to its audience, whether drafting from scratch or revising existing text. |
| [`ship`](./ship/SKILL.md) | Commit, open, watch, and merge GitHub pull requests. Mixed changes become coherent commits and independent or stacked PRs, failing checks and review feedback get fixed, and nothing merges until you ask. |

## License

MIT
