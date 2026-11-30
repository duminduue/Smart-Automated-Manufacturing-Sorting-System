# Smart Automated Manufacturing & Sorting System

A simulation-first industrial automation portfolio project focused on conveyor-based object detection, classification, automated sorting, PLC-style control, monitoring, fault handling and validation.

## Project Status
- [x] Repository initialized
- [x] Version 1 scope defined
- [ ] Simulation platform verified
- [ ] System design completed
- [ ] Control logic implemented
- [ ] Testing and validation completed

> This project is developed and validated progressively. Results will only be reported after actual testing.

## Version 1 Scope
- One simulated conveyor line
- Three object categories and three sorting destinations
- Sensor-based classification (height-based classification is provisional until simulation components are verified)
- PLC-style automated sorting logic
- Automatic and Manual operating modes
- Start, Stop, Emergency Stop, reset and fault-handling logic
- Total and category counters
- Simulation-based testing and documentation

## Planned Tools
- Factory I/O (subject to installation, trial/licensing and component verification)
- OpenPLC or another compatible PLC simulation/runtime, subject to compatibility checks
- QElectroTech for electrical/control diagrams
- Draw.io for system diagrams
- Excel for test logs
- SOLIDWORKS (optional) for mechanical CAD

## Documentation
- [Project Scope](docs/PROJECT_SCOPE.md)
- [Project Plan](docs/PROJECT_PLAN.md)
- [Test Plan](docs/TEST_PLAN.md)

## Project Structure
```
docs/
  PROJECT_SCOPE.md
  PROJECT_PLAN.md
  TEST_PLAN.md
design/
  diagrams/
  electrical/
  mechanical/
simulation/
plc/
testing/
media/
```

## Safety Disclaimer
Emergency Stop and safety behavior in this project are simulated educational demonstrations only. They are not certified safety functions and must not be used to control real industrial equipment.

## Future Improvements
Possible extensions may include vision-based classification, physical PLC integration, SCADA/HMI, real motor/VFD systems and additional production stations. These are outside Version 1.
