# Skills

Four agent skills for the code, prose, prompts and pull requests a coding agent works on every day. Each is one Markdown file with no scripts, so you can read what you're installing. Install one with:

```bash
npx skills add zhamann/skills --skill <name>
```

| Skill | What it does |
|---|---|
| [`prompt`](./prompt/SKILL.md) | Create, review, debug, and refactor prompts, system instructions, and skills as clear, minimal specifications. When a model misbehaves, the skill rewrites the principle the model misread instead of adding a one-off exception. |
| [`code`](./code/SKILL.md) | Write, fix, review, and refactor code as a clear, minimal expression of intended behavior. A bug fix corrects the rule the code got wrong instead of patching the one case that failed, and no abstraction goes in until the code needs it. |
| [`write`](./write/SKILL.md) | Write prose people want to read, with a real point of view and a voice suited to its audience, whether drafting from scratch or revising existing text. |
| [`ship`](./ship/SKILL.md) | Commit, open, watch, and merge GitHub pull requests. Mixed changes become coherent commits and independent or stacked PRs, failing checks and review feedback get fixed, and nothing merges until you ask. |

## How they change

Each skill is revised when an agent using it gets something wrong, and the [merged pull requests](https://github.com/zhamann/skills/pulls?q=is%3Apr+is%3Amerged) say what went wrong and what changed. `ship`, for example, used to check a pull request every 30 to 60 seconds, and each check cost a full model turn, so it now waits on one blocking command. A change rewrites the rule the agent misread instead of adding an exception, which is what the `prompt` skill teaches and what keeps the files short.

`ship` needs git and the [GitHub CLI](https://cli.github.com). It never approves its own pull request, and nothing merges until you ask.

## Author

Maintained by [Zac Hamann](https://zhamann.com), who uses them to build [jethro](https://github.com/zhamann/jethro), [jericho](https://github.com/zhamann/jericho), [goshen](https://github.com/zhamann/goshen), [yehi](https://github.com/zhamann/yehi), [beka](https://github.com/zhamann/beka), and [manna](https://github.com/zhamann/manna). [Tell your agent what you want, not what to avoid](https://zhamann.com/blog/tell-your-agent-what-you-want/) explains the idea behind them.

## License

MIT
