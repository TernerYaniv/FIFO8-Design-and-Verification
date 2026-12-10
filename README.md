# FIFO8 — RTL Design & Verification

This repository documents a synchronous FIFO design in Verilog, focusing on hierarchical structural implementation and modular verification methodologies. Imported from the original [Self-verilog-projects repository](https://github.com/EyalSchiff/Self-verilog-projects); original commit history is preserved.

---

## Smart FIFO8 (64-bit x 8-entry)
A high-performance synchronous FIFO memory system. This project demonstrates the design and validation of a complex storage element by cross-verifying a gate-level structural model against a behavioral golden reference.

### Interface Signals:
* **Inputs:** `clk`, `neg_reset` (Active Low), `wr_en`, `re_en`, `data_in [63:0]`.
* **Outputs:** `data_out [63:0]`, `full` flag, `empty` flag.

### Architectural Breakdown:
* **Structural Hierarchy:** * **Memory Fabric:** 8x64-bit register bank (`reg64b_en`).
    * **Addressing Logic:** 3-to-8 Decoder (`decoder3to8`) for write steering.
    * **Data Retrieval:** 64-bit 8-to-1 Multiplexer (`mux8to3_64b`).
    * **Pointer Management:** Dual 4-bit **Synchronous Counters** handling wrap-around logic.
* **Equivalence Verification:** A real-time **Scoreboard** monitors both models every clock cycle, ensuring 100% bit-accurate equivalence in data and flags.

### Robust Verification & Edge-Case Coverage:
The system was validated using an optimized, high-stress testbench designed to cover the entire operational space through four critical scenarios:

1. **Underflow Protection:** Verified by challenging the `empty` state with simultaneous Read/Write (Ping-Pong) operations. The test confirmed that the system blocks invalid reads and prevents garbage data propagation.
2. **Overfill Protection (The 9th Write):** Attempted 9 consecutive writes into the 8-entry FIFO. Verified that the internal pointers remained locked and the 9th entry was ignored, preserving data integrity.
3. **Full-State Throughput:** Executed multiple simultaneous Read/Write cycles while the FIFO was at maximum capacity (`full=1`). This confirmed the system's ability to maintain peak throughput without dropping flags or corrupting pointers.
4. **Reset Recovery:** Applied an asynchronous reset during active high-load operations, verifying immediate synchronization and correct data retrieval from the first address post-reset.

![FIFO8 Verification Waveform](./FIFO8/fifo8_structural/fifo8_struct_waveform.png)

---

## Technical Summary
* **Language:** Verilog (IEEE 1364-2005)
* **Environment:** Cadence Xcelium Design Suite
* **Verification:** Logical Equivalence Checking (LEC) & Scenario-Based Stress Testing.
* **Analysis:** Cycle-accurate waveform debugging via SimVision.
