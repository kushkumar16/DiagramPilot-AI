# What can I ask?

Open a diagram, press `Ctrl+Alt+U` (`Cmd+Alt+U` on macOS) and say what should change, in your own words. In Copilot
Chat, type `@diagrampilot` first. You see before and after pictures, and nothing is saved until you click **Apply**.

The requests below are examples to copy. Put in the names from your own diagram.

## Asking well
| Do this | For example |
|---|---|
| Use the name that is drawn | "the Cmd fetch block", not "the fetch block" when there are two |
| Say where it goes | between A and B · after step 4 · next to the doorbell registers · inside the back end |
| Put exact text in quotes | rename the controller block to 'NVMe controller (Gen5)' |
| Say what triggers a transition | go to FAULT if the PLL doesn't lock |

- Give the reason if it helps: "the parser does the lookup itself now".
- If DiagramPilot asks a question, more than one thing fits your request, or something is missing. Answer it and it carries on.
- Not sure what a block is called? **DiagramPilot: Show What the AI Understands** lists the names.
- Not what you meant? Click **Refine…** in the preview and reword the request, or **Undo** after applying.

## Click, then say what changes
Open the diagram in **DiagramPilot: Open Diagram Viewer** and click the block, arrow, state or message you mean. Then
type the change and press Enter. "This", "it" and "here" mean what you clicked, so DiagramPilot doesn't need to ask
which one.

- *Rename this to 'Fetch unit'* (one of two fetch blocks clicked)
- *Rename this link to 'DMA data'* (one of two data links clicked)
- *Add a V1P2_EN state on this transition* (an arrow clicked)

To pick several, **Shift+click** them, or drag a box round them. Only what you picked changes.

- *Make these yellow* (two blocks picked)
- *Draw a box around these, titled 'Completion path'*
- *Wrap these in a loop with the guard [more CQ entries]* (two messages picked)

## Command flows
| To | Type |
|---|---|
| Add a step | For reads, DMA the data to host memory (PRP) before posting the completion |
| Change a step | We are moving from MSI-X to pin-based INTx interrupts |
| Remove a step | Drop the CQ head doorbell write at the end of the flow |
| Change the arrow type | Transport Connect is an asynchronous message |
| Repeat some steps | Authentication can take several rounds: wrap the initial and final authentication exchanges in a loop |

*"For reads, DMA the data to host memory (PRP) before posting the completion"*

![An NVMe read flow before and after: step 4a, DMA read data to host, is added](images/command-flow.svg)

## Block diagrams
| To | Type |
|---|---|
| Add a block on a link | Add an LDPC decoder between the NAND interface and the buffer manager |
| Add a block in a region | Add an MSI-X table block to the front end, next to the doorbell registers |
| Move a block | Move the buffer manager into the back end |
| Move a block out | The LDPC engine is a separate chip now: move it out of the SoC |
| Rename a bus | Relabel the Data RD/WR bus as 'Data RD/WR (TLP, 512b)' |
| Make an arrow two-way | DRAM is read as well as written: make the DDR4 arrow two-way |
| Remove a block | Remove the doorbell registers block |
| Group blocks | Draw a box around Cmd-Completion and Interrupt gen, titled 'Completion path' |

*"Add an LDPC decoder between the NAND interface and the buffer manager"*

![An SSD controller before and after: an LDPC decoder sits between the buffer manager and the NAND interface](images/block-diagram.svg)

## State machines
| To | Type |
|---|---|
| Add a state | Bring up the 1.2 V DDR VDDQ rail after the core rail and before releasing reset |
| Add a transition | If the PLL doesn't lock after reset release, go to FAULT |
| Change a guard | ECN: read retry is capped at 8 levels. Change the guards on the retry and give-up transitions out of LDPC Decode from max to 8 |
| Rename a state | Rename V0P9_EN to VCORE_EN |
| Merge two states | Data transfer and decode are one step now: remove the Data Out state and go from Array Read straight to LDPC Decode |

*"Bring up the 1.2 V DDR VDDQ rail after the core rail and before releasing reset"*

![A power sequencer before and after: the state V1P2_DDR_EN is added after V0P9_EN](images/state-machine.svg)

## Titles, remarks and notes
Words with no box round them (the page's title, a remark) and notes can be changed, added and removed.

| To | Type |
|---|---|
| Change the title | Change the title to 'NVMe controller (Gen5): blocks and command flow' |
| Update a remark | The TCG path is in ECN-015 now, not ECN-012 |
| Remove a remark | Remove the remark about the TCG path |
| Add a title | Add the title 'SSD controller: read path' |
| Add a note to a block | Add a note next to the DRAM: 'LPDDR5 in the next revision' |
| Add a remark to a state | Add a remark next to FAULT: 'Cleared only by fault_clear' |
| Add a note to a command flow | Add a note over the NVMe controller after step 4: 'PRP list read here when the transfer spans more than two pages' |

A new remark or note goes beside its block, in the same region, where nothing else is. If there is no room there,
DiagramPilot says so: name another block or side.

## Dividers and brackets
A divider separates two rows of blocks, or two phases of a command flow. A bracket groups blocks on one side, with a
label. Neither is a link.

| To | Type |
|---|---|
| Divide two rows | Draw a dividing line between the buffer manager and the DRAM, labelled 'On-chip / off-chip' |
| Divide inside a region | Add a divider between Host driver and PCIe root port, labelled 'Host / device' |
| Group blocks | Put a bracket under the DMA engine, PRP/SGL fetch and Data buffer, labelled 'Data path' |
| Group states | Bracket V3P3_EN, V1P8_EN and V0P9_EN on the left as 'Rail bring-up' |
| Mark a phase in a command flow | Add a divider after step 2 labelled 'Command fetch' |

A divider that would cut through a block, or a bracket that would take in a block you didn't name, is refused with
the reason. For a plain line joining two blocks, ask for a line with no arrowheads.

## Colours, text and shapes
These work on flow, block and state diagrams.

| To | Type |
|---|---|
| Highlight a block | The DMA engine is what this review is about: make its name bold and colour the block yellow |
| Make text bigger | Increase the font size everywhere so this can be read on a projector |
| Add a styled block | Add a green box with rounded corners called 'Read cache' to the left of the buffer manager |
| Change a shape | Draw the DRAM as a cylinder |

*"Add a green box with rounded corners called 'Read cache' to the left of the buffer manager"*

![An SSD controller before and after: a green Read cache box is added beside the buffer manager](images/looks.svg)

## Rename a name everywhere
When the spec changes a term, run **DiagramPilot: Rename a Name in All Diagrams…** (or right-click a folder). Give the
name as it is drawn and the new one: DiagramPilot lists the diagrams that draw it, you choose, and **Undo All** puts
every one back. It uses no AI. Only a shape, lifeline or class whose whole name is that term changes, so a longer name
containing it and arrow labels stay as they are; a page where it would be unclear (two shapes with that name, or the
new name already there) is skipped and said. On the command line: `uml_ai.py rename folder "Cmd fetch" "Command fetch"`
lists the pages, and `--apply` writes them (use git to undo).
## Check a diagram
Run **DiagramPilot: Check Diagram for Problems** (or **Check** in the browser page) to see what a reader would find
wrong: a state nothing leaves, a step nothing leads to, a decision with one way out or an arrow with no answer on it,
a shape joined to nothing. The check itself uses no AI and sends nothing anywhere. A *problem* is nearly always a mistake; a *note*
is worth a look and is often intended. To fix a problem, click **Fix First Problem** in VS Code (in the browser page the
request box is filled in for you): the problem goes to your AI as a request, with the usual preview and Undo, and the
AI asks when it cannot tell how it should be fixed. That step does use your AI. On the command line: `uml_ai.py check order.drawio` (`--strict` exits with
status 1 on a problem, for CI). Class diagrams have no checks yet.

## One change notice, several diagrams
Run **DiagramPilot: Apply a Change Notice to Diagrams…** and pick the notice (an ECN, say) as a text file, or select its
text first. DiagramPilot lists the diagrams in the folder that draw something the notice names; choose which to change.
Each one gets its own before/after preview: **Apply**, or close it to skip. The notice's text goes to the AI, so use only
text your AI service is approved for, up to 20,000 characters. A diagram the notice names in other words is not listed.

## New diagrams
**From RTL or C code:** right-click a SystemVerilog, Verilog, VHDL or C/C++ file and choose **Draw State Machine from
Code**. It draws the states and transitions of the `case (state)` or `switch (state)` block, with the `if` condition on
each arrow. No AI is used and nothing is sent anywhere. Check the initial state: it is taken from the list of states,
not from the reset logic. On the command line: `uml_ai.py new fsm.drawio --code power_seq.sv`.

**From a spec or notes:** select the text in the editor, right-click and choose **Draw Diagram from Selection with AI**
(paste from a PDF into a new file first). The selected text is sent to the AI as written, up to 20,000 characters, so
use only text your AI service is approved for. On the command line: `uml_ai.py new flush.drawio --from flush.md`.

Run **DiagramPilot: New Diagram with AI…**, or type `@diagrampilot /new` in Copilot Chat. Name the steps and say what
happens when something fails.

| To draw | Type |
|---|---|
| A flow | Flow for bringing up an NVMe controller: disable it and wait for CSTS.RDY to clear, set up the admin queue registers, set CC.EN and wait for CSTS.RDY, identify the controller, then create the I/O queues. Fail if either wait times out |
| A state machine | State machine for SSD power states: PS0 is active, PS3 is idle and PS4 is deep sleep. The drive drops to PS3 and then PS4 on idle timeouts, and any doorbell write brings it back to PS0 |
| A sequence diagram | Sequence diagram of an NVMe read: the host rings the SQ tail doorbell, the controller fetches the command, reads the page from NAND, DMAs the data to the host, posts the CQ entry and raises MSI-X. |
| A block diagram | Block diagram of an SSD controller. The host connects over PCIe to the NVMe front end. Inside the controller there is the FTL CPU, a buffer manager, an LDPC engine and the NAND interface. DRAM hangs off the buffer manager and the NAND flash off the NAND interface |

*The SSD power states request draws:*

![A new state machine: PS0 active, PS3 idle and PS4 deep sleep, with idle timeouts and doorbell writes](images/new-diagram.svg)

*The NVMe read request draws a sequence diagram:*

![A new sequence diagram: the host, controller and NAND exchanging the doorbell, command fetch, page read, DMA, CQ entry and MSI-X](images/new-sequence.svg)

Name who takes part and what each one sends, in order. For a sequence diagram, say "sequence diagram" in the request.
Class diagrams can be changed, but not drawn from a blank page.
