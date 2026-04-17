

# Rocket Model Predictive Control (MPC)

This project focuses on the design and implementation of various Model Predictive Control (MPC) strategies to stabilize and navigate a vertical takeoff and landing (VTOL) rocket[cite: 1, 153]. [cite_start]The system is controlled through multiple phases, starting from basic decentralized linear controllers to advanced Robust Tube and Nonlinear MPC architectures[cite: 10, 98, 136].

## Project Overview
The primary goal was to guide a rocket to target coordinates while respecting strict actuator and state constraints, such as gimbal angles, thrust limits, and tilt angles.

## Results
* **Stabilization**: Successfully corrected large initial errors (e.g., 30° roll) and stabilized the rocket within required settling times of less than 4 seconds in the NMPC phase.
* **Robustness**: The Robust Tube MPC maintained a safe trajectory even under "extreme" noise profiles, ensuring the rocket never violated the ground constraint.
* **Efficiency**: NMPC provided smoother trajectories compared to linear controllers by anticipating the dynamic coupling between different axes.
