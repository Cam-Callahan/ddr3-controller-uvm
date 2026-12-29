# [Project name]

[One sentence: what this is.]

[Two or three sentences: what makes it interesting, and what it runs on.]

## Status

Only list a part as working if a test in this repo proves it.

| Part | State (planned / in progress / working) | Proof |
|---|---|---|
| DDR3 controller | | |
| RISC-V CPU | | |
| Matrix accelerator | | |
| Running on an FPGA with real DDR3 (stretch goal) | | |

## How it fits together

[Block diagram. Copy it from docs/system.md when that is settled.]

## Run the tests

Tools: [names and versions]

```
[the exact commands, tested from a fresh clone]
```

## Documentation

- [System](docs/system.md): how the parts connect
- [DDR3 controller](docs/controller.md), and its blocks: [bank FSM](docs/bank_fsm.md), [command generator](docs/cmd_gen.md), [refresh](docs/refresh.md), [power-up](docs/init.md), [data path](docs/data_path.md)
- [CPU](docs/cpu.md)
- [Accelerator](docs/accelerator.md)
- [Test plan](docs/test_plan.md)
- [Design log](docs/design_log.md)

## References

- [Datasheet: exact part number and revision]
- [Standards and books actually used]
