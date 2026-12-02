1. Install the local MCP package.

   ```bash
   pip install qubrics-mcp==3.0.1
   ```

2. Merge this entry into your Claude Code project’s `.mcp.json`.

   ```json
   {
     "mcpServers": {
       "qubrics-mailbox": {
         "type": "stdio",
         "command": "qubrics-mcp-mailbox",
         "args": [],
         "env": {
           "QUBRICS_API_KEY": "${QUBRICS_MBX_KEY}"
         }
       }
     }
   }
   ```

3. Launch Claude Code in an isolated environment. Clear inherited `QUBRICS_` and `SENDMUX_` credential and MCP overrides, along with `OPENAPI_INPUT_DIR`. Then load `QUBRICS_MBX_KEY` from your secret store using a mailbox key (`smx_mbx_`) or a mailbox-scoped agent token (`smx_agent_`). Claude Code expands the variable when it starts the server. Keep the credential value out of `.mcp.json`, command arguments and output.

4. Restart Claude Code or refresh its MCP servers. Open `/mcp`, find `qubrics-mailbox`, and inspect its visible tools. Expect `mailbox_get_connection`, `mailbox_list_granted_mailboxes`, and `mailbox_search_message_snippets`. If you see any `management_*` or `sending_*` tools, including their `qubrics_` aliases, check which server entry loaded.

5. Run `qubrics-mailbox:mailbox_get_connection` without a mailbox selector. Verify that the returned identity matches the intended account. If the credential covers multiple mailboxes, use `mailbox_list_granted_mailboxes` to verify the intended mailbox and use its returned `mailbox_id` for subsequent calls. Resolve any identity or mailbox mismatch before accessing mail.
