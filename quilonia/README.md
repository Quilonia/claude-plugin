# Quilonia for Claude

Ask your company's documents from Claude. Quilonia answers only from the files your company keeps in its Quilonia
workspace and cites the document, the page or section and the quoted passage, with a link that opens the source so
anyone can verify the answer.

![Quilonia](assets/icon.png)

## What it adds

- **The Quilonia connector**: the remote MCP server at `https://api.quilonia.com/mcp`. Its tools are read only:
  - `ask` (Ask the company documents): a grounded answer with citations.
  - `list_documents` (List company documents): the documents the connection may use.
  - `search` and `fetch` (Search company documents, Read a company document): only when the company's administrator
    shares document text with assistants.
- **Two skills**:
  - `ask-company-documents`: when and how to call `ask`, and how to show answers with their citations.
  - `summarize-cited-document`: find one document and summarize it, citing a page or section for every point.

## Requirements

- A Quilonia account in a company workspace whose plan includes assistant connectors.
- An owner or administrator of the workspace turned connectors on in **Settings › Connectors**.

## Setup

1. Install the plugin from the Claude directory, or in Claude Code:

   ```
   /plugin marketplace add Quilonia/claude-plugin
   /plugin install quilonia@quilonia
   ```

   Claude adds the Quilonia connector.
2. Connect it: Claude opens Quilonia, you sign in with your own account and press **Allow**.
3. Ask, for example: "According to our documents, how much notice do we need to cancel the services agreement?"

Each person connects with their own account and sees exactly what they would see in Quilonia: restricted documents,
folders excluded from the AI and the Vault never reach the assistant. Every question counts toward the plan of the
workspace. Disconnect at any time from Quilonia, **Profile › Connected assistants**.

## Data and network

The plugin contains no code, scripts or hooks. Claude talks only to `https://api.quilonia.com` (the MCP endpoint and
its OAuth sign-in on `https://quilonia.com`). Answers, quoted passages and, if your company allows it, document text are
sent to Claude so it can show them to you; Quilonia does not store the conversation. Details in the documentation.

- Documentation: https://quilonia.com/en/docs/connectors
- Privacy policy: https://quilonia.com/en/legal/privacidad
- Terms: https://quilonia.com/en/legal/terminos
- Support: support@quilonia.com

## License

MIT, see [LICENSE](LICENSE).
