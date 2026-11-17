### The client shows the server as disconnected

Almost always `No module named se2_mcp`: set `PYTHONPATH` to the Drydock folder and use the full path to `python.exe`. See [[MCP clients]].

### The index is still building

The first run reads the whole SDK and takes a couple of minutes. Lookups made before it is ready answer "not ready, try again" instead of hanging.

### The model writes JSON instead of acting

The model is not making real tool calls. Use a model with tool calling, and in llama.cpp start the server with `--jinja`.

### My mod loads but does nothing

Run `audit_project` on it, then `mod_recipes('troubleshoot')`. The most common cause is an `Assets.meta` with no definition set, which makes the game skip the whole mod without saying so.

### Where are my files?

| What | Where |
|---|---|
| Search index and settings | `%LOCALAPPDATA%\se2-mcp` |
| Backups of every file Drydock replaced | `.backups\` in the Drydock folder |

Still stuck? [Open an issue](https://github.com/heft21/drydock-se2/issues).
