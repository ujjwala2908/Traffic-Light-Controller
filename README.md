Traffic Light Controller Using Logisim Evolution

Project Overview

This project implements a digital Traffic Light Controller using Logisim Evolution. The system uses sequential logic and combinational logic circuits to control the operation of traffic signals.

The controller generates three outputs: RED, YELLOW, and GREEN, with each signal remaining ON for 5 seconds according to the clock signal. The signals operate in a continuous sequence, simulating the basic working of a traffic light system.

Project Objective

To design and simulate a digital traffic light control system using fundamental digital electronics components, demonstrating the practical application of counters, flip-flops, and logic gates.

Components Used

* AND Gates
* OR Gates
* Counter
* D Flip-Flops
* Clock Signal
* Output Indicators (Red, Yellow, Green)

Working Principle

The traffic light controller operates using a combination of sequential and combinational logic.

1. Clock Signal: Provides the timing reference for the sequential circuit.
2. Counter: Counts clock pulses and helps control the timing of the traffic light sequence.
3. D Flip-Flops: Store the current state of the controller and enable sequential state transitions.
4. AND Gates: Perform logical operations required for the control logic.
5. OR Gates: Combine logical conditions to generate the required control signals.

Traffic Light Sequence

The controller operates through the following sequence:

signal                 duration
green                 5 seconds
yellow                5 seconds
red                   5 seconds

After the RED signal completes its duration, the sequence repeats continuously.

Circuit Diagram

The complete circuit was designed and implemented using Logisim Evolution.

Simulation

The circuit was simulated in Logisim Evolution to verify the sequential operation of the traffic signals and their clock-based timing.

Concepts Demonstrated

* Combinational Logic Design
* Sequential Logic Design
* D Flip-Flop Operation
* Counter-Based Timing
* Clock-Driven State Transitions
* Digital Circuit Simulation

Software Used

Logisim Evolution

How to Run the Project

1. Download the repository.
2. Install and open Logisim Evolution.
3. Open traffic_light_controller.circ.
4. Start the clock signal.
5. Observe the RED, YELLOW, and GREEN outputs as they change sequentially.

Author

Kendole Ujjwala
