# Hospital Queue Optimization

## Project Overview

This project investigates how mathematical modeling and stochastic simulation can improve resource allocation and reduce waiting times in hospital emergency departments.

Developed as part of my Master's degree in Applied Mathematics at Université Paris 1 Panthéon-Sorbonne (2025–2026).

## Objectives

- Model patient arrivals and service processes.
- Analyze waiting times and queue lengths.
- Compare analytical results with numerical simulations.
- Determine the minimum number of doctors required to meet a service quality target.
- Evaluate the impact of priority-based triage policies.

## Mathematical Methods

- Continuous-time Markov chains
- Poisson processes and exponential distributions
- M/M/1 and M/M/c queueing models
- Non-preemptive priority queues
- Little's Law
- Erlang-C formula
- Constrained resource optimization
- Sensitivity analysis

## Simulation Methodology

Discrete-event simulations were implemented in Python using SimPy.

A warm-up period was introduced to reduce initialization bias, and a fixed random seed was used to support reproducibility.

Simulation results were compared with theoretical benchmarks across several scenarios.

## Key Results

### Model Validation

Relative errors between theoretical and simulated mean waiting times remained below 10% across the reported test scenarios.

### Resource Optimization

Reference scenario:
- Arrival rate: 4 patients per hour
- Service rate: 3 patients per hour per doctor
- Maximum acceptable average waiting time: 6 minutes

| Number of doctors | Theoretical waiting time |
| --- | ---: |
| 2 | 16.00 min |
| 3 | 2.17 min |
| 4 | 0.39 min |

Three doctors represent the minimum staffing level satisfying the waiting time constraint in this modeled scenario.

### Priority-Based Triage

In one of the modeled scenarios, introducing non-preemptive priorities resulted in:

- 75% reduction in mean waiting time for urgent patients.
- 25% increase in mean waiting time for non-urgent patients.

These results illustrate the trade-off between service prioritization and waiting time distribution.

## Technologies

- Python
- NumPy
- SimPy
- Jupyter Notebook

## How to Run

Open `hospital_queue_simulation.ipynb` in Google Colab or Jupyter Notebook and execute the cells in order.

The simulations use synthetic arrivals and service times. No external dataset is required.

## Limitations and Future Work

- Constant patient arrival rates.
- Exponentially distributed service times.
- Simplified hospital resources and infinite queue capacity.
- No calibration using real hospital data.

Future extensions could include time-dependent arrival rates, more general service-time distributions, and dynamic staffing optimization.

## Author

Yasmine Oulebsir

Université Paris 1 Panthéon-Sorbonne

Applied Mathematics | Operations Research | Statistics
