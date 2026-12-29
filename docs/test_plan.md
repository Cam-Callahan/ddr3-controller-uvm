# Test plan

Write the row before the test. "Pass" means you ran it, not that you expect it to work.

## Tests

| # | Rule being proved | From document | How the test forces it | How it is checked automatically | Test name | Last result and date |
|---|---|---|---|---|---|---|
| 1 | | | | | | |

## Cases that are easy to miss

For each block, ask:

- What if two things happen in the same cycle?
- What if the other side is not ready?
- What if it happens right before a refresh? Right after?
- What if inputs change the cycle after they are accepted?
- What is the shortest legal gap? The longest wait?

## Does the test work?

A test that has never failed proves little. For each one, break the RTL on purpose and note that the test caught it.

| Test | What I broke | Caught? |
|---|---|---|
| | | |

## Later: UVM and coverage

[Fill in when the controller's interface is settled.]
