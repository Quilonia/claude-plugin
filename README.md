# Quilonia for Claude

Ask your company's documents from Claude and get answers that cite the document, the page and the quoted passage,
with a link that opens the source in Quilonia so anyone can verify it.

[Quilonia](https://quilonia.com) is a workspace where a company keeps its contracts, policies, manuals, price lists
and spreadsheets and asks them questions. This repository is the Claude plugin marketplace for it.

## What is here

| Path | What it is |
|---|---|
| [`quilonia/`](quilonia) | The plugin: the Quilonia connector (remote MCP server, read only) and two skills. Its [README](quilonia/README.md) explains the tools, requirements and data use. |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | The marketplace catalog, so Claude Code can install the plugin from this repository. |

## Install

From the Claude directory, search for **Quilonia**. In Claude Code:

```
/plugin marketplace add Quilonia/claude-plugin
/plugin install quilonia@quilonia
```

Then connect: Claude opens Quilonia, you sign in with your own account and press **Allow**.

## Requirements

- A Quilonia account in a company workspace whose plan includes assistant connectors (the 14-day Pro trial does).
- An owner or administrator who turned connectors on in **Settings › Connectors**.

## Links

- Documentation: https://quilonia.com/en/docs/connectors
- Privacy policy: https://quilonia.com/en/legal/privacidad
- Terms: https://quilonia.com/en/legal/terminos
- Support: support@quilonia.com

## License

MIT, see [quilonia/LICENSE](quilonia/LICENSE).
