# Power-up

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

## 3. Sequence

Copy the order from the datasheet for your part, and put the page number next to each step.

| Step | Command or pins | Wait afterwards | Page |
|---|---|---|---|
| | | | |

## 4. Mode registers

| Register | Bits | Setting | Value | Why |
|---|---|---|---|---|
| | | | | |

Which of these must match a number used somewhere else in the design?

## 5. States

```mermaid
stateDiagram-v2
    [*] --> FirstState
    FirstState --> NextState: condition
```

| State | What it means | Leaves when | Commands or outputs |
|---|---|---|---|
| | | | |

## 6. Questions to answer

- Who drives the command pins during power-up?
- How does the rest of the controller know it is finished?
- How will simulation avoid waiting the full power-up time?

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
