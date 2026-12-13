# Use Claude or another AI agent

DiagramPilot isn't tied to GitHub Copilot. Pick the row that fits:

| You have | Use | API key? |
|---|---|---|
| An Anthropic API key | [Claude inside VS Code](#claude-inside-vs-code) | Yes |
| Claude Code | [Claude Code](#claude-code) | No |
| Claude Desktop, Codex, Gemini CLI or another agent | [Other agents](#other-agents) | No: the agent uses its own AI |

## Claude inside VS Code
1. Press `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS), run **DiagramPilot: Set Anthropic API Key** and paste the key. It is kept in
   VS Code's secret storage.
2. Run **DiagramPilot: Test AI Connection**.
3. Open a diagram, press `Ctrl+Alt+U` (`Cmd+Alt+U`) and describe the change. **DiagramPilot: New Diagram with AI…** draws a new one.

With a key set, these commands use Claude even if you also have Copilot. To choose yourself, set `diagramPilot.aiProvider`
to `anthropic` or `copilot`. `@diagrampilot` in Copilot Chat always uses the model picked in the chat box.

**Company gateway:** set `diagramPilot.apiBaseUrl` to its address, and `diagramPilot.apiAuth` to `bearer` if it needs that. Set both in your user settings.

## Find the engine's path
Agents outside VS Code start DiagramPilot's engine themselves, so they need to know where it is. This prints the path:

**Windows (PowerShell)**
```powershell
(Get-ChildItem "$HOME\.vscode\extensions\kushkumar.diagrampilot-*\backend\uml_ai.py" | Sort-Object { [version]($_.FullName -replace '.*diagrampilot-([\d.]+).*', '$1') } | Select-Object -Last 1).FullName
```
**macOS and Linux**
```bash
ls -d ~/.vscode/extensions/kushkumar.diagrampilot-*/backend/uml_ai.py | sort -V | tail -1
```
Use it in place of `ENGINE_PATH` below. On macOS and Linux, write `python3` instead of `python`.

The path contains the version number, so set the agent up again after you update DiagramPilot.

## Claude Code
1. In a terminal:
   ```bash
   claude mcp add --scope user diagrampilot -- python "ENGINE_PATH" mcp
   ```
2. Check it with `claude mcp list`. It should say **Connected**.
3. Optional: add DiagramPilot's skill, so Claude Code uses DiagramPilot for draw.io files without being told.
   **Windows (PowerShell)**
   ```powershell
   $ext = Split-Path (Split-Path "ENGINE_PATH")
   New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
   Copy-Item "$ext\skills\diagrampilot" "$HOME\.claude\skills\" -Recurse -Force
   ```
   **macOS and Linux**
   ```bash
   ext=$(dirname "$(dirname "ENGINE_PATH")")
   mkdir -p ~/.claude/skills && cp -r "$ext/skills/diagrampilot" ~/.claude/skills/
   ```
4. Start `claude` in the folder with your diagrams and ask (see [What to ask](#what-to-ask)).

After an update, run `claude mcp remove --scope user diagrampilot`, then steps 1 and 3 again.

## Other agents
Any agent that can run a local MCP server works. MCP is the standard way to give an agent extra tools.

**Codex**
```bash
codex mcp add diagrampilot -- python "ENGINE_PATH" mcp
```

**Gemini CLI**
```bash
gemini mcp add diagrampilot python "ENGINE_PATH" mcp
```

**Claude Desktop:** open **Settings › Developer › Edit Config**, add this, then quit and start Claude Desktop again.
In this file, write each `\` in a Windows path as `\\`.
```json
{
  "mcpServers": {
    "diagrampilot": {
      "command": "python",
      "args": ["ENGINE_PATH", "mcp"]
    }
  }
}
```

**Any other agent** (Cursor, Windsurf and so on): look for **MCP servers** in its settings. Most take the same JSON. If it
asks for the parts one by one, the type is **stdio**, the command is `python`, and the arguments are the path and `mcp`.

## What to ask
Name the file. Copilot in VS Code gets DiagramPilot's skill with the extension, and Claude Code gets it with step 3
above: the skill tells the agent to use DiagramPilot for draw.io files. Other agents don't have it, so say
"use DiagramPilot" to make sure the agent doesn't edit the file by itself:

- *Use DiagramPilot: in nvme_read.drawio, for reads, DMA the data to host memory (PRP) before posting the completion*
- *Use DiagramPilot to draw gc.drawio: how garbage collection works in the FTL*
- *Show me the change first, don't write it yet*
- *Undo that change*

Agents don't show the before and after pictures. Ask to see the change first, or keep **DiagramPilot: Open Diagram Viewer**
open in VS Code: it updates after each change. [What can I ask?](what-can-i-ask.md) has more requests to copy.

The agent may ask before it uses a tool. These are the five it can use:

| Tool | What it does |
|---|---|
| `read_diagram` | Reads what is in a diagram. Changes nothing |
| `change_diagram` | Checks a change, then makes it. If a check fails, nothing is written |
| `create_diagram` | Draws a new diagram in a new file |
| `undo_change` | Takes back the last change |
| `export_diagram` | Gives Mermaid or PlantUML text, or an SVG file |

## What the AI sees
DiagramPilot gives the AI your request and the diagram's text: names, labels, connections, titles and notes. An agent that can open files
could also read the file itself. Use an AI your company has approved for the diagrams you open.
