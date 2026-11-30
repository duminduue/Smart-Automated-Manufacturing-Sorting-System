# Test Plan — Version 1

Tests will be executed after implementation. Status, observed behavior, evidence and notes must be recorded; no test is considered passed before it is run.

| ID | Test | Expected outcome | Status |
|---|---|---|---|
| T01 | Conveyor start | Conveyor runs when valid start conditions are met | Not tested |
| T02 | Normal stop | Conveyor stops normally | Not tested |
| T03 | Category A detection | Object is detected and classified correctly | Not tested |
| T04 | Category B detection | Object is detected and classified correctly | Not tested |
| T05 | Category C detection | Object is detected and classified correctly | Not tested |
| T06 | Sorting to A | Class A object reaches destination A | Not tested |
| T07 | Sorting to B | Class B object reaches destination B | Not tested |
| T08 | Sorting to C | Class C object reaches destination C | Not tested |
| T09 | Counters | Total and category counters increment correctly | Not tested |
| T10 | Manual mode | Selected manual controls operate as designed | Not tested |
| T11 | E-stop | Normal operation inhibited; safe simulated state reached | Not tested |
| T12 | E-stop release | Release alone does not cause automatic restart | Not tested |
| T13 | Reset/restart | Reset and deliberate restart restore operation when valid | Not tested |
| T14 | Sorting timeout/fault | Fault is detected and handled as designed, if supported | Not tested |
| T15 | Recovery | System can recover from a cleared fault using the intended sequence | Not tested |

## Validation Run
- Planned controlled sample: 30 objects
- Provisional success target: 100% correct sorting
- Actual results: To be recorded after testing
