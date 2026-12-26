# Use DiagramPilot in your browser

DiagramPilot can run as a small web page on your own computer. That suits anyone who keeps diagrams but doesn't use
VS Code. It does two things:
- **Change a diagram:** pick a draw.io file, click what to change (or don't), describe the change, look at the before
  and after, then apply it, with Undo, or download the result.
- **Draw a new diagram:** describe a flow, a state machine, a block diagram or a sequence diagram, look at it, then save it in the folder
  or download it.

## As a Chrome or Edge extension (no Python)
The same page also comes as a browser extension, with nothing else to install.

1. Unzip `diagrampilot-chrome-VERSION.zip` from the release. It holds a folder called `diagrampilot`.
2. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and pick the `diagrampilot` folder. A welcome tab opens with a sample to try.

Then click the DiagramPilot icon and **Choose folder**, or right-click a `.drawio.svg` open in its own tab and choose
**Edit with DiagramPilot**. To let DiagramPilot ask Claude, click the **AI** chip and paste your key. It stays in the browser.
Without a key, use **Copy the prompt** as below. The **Help** link at the top of the page opens the welcome tab again.

Firefox has no folder picker, so the extension is for Chrome and Edge only.

## Start it
**From VS Code:** run **DiagramPilot: Open in Browser** (`Ctrl+Shift+P`), or right-click a folder in the Explorer and
choose it. Your browser opens on that folder. A Claude key you saved in VS Code is used there too, unless the AI
setting is Copilot, which the page can't use. The message that appears has **Copy Address** and **Stop**, and closing
VS Code stops it.

**From a terminal:** you need Python 3.10 or later. In a terminal, run the engine on the folder that holds your diagrams:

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
2. Paste the prompt into an assistant your team may use with the diagram, and copy its JSON answer.
3. Back on the page, choose **Paste the answer** (or press Ctrl+V anywhere on it): the preview opens. The browser may
   ask whether the page may read the clipboard. You can also paste or type into the box under **No key? Use another
   assistant** and choose **Preview this answer**.

DiagramPilot checks every op in the answer before you see the preview, just as it does for Claude. In the steps
below, **Draw it** and **Preview change** are these three steps when there is no key.

## Change a diagram
1. Choose a file on the left. Pages show as tabs above the picture.
2. To make the change about something on the picture, click it. Shift+click or drag a box to pick several, and Esc
   clears the selection.
3. Describe the change and choose **Preview change** (or press Ctrl+Enter).
4. Look at how it was understood, the list of changes, the before and after, and the model diff. Then choose
   **Apply**, or **Refine** to reword the request and preview again.
5. **Undo** puts the file back as it was before DiagramPilot's last change. **Download** saves a copy of the file as
   it is now. **Export…** saves the page shown as a picture (SVG), Mermaid or PlantUML; for PNG or PDF, open the file
   in draw.io. The SVG is DiagramPilot's own drawing, so it can differ a little from draw.io's.

If the AI needs to know more, it asks above the picture: add the answer to your request and preview again.

## Edit by hand (off unless you turn it on)
To move a box or fix a line yourself, turn on **Edit**. It opens the file in draw.io's own editor, inside the page.

- **From VS Code:** set **Diagram Pilot: Drawio Editor Url** to `https://embed.diagrams.net`, then run
  **DiagramPilot: Open in Browser** again.
- **From a terminal:** add `--drawio`, or `--drawio URL` for another address. `DIAGRAMPILOT_DRAWIO_URL` does the same.

**Check your data policy first.** The page at that address gets the whole file, not only what DiagramPilot reads for the
AI. draw.io says its editor works inside your browser, but it is code loaded from that site. draw.io supports this
"embed mode" only on `embed.diagrams.net`, so a copy you host yourself may behave differently. The address must start
with `https://` (`http://` only for this computer), and it needs a network that reaches it.

1. Choose a file, then **Edit**. Make your changes.
2. Choose draw.io's **Save**: the file is written and the editor closes. **Exit** or **Close** leaves without saving.
3. **Undo** puts the file back as it was.

draw.io writes the file its own way, so the first edit can show many changed lines in git. If the file changed while
you were editing, Save refuses: choose **Download my version** to keep your edits. `.drawio.svg` files can't be edited
here.

## Draw a new diagram
1. Choose **+ New diagram** above the list. The page shows a few example descriptions: click one to start from it.
2. Describe the diagram: the steps or blocks, how they connect, and what happens when something fails. Then choose
   **Draw it**. DiagramPilot lays it out itself; the AI only names the steps and the arrows.
3. Look at the picture and the list of steps and arrows. Change the file name if you like (a folder inside the one
   you started on works too, as `flows/read.drawio`), then choose **Save in folder**, or **Download** to keep it
   elsewhere. **Refine** lets you change the description and draw again.
4. The new file opens, ready to change. **Undo** removes it again, unless it was changed since.

A new diagram never replaces a file: choose another name when the one you typed is taken.

## What it may touch
- It answers only on this computer (127.0.0.1), and only pages opened with the session's address.
- It loads no other site in the page, except the draw.io editor when you turned **Edit** on.
- It opens and saves only draw.io files (`.drawio`, `.dio`, `.drawio.svg`) inside the folder you started it on.
  New diagrams go there too, and never over a file that is already there.
- **Apply** refuses when the file changed after the preview, and **Undo** refuses when the file was changed outside
  DiagramPilot after the last change, so neither loses someone else's work. Use draw.io or git to go back then.
- The line under the toolbar says what on the page is left out: the AI doesn't see it and changes won't touch it.
  **Show them** outlines it on the picture.
