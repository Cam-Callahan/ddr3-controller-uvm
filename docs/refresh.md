# Refresh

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

## 4. Questions to answer

- How often must refresh happen, and what does the datasheet allow if one is late?
- What has to be true of every bank before the command goes out?
- How much warning do the banks need? Show the worst case.
- What is blocked during the refresh, and for how long?
- What if requests never stop coming?

## 5. Worst case

| Step | Clocks |
|---|---|
| | |
| Total | |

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
