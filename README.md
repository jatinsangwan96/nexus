# nexus

The catalog of my personal Claude Code plugins. The marketplace is named `jatinsangwan`. This repo holds only `.claude-plugin/marketplace.json`, and every plugin lives in its own repo.

```sh
claude plugin marketplace add jatinsangwan96/nexus
claude plugin install foundry@jatinsangwan
```

| Plugin | Repo | What it does |
|---|---|---|
| foundry | [software-foundry](https://github.com/jatinsangwan96/software-foundry) | Generic software factory: request → spec → build → review → PR → merge/deploy on your yes |

To add a plugin, give it its own repo and add one entry to `plugins` in `.claude-plugin/marketplace.json`.
