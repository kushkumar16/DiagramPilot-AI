<img src="images/logo.png" alt="DiagramPilot logo" width="96">

# DiagramPilot

Change your draw.io diagrams by describing the change in plain English, inside VS Code or in your browser. You see a before/after preview before
anything is saved, and your layout and styles are kept.

![An NVMe read flow before and after: step 4a, DMA read data to host, is added](guides/images/command-flow.svg)

*"For reads, DMA the data to host memory (PRP) before posting the completion"*

## Install
You need VS Code, Python 3.10 or newer, and GitHub Copilot (signed in) or an Anthropic API key.

1. Download `diagrampilot-0.1.10.vsix` from the [latest release](https://github.com/kushkumar16/DiagramPilot-AI/releases/latest).
2. In VS Code, open **Extensions**, then the **…** menu, then **Install from VSIX…**, and choose the file.
3. Press `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS) and run **DiagramPilot: Get Started**. It checks your setup and takes you
   through a first change on a sample diagram.

**Watch it first:** [Get Started video](get_started.mp4) (1 min 48 s, captions, no sound). The AI's answers in it were
prepared in advance.

## Try it
- **Change a diagram:** open a `.drawio` file, press `Ctrl+Alt+U` (`Cmd+Alt+U` on macOS) and type, for example, *"Add an LDPC
  decoder between the NAND interface and the buffer manager"*. Check the preview, then click **Apply**.
- **Draw a new one:** in Copilot Chat, type `@diagrampilot /new NVMe write path with the FUA check`.
- **In your browser:** [use DiagramPilot on a local web page](guides/browser.md), with or without a key, or add it to
  Chrome or Edge with no Python.

## Features
- **Edits in plain English:** add, rename, move, connect or delete parts of command flows, block, state, activity,
  component, use case and class diagrams.
- **Click to change:** click a block, arrow or message, or select several, then type what should change.
- **Titles, notes, dividers and brackets:** add and change them in plain English too.
- **In your browser:** a local web page to change diagrams and draw new ones. An **Edit** button, off by default, opens a
  file in draw.io to adjust it by hand. Also as a Chrome and Edge extension, with no Python to install.
- **New diagrams from a description:** flows, state machines, block diagrams and sequence diagrams, laid out for you. Select text from a
  spec and right-click to draw it.
- **Draw from code:** a state machine from your SystemVerilog, Verilog, VHDL or C/C++ source, without AI.
- **Across diagrams:** apply one change notice to the diagrams it names, or rename a name in all of them.
- **Check a diagram:** finds states nothing leaves, unanswered decisions and unconnected shapes, without AI. Your AI can then propose the fix.
- **Looks:** colours, fonts, shapes and arrow styles in flow, block and state diagrams.
- **Safe changes:** every change is checked before it is saved, and you can undo it. If a request could mean more than one
  thing, DiagramPilot asks.
- **Your choice of AI:** GitHub Copilot, Claude, or another agent such as Codex or Gemini CLI.
- **Check against code:** finds state names, transitions and values that no longer match your C, C++, SystemVerilog,
  Verilog or VHDL. It runs on your machine, without AI.
- **Viewer and export:** a live viewer in VS Code, and export to an interactive web page (one file you can open in any browser or email: zoom, click an element, search, and step through a sequence diagram message by message), SVG, PlantUML and Mermaid. PNG and PDF need the draw.io
  desktop app.
- **Readable git diffs:** `git diff` shows what changed in a diagram instead of raw XML.

## Guides
- [Use it in your browser](guides/browser.md): with or without a Claude key
- [What can I ask?](guides/what-can-i-ask.md): example requests to copy, with before and after pictures
- [Use Claude or another AI agent](guides/claude-and-other-agents.md): Claude, Codex, Gemini CLI and others
- [Troubleshooting](guides/troubleshooting.md): setup and Copilot problems

## What the AI sees
DiagramPilot gives the AI your request and the diagram's names, labels, connections, titles and notes. An agent that can open files
could also read the file itself. If you copy the prompt into another assistant (the browser page without a key), that
text goes to it too. Text you draw a diagram from is sent as written. If you turn on **Edit**,
the draw.io page at the address you set gets the whole file. Use an AI and an editor your company has approved.
