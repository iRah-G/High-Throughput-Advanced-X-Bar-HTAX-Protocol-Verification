HTAX Protocol Verification
Overview

This project implements a Universal Verification Methodology (UVM) based verification environment for the HyperTransport Advanced Crossbar (HTAX) Protocol. The objective is to functionally verify packet routing, transaction handling, and protocol correctness across multiple virtual channels using constrained-random verification techniques.

The verification environment is developed in SystemVerilog using UVM and simulated with Cadence Xcelium, while Cadence VManager is used for regression management and coverage analysis.

What is HTAX?

The HyperTransport Advanced Crossbar (HTAX) is a high-speed packet-based interconnect responsible for routing transactions between multiple masters and slaves inside a System-on-Chip (SoC). It enables concurrent communication through multiple Virtual Channels (VCs), improving bandwidth utilization and reducing contention.

Because multiple requests may arrive simultaneously from different sources, verifying the routing logic, arbitration, ordering, and protocol behavior is critical to ensure reliable communication.

Project Objectives
Verify correct packet routing across multiple virtual channels.
Validate protocol compliance under normal and corner-case scenarios.
Generate constrained-random traffic to maximize functional coverage.
Detect functional mismatches using scoreboards.
Collect functional coverage to evaluate verification completeness.
Build reusable UVM components for scalable verification.
Verification Environment

The project follows a layered UVM architecture.
Components
Driver – Converts sequence items into DUT interface transactions.
Sequencer – Generates constrained-random transaction sequences.
Monitor – Captures DUT activity and forwards transactions.
Scoreboard – Compares DUT outputs against expected behavior.
Coverage Collector – Measures functional coverage.
Test & Sequences – Generate directed and random verification scenarios.
Features
UVM-based reusable verification environment
Constrained-random stimulus generation
Functional coverage collection
Scoreboard-based functional checking
Multi Virtual Channel verification
Regression support using Cadence VManager
Simulation using Cadence Xcelium
Verification Scenarios

The verification environment includes tests for:

Single packet transactions
Multiple packet transactions
Concurrent Virtual Channel traffic
Back-to-back transactions
Randomized packet generation
Arbitration scenarios
Corner-case protocol behavior
Functional error detection
Functional Coverage

Coverage was collected to ensure that all important protocol scenarios were exercised, including:

Virtual Channel utilization
Packet types
Transaction ordering
Routing paths
Concurrent transactions
Corner-case traffic patterns

Functional Coverage Achieved: 98%

Tools Used
Language: SystemVerilog
Methodology: Universal Verification Methodology (UVM)
Simulator: Cadence Xcelium
Coverage & Regression: Cadence VManager
Version Control: Git
Project Highlights
Developed a reusable layered UVM verification environment.
Implemented drivers, sequencers, monitors, scoreboards, and functional coverage.
Verified HTAX protocol transactions across four virtual channels.
Applied constrained-random verification techniques to improve bug detection.
Achieved 98% functional coverage through comprehensive regression testing.
