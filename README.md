<img src="images/logo.png" alt="DiagramPilot logo" width="96">

# DiagramPilot

Change your draw.io diagrams by describing the change in plain English, inside VS Code. You see a before/after preview before
anything is saved, and your layout and styles are kept.

![An NVMe read flow before and after: step 4a, DMA read data to host, is added](guides/images/command-flow.svg)

*"For reads, DMA the data to host memory (PRP) before posting the completion"*

## Install
You need VS Code, Python 3.10 or newer, and GitHub Copilot (signed in) or an Anthropic API key.

1. Download `diagrampilot-0.1.1.vsix` from the [latest release](https://github.com/kushkumar16/DiagramPilot-AI/releases/latest).
2. In VS Code, open **Extensions**, then the **…** menu, then **Install from VSIX…**, and choose the file.
3. Press `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS) and run **DiagramPilot: Get Started**. It checks your setup and takes you
   through a first change on a sample diagram.

**Watch it first:** [Get Started video](get_started.mp4) (1 min 48 s, captions, no sound). The AI's answers in it were
prepared in advance.

## Try it
- **Change a diagram:** open a `.drawio` file, press `Ctrl+Alt+U` (`Cmd+Alt+U` on macOS) and type, for example, *"Add an LDPC
  decoder between the NAND interface and the buffer manager"*. Check the preview, then click **Apply**.
- **Draw a new one:** in Copilot Chat, type `@diagrampilot /new NVMe write path with the FUA check`.

## Features
- **Edits in plain English:** add, rename, move, connect or delete parts of command flows, block, state, activity,
  component, use case and class diagrams.
- **New diagrams from a description:** flows, state machines and block diagrams, laid out for you.
- **Looks:** colours, fonts, shapes and arrow styles in flow, block and state diagrams.
- **Safe changes:** every change is checked before it is saved, and you can undo it. If a request could mean more than one
  thing, DiagramPilot asks.
- **Your choice of AI:** GitHub Copilot, Claude, or another agent such as Codex or Gemini CLI.
- **Check against code:** finds state names, transitions and values that no longer match your C, C++, SystemVerilog,
  Verilog or VHDL. It runs on your machine, without AI.
- **Viewer and export:** a live viewer in VS Code, and export to SVG, PlantUML and Mermaid. PNG and PDF need the draw.io
  desktop app.
- **Readable git diffs:** `git diff` shows what changed in a diagram instead of raw XML.

## Guides
- [What can I ask?](guides/what-can-i-ask.md): example requests to copy, with before and after pictures
- [Use Claude or another AI agent](guides/claude-and-other-agents.md): Claude, Codex, Gemini CLI and others
- [Troubleshooting](guides/troubleshooting.md): setup and Copilot problems

## What the AI sees
DiagramPilot gives the AI your request and the diagram's names, labels and connections. An agent that can open files
could also read the file itself. Use an AI your company has approved for the diagrams you open.
