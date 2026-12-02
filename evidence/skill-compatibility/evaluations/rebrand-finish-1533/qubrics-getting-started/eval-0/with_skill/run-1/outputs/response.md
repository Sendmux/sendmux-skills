Connect your MCP client to the official hosted OAuth endpoint at `https://mcp.qubrics.com/mcp`.

For a local server, install the `qubrics-mcp` package from PyPI:

```bash
pipx install qubrics-mcp
```

The local server gives `QUBRICS_API_KEY` precedence over the legacy fallback, `SENDMUX_API_KEY`.
