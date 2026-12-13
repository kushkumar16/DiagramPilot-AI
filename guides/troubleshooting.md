# Troubleshooting

Start with **DiagramPilot: Test AI Connection** (`Ctrl+Shift+P`, `Cmd+Shift+P` on macOS). It checks Python, the engine
and the AI in one go. For details of any error, open **View › Output** and pick **DiagramPilot** in the list.

## Python
### "DiagramPilot needs Python 3.10 or newer"
1. Install Python from [python.org](https://www.python.org/downloads/). On Windows, tick **Add python.exe to PATH**.
2. Close every VS Code window and open it again.
3. Still not found? Put the full path of Python in the setting `diagramPilot.pythonPath`, in your user settings.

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

## A diagram isn't read right
To see every diagram in a folder at once, run `python "ENGINE_PATH" scan "C:\path\to\diagrams"`
([Find the engine's path](claude-and-other-agents.md#find-the-engines-path)). For each page it lists the type found, what
was read, and how much was left out and why. It changes nothing and sends nothing anywhere. Add `--names` to see the
words on the left-out shapes.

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
The viewer says when something on the page is left out, under the toolbar: "5 things on this page are left out …".
Click **Show them** to outline them on the picture. **Show What the AI Understands** lists them under "Left out", with
the reason for each:

- **legend:** a legend explains the drawing, so it isn't part of it.
- **decoration:** a plain shape with no name and no arrows. Give it a name or connect it with an arrow.
- **arrows not joined to shapes at both ends:** drag each end onto its shape until the shape's outline turns blue.
- **pictures:** images aren't read.
- **shapes with draw.io data:** a shape with a link, a tooltip or **Edit Data** properties isn't read yet.
- **not recognised:** DiagramPilot doesn't know what the shape is. Tell the person who shared DiagramPilot with you, with the file if you can share it.

Shapes you hid in draw.io, or that sit on a hidden layer, are left out too, just as draw.io leaves them out of the
picture. DiagramPilot keeps them in the file but never reads or changes them. To include them, show the layer in
draw.io (**View › Layers**).

### A diagram won't open
DiagramPilot doesn't read a file over 32 MB, with more than 200 pages, or with more than 20,000 shapes on one page;
the error says which. Split the file into smaller ones in draw.io. A file that declares XML entities isn't read
either: draw.io never writes them, so the file didn't come from draw.io as it is.

### PNG or PDF export fails
Those two need the [draw.io desktop app](https://github.com/jgraph/drawio-desktop). SVG, PlantUML and Mermaid don't.

## Still stuck?
Run **DiagramPilot: Copy Diagnostics** and send the result, with the error message, to the person who shared DiagramPilot with you. It lists the
versions of DiagramPilot, VS Code and Python, which AI is set up, and whether the draw.io app is found. It holds nothing
from your diagrams and no keys. The text in **Output › DiagramPilot** helps too, but it can contain file names and
diagram text, so check it before you share it.
