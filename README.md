## Design and Implementation of a PI Controller for a Second-Order Plant

An analogue control-systems project focused on the design, simulation, and performance evaluation of a **Proportional–Integral (PI) controller** for a second-order plant. The project demonstrates closed-loop feedback control using operational-amplifier circuits and compares the response of proportional, integral, and combined PI control actions.

> **Academic project:** Process Control Laboratory Project  
> **Program:** B.Tech in Electronics and Instrumentation Engineering  
> **Institution:** Odisha University of Technology and Research (OUTR)

## Overview

A feedback controller adjusts a system input based on the error between a desired reference value and the measured output. This project implements a second-order plant and a PI controller using analogue electronic building blocks.

The controller combines:

\[
u(t) = K_p e(t) + K_i \int e(t)\,dt
\]

where:

- \(u(t)\) is the control or actuating signal.
- \(e(t)\) is the difference between the reference input and measured output.
- \(K_p\) is the proportional gain.
- \(K_i\) is the integral gain.

The proportional term responds to the instantaneous error, while the integral term accumulates error over time to reduce or eliminate steady-state offset.

## Objectives

- Design a closed-loop PI-control architecture for a second-order plant.
- Implement proportional and integral control actions using op-amp circuits.
- Generate an error signal by comparing the reference input with plant output.
- Simulate the controller architecture using Multisim and Tinkercad.
- Compare the transient and steady-state behaviour of P, I, and PI control responses.
- Understand the trade-offs between response speed, overshoot, stability, and steady-state error.

## System Architecture

```text
Reference input
      |
      v
Error comparator / differentiator
      |
      v
+-----------------------------+
| Proportional controller     |
| Integral controller         |
+-----------------------------+
      |
      v
Summing amplifier / gain stage
      |
      v
Second-order plant model
      |
      +---------------------> Feedback to error comparator
```

The reference signal is generated using a function generator, typically as a square-wave input. The output of the second-order plant is fed back to the error-computation stage, forming a closed-loop control system.

## Hardware and Simulation Components

| Component | Role in the System |
|---|---|
| Operational amplifiers (IC 741) | Implemented comparator, proportional, integral, gain, and plant-model circuit blocks |
| Resistors | Set amplifier gains and controller parameters |
| Capacitors | Implemented integral action and dynamic response in the plant model |
| Breadboard | Enabled circuit prototyping and interconnection |
| Function generator | Supplied the reference input signal |
| Oscilloscope | Observed controller and plant responses |
| Multisim | Circuit design and response simulation |
| Tinkercad | Circuit modelling and implementation visualization |

## Working Principle

1. A reference signal is applied to the closed-loop system.
2. The comparator calculates the error between the reference input and feedback output.
3. The proportional block generates an output proportional to the current error.
4. The integral block accumulates the error over time.
5. A summing amplifier combines proportional and integral control actions.
6. The resulting control signal drives the second-order plant model.
7. The plant output is fed back to continuously update the error signal.
8. Output waveforms are observed on an oscilloscope and evaluated through simulation.

## Control-Response Analysis

### Proportional Control

The proportional controller produces an output proportional to the instantaneous error:

\[
u_P(t) = K_p e(t)
\]

Key observations:

- Increases loop gain and improves response speed.
- Reduces the effect of moderate parameter variations.
- Cannot completely eliminate steady-state error.
- Excessively high gain can increase overshoot and reduce stability margins.

### Integral Control

The integral controller generates a control signal based on accumulated error:

\[
u_I(t) = K_i \int e(t)\,dt
\]

Key observations:

- Reduces or eliminates steady-state error.
- Responds more slowly than proportional action.
- Can introduce oscillations or instability when not tuned appropriately.
- Requires careful selection of integral gain or integral time.

### PI Control

The PI controller combines both control actions:

\[
u_{PI}(t) = K_p e(t) + K_i \int e(t)\,dt
\]

Key observations:

- Combines improved transient response from proportional action with steady-state correction from integral action.
- Provides better output regulation than a proportional-only controller.
- Reduces steady-state error while maintaining a practical implementation complexity.
- Requires tuning of both proportional gain and integral action for a stable response.

## Key Learning Outcomes

- Designed analogue control blocks using operational amplifiers, resistors, and capacitors.
- Applied closed-loop feedback principles to a second-order dynamic system.
- Analysed error signals, transient response, steady-state error, and stability behaviour.
- Compared P, I, and PI controller responses through circuit simulation.
- Used Multisim and Tinkercad for electronic-circuit design and validation.
- Connected theoretical control-system concepts with practical analogue implementation.

## Applications

PI controllers are commonly used in systems requiring reliable output regulation, including:

- Temperature control in heating, ventilation, and heat-exchanger systems.
- Liquid-level and liquid-flow control.
- Steam-pressure regulation.
- Motor-speed and position control.
- Process automation and industrial instrumentation.

## Limitations

- The project represents an analogue prototype and simulation-based implementation.
- Controller performance depends on component tolerances, plant modelling assumptions, and controller-gain selection.
- A PI controller may be insufficient where rapid disturbance rejection or complex dynamics require derivative, adaptive, or advanced control techniques.
- Results should be interpreted as academic control-system demonstrations rather than validated industrial designs.

## Tools and Technologies

- Analogue electronics
- Operational-amplifier circuit design
- Feedback control systems
- PI-controller design
- Second-order system modelling
- Multisim
- Tinkercad
- Function generator and oscilloscope analysis

## Contributors

- Anshuman Mishra
- Ananya Patra
- Anisha Anjum
- Anshuman Tripathy
- Aswinee Ku. Pratihari

## License

This repository is intended for academic and educational use.
