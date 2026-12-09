# claude-marketplace

My Claude Code plugins. Each plugin lives in its own repository, and this one only lists them so you can add them all from one place.

| Plugin | Repository | What it does |
|---|---|---|
| `sei` | [sei-skills](https://github.com/ItzTas/sei-skills) | Drafts and reviews documents in SEI through the SEI MCP (Portuguese) |
| `transferegov` | [transferegov-skills](https://github.com/ItzTas/transferegov-skills) | Works the Transferegov.br partnership pipeline with Playwright and SEI (Portuguese) |
| `autonomy` | [autonomy-skills](https://github.com/ItzTas/autonomy-skills) | Sets how much Claude does without asking first, per session, with `/autonomy` |
| `testability` | [testability-skills](https://github.com/ItzTas/testability-skills) | Makes Claude build the means to check its own work before handing checks to you |

## Install

```
/plugin marketplace add ItzTas/claude-marketplace
/plugin install autonomy@itztas
```

Swap `autonomy` for any plugin in the table.
