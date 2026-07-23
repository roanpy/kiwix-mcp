# kiwix-mcp

Local, read-only MCP server for searching and reading ZIM archives.

Place archives in:

```text
~/.local/share/kiwix-mcp/archives
```

Run over stdio:

```bash
uv run --frozen python server.py
```

Tools:

- `search`: full-text search when the ZIM contains an index; title fallback otherwise.
- `read_article`: bounded text extraction for a search result.

