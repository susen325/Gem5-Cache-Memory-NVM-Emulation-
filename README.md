# gem5 Architecture Simulator: L2 Cache Profiling & STT-MRAM Emulation

## Overview
This project involves modifying the core C++ memory structures and Python configuration scripts of the **gem5 architectural simulator**. The objective was to perform cycle-accurate performance tracking of the L2 Cache during a specific execution window and to emulate the asymmetric latency of next-generation Non-Volatile Memory (STT-MRAM) using standard SPEC CPU 2017 workloads.

## Core Technologies
* **Languages:** C++, Python, Bash
* **Tools:** gem5 Simulator, Git, Linux
* **Concepts:** Computer Architecture, Memory Hierarchy, Cache Profiling, Non-Volatile Memory (NVM), Asymmetric Latency
* **Workloads:** SPEC CPU 2017 (`523.xalancbmk_r` and `507.cactuBSSN_r`)

## Key Modifications

### 1. Time-Gated Cache Profiling (C++)
To track cache behavior without the noise of program initialization, I modified the simulator's Ruby memory system:
* **Target Files:** `CacheMemory.cc` and `CacheMemory.hh`
* **Implementation:** Injected custom C++ logic to track L2 cache hits and misses exclusively within a predefined cycle window (4.25 Billion to 4.75 Billion ticks).
* **Workaround Engineering:** Bypassed gem5's default process destruction sequence by engineering dynamic, time-triggered print statements to extract data during active simulation.

### 2. STT-MRAM Asymmetric Emulation (Python)
To evaluate the system-level impact of NVM, I extended the simulator's hardware configuration framework:
* **Target File:** `DRAMInterface.py`
* **Implementation:** Utilized Object-Oriented inheritance to create a custom `NVM_STT_MRAM` class based on standard DDR3/LPDDR2 architecture. 
* **Latency Scaling:** Emulated the physical constraints of magnetic Spin-Transfer Torque by scaling read latencies by 2x (`tRCD`, `tCL`) and write latencies by 5x (`tWR`, `tRTP`).

## Simulation Results

**Part A: L2 Cache Analysis**
* Captured a heavily bottlenecked L2 Cache miss rate of **55.88%** during the designated Observation Window (2,693 total accesses). 

**Part B: NVM Performance Evaluation**
* Executed 10 million instructions of the `cactusBSSN` physics workload after a 1 million instruction fast-forward.
* Proved the system-level bottleneck of NVM asymmetric write latency, observing an **806,823 cycle execution penalty** (~43.3M total cycles) compared to the base LPDDR2 memory configuration.
