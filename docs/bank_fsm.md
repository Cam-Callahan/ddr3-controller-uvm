# Bank FSM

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

## 3. States

```mermaid
stateDiagram-v2
    [*] --> FirstState
    FirstState --> NextState: condition
```

| State | What it means | Leaves when | Commands or outputs |
|---|---|---|---|
| | | | |

## 4. What it remembers

| Register | Why it is needed | Set when | Cleared when |
|---|---|---|---|
| | | | |

## 5. Timing it enforces

| Rule | Starts counting when | Done when | What it blocks |
|---|---|---|---|
| | | | |

## 6. Questions to answer

- What does it do with a request to the open row? To a different row?
- What happens if its command is not picked this cycle? Next cycle? For ten cycles?
- What can the requester change on its inputs, and when?
- What does it do when a refresh is coming, in each state?

## 7. Timing diagrams

[WaveDrom images in docs/images: open and read, row hit, row miss.]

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
