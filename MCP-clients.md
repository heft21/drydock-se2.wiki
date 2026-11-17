Drydock is an MCP server over stdio, so any MCP client can use it: Claude Desktop, Claude Code, LM Studio, or your own agent.

## Claude Desktop

Add this to `%APPDATA%\Claude\claude_desktop_config.json` and restart Claude Desktop:

```json
{
  "mcpServers": {
    "se2-modsdk": {
      "command": "C:\\path\\to\\python.exe",
      "args": ["-m", "se2_mcp"],
      "env": { "PYTHONPATH": "C:\\path\\to\\drydock-se2" }
    }
  }
}
```

## Claude Code

```
claude mcp add se2-modsdk --env PYTHONPATH=C:\path\to\drydock-se2 -- C:\path\to\python.exe -m se2_mcp
```

## Any other client

The command is your `python.exe` with the arguments `-m se2_mcp`. Two things matter:

- **Set `PYTHONPATH`** to the Drydock folder. Clients do not reliably apply a working directory, and without it the server dies with `No module named se2_mcp`.
- **Use the full path to `python.exe`.** A bare `python` depends on the PATH the client inherits, which is not your shell's.

## How many tools

By default the client sees all 50 tools. A small model chooses better from fewer, so you can narrow the list with the `SE2_MCP_PROFILE` environment variable:

| Profile | Tools | About |
|---|---|---|
| `full` | 50 | everything, including the live editor, Mod HUB and Blender |
| `core` | 19 | knowledge, lookup, authoring and checking |
| `mini` | 8 | the smallest useful set |

```json
"env": { "SE2_MCP_PROFILE": "core" }
```

## The first two calls

A session starts with `work_on()`, which picks the mod to work on and remembers it, and ends with `finish_and_publish()`, which removes the editor bridge (it must never ship inside a mod) and says what still blocks publishing. The server's own instructions tell the model this; the [README](https://github.com/heft21/drydock-se2#readme) has the details of every tool.
