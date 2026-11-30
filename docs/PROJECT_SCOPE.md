# Project Scope — Version 1

## 1. Project Title
Smart Automated Manufacturing & Sorting System

## 2. Overview
Design and simulate a small automated conveyor line that detects, classifies, sorts and counts objects using integrated mechanical, electrical, sensor and PLC-style control concepts.

## 3. Problem Statement
Manual sorting processes can be repetitive and inconsistent. This educational project demonstrates a compact automated sorting workflow and documents its design, logic and validation in a simulation environment.

## 4. Objectives
1. Design a simulated conveyor system.
2. Integrate suitable simulated sensors and sorting actuators.
3. Implement classification and sorting logic.
4. Provide Manual and Automatic operating modes.
5. Monitor and count total and category-sorted objects.
6. Implement simulated Emergency Stop, fault handling and recovery.
7. Validate the system through repeatable tests and document actual results.

## 5. Version 1 System
- One conveyor line
- Three object categories
- Three sorting destinations/bins
- Provisional height-based classification (short, medium, tall); confirm simulation sensor capabilities before finalizing
- Simulated actuators/diverters
- PLC-style logic
- Manual and Automatic modes
- Start/Stop, E-stop, reset and fault handling
- Counters and basic monitoring

## 6. Operating Modes
### Automatic
The system detects and classifies an object, then routes it to its assigned destination using programmed control logic.

### Manual
The operator can control selected simulated components for setup and troubleshooting. Manual control must not bypass the project's simulated E-stop or safety interlocks.

## 7. Safety and Fault Behavior
- Simulated Emergency Stop inhibits normal operation.
- Conveyor is commanded to stop and sorting actuators move to their defined safe state where supported.
- Releasing E-stop alone must not restart the system.
- A reset and deliberate restart sequence is required.
- Potential faults include sorting timeout, missing expected detection (if supported), invalid state and E-stop.
- This is simulated safety behavior only—not a certified industrial safety system.

## 8. Validation Target
A provisional target is 100% correct classification and sorting in a controlled test of 30 objects. This is a target, not a reported result. Test outcomes and any failures will be recorded honestly.

## 9. Out of Scope
- AI/computer vision
- Real PLC hardware
- Three-phase motors or physical VFDs
- Physical pneumatic hardware
- SCADA/cloud integration
- Robotic arms
- Multiple conveyor lines or full factory integration

## 10. Completion Criteria
- Simulation scene is assembled and operational.
- Three classes and destination mapping are implemented.
- Automatic and Manual modes are demonstrated.
- Counting and monitoring are demonstrated.
- E-stop, reset, fault and recovery behavior are tested.
- Test evidence, diagrams and project documentation are saved.
- Actual results and known limitations are recorded.

## 11. Future Improvements
Vision-based classification, hardware PLC, SCADA/HMI, real motors/VFDs, pneumatic hardware and expanded line architecture.
