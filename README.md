# 🏥 Hospital Emergency Room Scheduling System

**Case Study 10 - Operating Systems (BTech CSE 24-28, Semester III)**  
**ITM Skills University**

## 📖 Overview

This project simulates patient scheduling in a hospital emergency room (ER) environment using CPU scheduling algorithms. It demonstrates how different scheduling strategies affect both emergency handling efficiency and fairness in patient treatment.

### Key Features

- **Three Scheduling Algorithms:**
  - Priority Scheduling (Preemptive) - Critical patients can interrupt ongoing consultations
  - Priority Scheduling (Non-Preemptive) - Consultations cannot be interrupted once started
  - First Come First Serve (FCFS) - Strict arrival order for fairness comparison

- **Patient Severity Levels:**
  - 0 = Critical (Life-threatening, highest priority)
  - 1 = Serious (Urgent but stable)
  - 2 = Normal (Non-urgent)

- **Performance Analysis:**
  - Waiting time, turnaround time, and response time metrics
  - Severity-level comparison
  - Algorithm comparison: Fairness vs Emergency Handling
  - Memory management tracking

## 🗂️ Project Structure

```
Hospital_Emergency_Room_Scheduling/
├── include/
│   ├── patient.h          # Patient data structures and severity levels
│   └── scheduler.h        # Scheduling algorithm declarations
├── src/
│   ├── main.c             # Main program
│   ├── patient_utils.c    # Utility functions and data generation
│   ├── priority_preemptive.c      # Preemptive priority scheduling
│   ├── priority_nonpreemptive.c   # Non-preemptive priority scheduling
│   ├── fcfs.c             # First Come First Serve scheduling
│   └── performance.c      # Performance analysis and reporting
├── Makefile               # Build automation
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites

- GCC compiler (or any C99-compatible compiler)
- Make utility
- macOS, Linux, or Unix-like environment

### Compilation

To compile the project, run:

```bash
make
```

This will create an executable named `hospital_scheduler`.

### Running the Simulation

To run the simulation:

```bash
make run
```

Or run the executable directly:

```bash
./hospital_scheduler
```

### Cleaning Build Files

To remove build artifacts:

```bash
make clean
```

To rebuild from scratch:

```bash
make rebuild
```

## 📊 Output

The program generates:

1. **Initial Patient Queue** - Shows all patients with arrival times, consultation times, and severity levels
2. **Scheduling Process** - Real-time console output showing when patients start and complete consultations
3. **Performance Summary** - Detailed metrics for each algorithm:
   - Waiting time
   - Turnaround time (TAT)
   - Response time
4. **Severity Level Analysis** - Performance breakdown by patient severity
5. **Gantt Charts** - Visual representation of patient scheduling
6. **Algorithm Comparison** - Comprehensive analysis of fairness vs emergency handling
7. **Memory Statistics** - Memory management tracking

## 🧪 Sample Output

```
=== Priority Scheduling (Preemptive) ===
Critical patients can interrupt ongoing consultations.

Time   5: Patient P1 (John Smith, Critical) completed
Time  15: Patient P2 (Emma Johnson, Serious) completed
...

=== Performance Summary ===
Average Waiting Time:     8.45 minutes
Average Turnaround Time:  23.67 minutes
...

📊 Critical Patient Analysis:
  • Preemptive Priority:     2.50 min avg wait
  • Non-Preemptive Priority: 5.75 min avg wait
  • FCFS:                    12.33 min avg wait
```

## 📝 Algorithm Details

### 1. Priority Scheduling (Preemptive)

- **Strategy:** Higher severity patients interrupt current consultations
- **Best For:** Life-threatening emergencies requiring immediate attention
- **Trade-off:** More context switching, potential starvation of low-priority patients

### 2. Priority Scheduling (Non-Preemptive)

- **Strategy:** Once consultation begins, it cannot be interrupted
- **Best For:** Balance between emergency handling and operational simplicity
- **Trade-off:** Critical patients may wait if another patient is being treated

### 3. First Come First Serve (FCFS)

- **Strategy:** Patients treated strictly in arrival order
- **Best For:** Fairness comparison baseline
- **Trade-off:** Critical patients may experience dangerous delays

## 🎯 Key Insights

### Emergency Handling
- Priority algorithms ensure critical patients receive faster treatment
- Preemptive scheduling provides the quickest response for emergencies

### Fairness Analysis
- FCFS is most fair but may dangerously delay critical patients
- Priority scheduling balances urgency with reasonable fairness

### Recommendation
**Priority Scheduling (Preemptive)** is recommended for Emergency Rooms:
- ✓ Saves lives by prioritizing critical cases
- ✓ Reasonable waiting times for non-critical cases
- ✓ Best balance of emergency handling and fairness

## 🧩 Memory Management

The project implements basic memory management tracking:
- Monitors total memory allocated
- Counts allocation operations
- Reports memory usage statistics

## 👨‍💻 Implementation Details

- **Language:** C (C99 standard)
- **Data Structures:** Struct-based patient records
- **Algorithms:** Standard CPU scheduling algorithms adapted for healthcare
- **Build System:** GNU Make

## 📚 Academic Context

This project is part of the Operating Systems course (Case Study 10) for BTech CSE 24-28, Semester III at ITM Skills University. It demonstrates:

- Understanding of CPU scheduling algorithms
- Practical application to real-world scenarios
- Performance analysis and comparison
- Memory management concepts

## 🔧 Customization

To modify the simulation:

- **Change number of patients:** Edit `NUM_PATIENTS` in `src/main.c`
- **Adjust severity distribution:** Modify probability in `patient_utils.c`
- **Add new algorithms:** Create new source file and add to Makefile

## 📄 License

This is an academic project for educational purposes.

## 👤 Author

Created for ITM Skills University - Operating Systems Course

---

**Note:** This simulation uses random patient data generation. Run multiple times to observe different scenarios and scheduling outcomes.
# Hospital_Emergency_Room_Scheduling
