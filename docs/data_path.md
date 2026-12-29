# Data path

**Status:** draft
**RTL:** `rtl/[file]`
**Tests:** `tb/[file]`

## 1. Its one job

[One sentence. If you need "and" twice, consider splitting the block.]

**Not its job:**

## 2. Ports

| Signal | Width | Direction | Connects to | Meaning |
|---|---|---|---|---|
| | | | | |

For each valid/ready pair, on which clock edge does the transfer count as done?

## 3. Write path

[Diagram: from the request to the DQ pins.]

- When does the first piece of data go out, counted from the WRITE command?
- Where does the data wait until then?

## 4. Read path

[Diagram: from the DQ pins to the response.]

- When does the first piece of data arrive, counted from the READ command?
- How is returning data matched to its request?

## 5. DQ and DQS

| | Who drives it | Lined up with |
|---|---|---|
| DQS during a write | | |
| DQS during a read | | |

- When must the controller stop driving DQ?
- How long does the bus need between a read and a write?

## 6. Simulation and real hardware

| Problem | In simulation | On the FPGA |
|---|---|---|
| Two transfers per clock | | |
| Capturing read data | | |
| Signal voltage and termination | | |

Will you write this part for the FPGA yourself, or use the vendor's? Why?

## Rules it must never break

Write each one so a test could check it. These go into [test_plan.md](test_plan.md).

| # | Rule | Test |
|---|---|---|
| 1 | | |

## Decisions

| Date | Decision | Other option | Why |
|---|---|---|---|
| | | | |

## Open questions

- [ ]
