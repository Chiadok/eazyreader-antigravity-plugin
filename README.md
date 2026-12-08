# EazyReader for Antigravity

An Antigravity plugin that connects to the public EazyReader MCP server and adds one skill. EazyReader is a Markdown reader for Mac and Windows PC. It turns the `.md` files your agent writes into clean, readable pages. Site: https://eazyreader.ai

The plugin ships no app or server code. It points Antigravity at the live remote MCP server at `https://eazyreader.ai/mcp/muse` (Streamable HTTP). No sign-in or API key is needed.

## What is included

- **MCP server `eazyreader`** with three read-only tools:
  - `render_markdown`: turn Markdown the agent wrote into a clean EazyReader reading view link. The document is compressed into the part of the link after `#`, which browsers never send to a server. Up to 64 KB of UTF-8 Markdown.
  - `make_open_link`: turn a public `.md` or `.txt` URL into an Open in EazyReader link. It does not fetch the URL and stores nothing.
  - `get_install_info`: return live download status for the EazyReader apps.
- **Skill `/read-in-eazyreader`**: tells the agent when to show a long document in the reading view.

## Install from GitHub

```bash
git clone https://github.com/Chiadok/eazyreader-antigravity-plugin
agy plugin validate --strict ./eazyreader-antigravity-plugin
agy plugin install ./eazyreader-antigravity-plugin
agy plugin list
```

## Use the MCP server without the plugin

Add this to `~/.gemini/config/mcp_config.json` (or `.agents/mcp_config.json` in a workspace):

```json
{
  "mcpServers": {
    "eazyreader": {
      "serverUrl": "https://eazyreader.ai/mcp/muse"
    }
  }
}
```

More setup options: https://eazyreader.ai/mcp

## Privacy

See https://eazyreader.ai/privacy

## License

MIT. Copyright (c) 2026 Dataholm LLC DBA EazyReader. EazyReader is a trademark of Dataholm LLC.
