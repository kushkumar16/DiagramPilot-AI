# Use DiagramPilot in your browser

DiagramPilot can run as a small web page on your own computer. That suits anyone who keeps diagrams but doesn't use
VS Code. It does two things:
- **Change a diagram:** pick a draw.io file, click what to change (or don't), describe the change, look at the before
  and after, then apply it, with Undo, or download the result.
- **Draw a new diagram:** describe a flow, a state machine or a block diagram, look at it, then save it in the folder
  or download it.

## Start it
You need Python 3.10 or later. In a terminal, run the engine on the folder that holds your diagrams:

```bash
python "ENGINE_PATH" serve "C:\path\to\diagrams"
```

[Find the engine's path](claude-and-other-agents.md#find-the-engines-path) shows what to put in place of `ENGINE_PATH`.
On macOS and Linux, write `python3`.

**No VS Code?** The `.vsix` file from the release is a zip. Copy it, rename the copy to `.zip` and unzip it. `ENGINE_PATH`
is then `extension/backend/uml_ai.py` inside that folder.

Your browser opens the page. If it doesn't, open the address the terminal prints. That address holds a key for this
session, so don't share it. Press `Ctrl+C` in the terminal to stop.

- `--port 9000` picks another port (8765 by default; a free one is used if it is taken).
- `--no-browser` prints the address without opening a browser.

## Which AI works out the change
**Claude:** set your key in the same terminal before you start, then the page says "AI: claude-…" at the top right.

```powershell
$env:DIAGRAMPILOT_API_KEY = "sk-ant-…"          # PowerShell
```
```bash
export DIAGRAMPILOT_API_KEY="sk-ant-…"           # macOS and Linux
```

A company gateway uses `DIAGRAMPILOT_BASE_URL` (plus `DIAGRAMPILOT_AUTH_TOKEN` if it takes a bearer token). Only the
parsed diagram is sent, never the file.

**No key:** the page says "AI: no key set", and the main button reads **Copy the prompt**.
1. Describe the change or the new diagram, then choose **Copy the prompt**.
2. Paste the prompt into an assistant your team may use with the diagram.
3. Paste its JSON answer into the box under **No key? Use another assistant** and choose **Preview this answer**.

DiagramPilot checks every op in the answer before you see the preview, just as it does for Claude. In the steps
below, **Draw it** and **Preview change** are these three steps when there is no key.

## Change a diagram
1. Choose a file on the left. Pages show as tabs above the picture.
2. To make the change about something on the picture, click it. Shift+click or drag a box to pick several, and Esc
   clears the selection.
3. Describe the change and choose **Preview change** (or press Ctrl+Enter).
4. Look at how it was understood, the list of changes, the before and after, and the model diff. Then choose
   **Apply**, or **Back** to change the request.
5. **Undo** puts the file back as it was before DiagramPilot's last change. **Download** saves a copy of the file as
   it is now.

If the AI needs to know more, it asks above the picture: add the answer to your request and preview again.

## Draw a new diagram
1. Choose **+ New diagram** above the list. The page shows a few example descriptions: click one to start from it.
2. Describe the diagram: the steps or blocks, how they connect, and what happens when something fails. Then choose
   **Draw it**. DiagramPilot lays it out itself; the AI only names the steps and the arrows.
3. Look at the picture and the list of steps and arrows. Change the file name if you like (a folder inside the one
   you started on works too, as `flows/read.drawio`), then choose **Save in folder**, or **Download** to keep it
   elsewhere. **Back** lets you change the description.
4. The new file opens, ready to change. **Undo** removes it again, unless it was changed since.

A new diagram never replaces a file: choose another name when the one you typed is taken.

## What it may touch
- It answers only on this computer (127.0.0.1), and only pages opened with the session's address.
- It opens and saves only draw.io files (`.drawio`, `.dio`, `.drawio.svg`) inside the folder you started it on.
  New diagrams go there too, and never over a file that is already there.
- **Apply** refuses when the file changed after the preview, and **Undo** refuses when the file was changed outside
  DiagramPilot after the last change, so neither loses someone else's work. Use draw.io or git to go back then.
- The line under the toolbar says what on the page is left out: the AI doesn't see it and changes won't touch it.
  **Show them** outlines it on the picture.
