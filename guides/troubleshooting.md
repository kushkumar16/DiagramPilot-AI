# Troubleshooting

Start with **DiagramPilot: Test AI Connection** (`Ctrl+Shift+P`, `Cmd+Shift+P` on macOS). It checks Python, the engine
and the AI in one go. For details of any error, open **View › Output** and pick **DiagramPilot** in the list.

## Python
### "DiagramPilot needs Python 3.10 or newer"
1. Install Python from [python.org](https://www.python.org/downloads/). On Windows, tick **Add python.exe to PATH**.
2. Close every VS Code window and open it again.
3. Still not found? Put the full path of Python in the setting `diagramPilot.pythonPath`.

To find that path, run `python -c "import sys; print(sys.executable)"` in a terminal (`python3` on macOS and Linux).

## GitHub Copilot
### "No GitHub Copilot model is available"
Sign in to GitHub Copilot in VS Code and run the test again. Using a company account? Copilot may need to be enabled
for you.

### VS Code asks whether DiagramPilot may use Copilot
Choose **Allow**. If you said no earlier, run **Manage Language Model Access…** from the Command Palette and allow
DiagramPilot there.

### "it asked a question instead of making the test edit"
Small models often do this. Run **DiagramPilot: Choose Copilot Model…** and pick a larger one. In chat, DiagramPilot uses
the model picked in the chat box, so change it there too.

### Copilot stops answering after a while
You may have reached your Copilot plan's request limit. Wait for it to reset, use another model, or
run **DiagramPilot: Set Anthropic API Key** to use Claude instead.

### "This version of VS Code has no language model API"
Update VS Code.

## Copilot Chat
### `@diagrampilot` doesn't appear
1. Use the Chat view (`Ctrl+Alt+I`) in a normal VS Code window, not the Agents window.
2. Check that DiagramPilot is installed and enabled in **Extensions**.
3. Run **Developer: Reload Window**. This is needed after installing a new version too.

### Copilot answers, but DiagramPilot isn't used
Start the message with `@diagrampilot` and pick it from the list. Without it, Copilot answers by itself.

### "Which diagram?"
Open the `.drawio` file, attach it with **#file**, or put its name in the message.

### "This suggestion has expired", or the file has changed since
The diagram was edited, or VS Code restarted, after the suggestion was made. Ask again.

## Agent mode asks for permission
That question comes from VS Code, not from DiagramPilot. It asks before an agent runs a command or changes a file.

**Fewest prompts:** use `@diagrampilot` or the Command Palette. Neither needs these approvals.

**To stay in agent mode:**
1. Start the request with "Use the DiagramPilot tools, not the terminal". Each new terminal command asks again.
2. At the first prompt, open the arrow beside **Allow** and choose **Always Allow Tools from DiagramPilot**.

Don't turn on global auto-approve. It lets the agent run any command on your machine.

**The DiagramPilot tools are missing:** agent tools need VS Code 1.101 or newer. Press `Ctrl+Shift+P`, run
**MCP: List Servers** yourself, then pick **DiagramPilot** and **Start Server**. Copilot can't do this step for you.

## Requests and results
### DiagramPilot asks which one you mean
More than one thing fits your words. Answer with the name as it is drawn. **DiagramPilot: Show What the AI Understands**
lists the names.

### "DiagramPilot could not apply this change"
Choose **Rephrase** and use the names in the diagram. For a big request, make one change at a time.

### The change is right, but a block or arrow sits badly
Drag it in draw.io: later changes keep your layout. Or choose **Undo** and ask again with the place in the request, for
example "add a write cache to the left of the buffer manager".

### I want the old diagram back
Click **Undo** on the message after a change. Once that message is gone, restore the file from git, or ask for the
opposite change ("remove the LDPC decoder and link the two blocks again"). Keep diagrams in git, or copy a file before a
big change.

### A shape is missing from what the AI understands
A plain shape with no name and no arrows counts as decoration, and legends are skipped. Give the shape a name or connect
it with an arrow, then check again with **Show What the AI Understands**.

### PNG or PDF export fails
Those two need the [draw.io desktop app](https://github.com/jgraph/drawio-desktop). SVG, PlantUML and Mermaid don't.

## Still stuck?
Send the person who shared DiagramPilot with you the error message, your operating system, and your Python and VS Code versions. The text in
**Output › DiagramPilot** helps too, but it can contain file names and diagram text, so check it before you share it.
