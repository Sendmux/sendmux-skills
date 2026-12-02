Connect your MCP client to the official hosted OAuth endpoint at `https://mcp.qubrics.com/mcp`.

For a local server, install the `qubrics-mcp` Python package from PyPI. This provides the `qubrics-mcp` executable.

```bash
pipx install qubrics-mcp
```

The local server reads `QUBRICS_API_KEY` before `SENDMUX_API_KEY`, and `QUBRICS_ACCESS_TOKEN` before `SENDMUX_ACCESS_TOKEN`. The `SENDMUX_*` names are legacy fallbacks.
