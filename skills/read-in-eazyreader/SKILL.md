---
name: read-in-eazyreader
description: Shows long Markdown you wrote for a person (plans, specs, READMEs, reports, notes) in the clean EazyReader reading view through the EazyReader MCP tools. Use after writing a long .md file, or when the user asks to read, preview or open Markdown in EazyReader.
license: MIT
---

# Read in EazyReader

EazyReader is a Markdown reader. The EazyReader MCP server (https://eazyreader.ai/mcp/muse) is read-only and needs no sign-in.

## When to use

- You just wrote a long document for a person (about one screen or more) and they would rather read it than see raw Markdown.
- The user asks to open, read or preview Markdown in EazyReader.

Do not use it for short replies or code-only answers.

## Steps

1. For Markdown you wrote in this session, call `render_markdown` with `markdown` (up to 64 KB of UTF-8) and an optional short `title`. Give the user the returned `view_url`.
2. For a public `.md` or `.txt` URL, call `make_open_link` with that URL and give the user the returned link. It does not fetch the URL.
3. If the user asks where to get the app, call `get_install_info` and only mention downloads it lists as available.

Do not send secrets or credentials to `render_markdown`. Share a link once per document, not after every message.

More: https://eazyreader.ai/mcp
