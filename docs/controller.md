# DDR3 controller

**Status:** draft

## 1. Purpose

[Two sentences: what goes in, what comes out, and what it hides from the rest of the system.]

## 2. Scope

| Feature | First version | Later | Never |
|---|---|---|---|
| | | | |

Decide at least: burst lengths, writing only some bytes, power-saving modes, auto-precharge, reordering requests.

## 3. Memory part

| Property | Value | Datasheet page |
|---|---|---|
| Part number | | |
| Capacity | | |
| Banks | | |
| Row bits | | |
| Column bits | | |
| Data width | | |

Check: banks x rows x columns x width = capacity? [show the math]

## 4. Timing

Take every number from the datasheet for your part and speed grade.

| Symbol | What it protects, in your words | From command | To command | Same bank or any bank? | ns | Clocks | Page | Block that enforces it |
|---|---|---|---|---|---|---|---|---|
| tRCD | | | | | | | | |
| tRP | | | | | | | | |
| tRAS | | | | | | | | |
| tRC | | | | | | | | |
| tRRD | | | | | | | | |
| tFAW | | | | | | | | |
| tCCD | | | | | | | | |
| tRTP | | | | | | | | |
| tWR | | | | | | | | |
| tWTR | | | | | | | | |
| tRFC | | | | | | | | |
| tREFI | | | | | | | | |
| CL | | | | | | | | |
| CWL (write latency) | | | | | | | | |

A rule with no block in the last column is a rule nobody enforces.

## 5. Commands used

| Command | CS# | RAS# | CAS# | WE# | Bank pins | Address pins | A10 |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## 6. Interfaces

**To the system:** see [system.md](system.md), section 4.

**To the memory:**

| Signal | Width | Direction | Notes |
|---|---|---|---|
| | | | |

## 7. Blocks

[Diagram of the blocks inside the controller and the signals between them.]

| Block | Its one job | Document |
|---|---|---|
| Bank FSM | | [bank_fsm.md](bank_fsm.md) |
| Command generator | | [cmd_gen.md](cmd_gen.md) |
| Refresh | | [refresh.md](refresh.md) |
| Power-up | | [init.md](init.md) |
| Data path | | [data_path.md](data_path.md) |

## 8. Follow one request

Write what happens, step by step and block by block:

1. A read when the bank has no row open:
2. A read when the right row is already open:
3. A read when the wrong row is open:
4. A write:
5. A request that arrives when a refresh is due:

## 9. Expected speed

| Case | Clocks, worked out by hand | Clocks, measured |
|---|---|---|
| Read, no row open | | |
| Read, right row open | | |
| Read, wrong row open | | |

## 10. Open questions

- [ ]
