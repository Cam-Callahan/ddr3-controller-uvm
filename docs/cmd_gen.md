# Command generator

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

## 3. Choosing a command

- Who can ask for the command bus?
- In what order are they picked, and why is that fair?
- How does the winner find out it won? How do the others find out they did not?
- What goes on the pins when nobody asks?

Worked example: all four banks ask in the same cycle.

| Cycle | Asking | Winner | On the pins |
|---|---|---|---|
| | | | |

## 4. Rules between banks

A bank FSM only sees its own bank. Which rules from [controller.md](controller.md), section 4, involve more than one bank, and how are they enforced?

| Rule | How |
|---|---|
| | |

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
