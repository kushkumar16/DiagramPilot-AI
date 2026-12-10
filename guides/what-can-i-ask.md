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

## New diagrams
Run **DiagramPilot: New Diagram with AI…**, or type `@diagrampilot /new` in Copilot Chat. Name the steps and say what
happens when something fails.

| To draw | Type |
|---|---|
| A flow | Flow for bringing up an NVMe controller: disable it and wait for CSTS.RDY to clear, set up the admin queue registers, set CC.EN and wait for CSTS.RDY, identify the controller, then create the I/O queues. Fail if either wait times out |
| A state machine | State machine for SSD power states: PS0 is active, PS3 is idle and PS4 is deep sleep. The drive drops to PS3 and then PS4 on idle timeouts, and any doorbell write brings it back to PS0 |
| A block diagram | Block diagram of an SSD controller. The host connects over PCIe to the NVMe front end. Inside the controller there is the FTL CPU, a buffer manager, an LDPC engine and the NAND interface. DRAM hangs off the buffer manager and the NAND flash off the NAND interface |

*The SSD power states request draws:*

![A new state machine: PS0 active, PS3 idle and PS4 deep sleep, with idle timeouts and doorbell writes](images/new-diagram.svg)

Sequence and class diagrams can be changed, but not drawn from a blank page.
