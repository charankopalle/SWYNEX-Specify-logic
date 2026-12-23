**SWYNEX VLSI Design Internship — Task 01: Specify Logic**  
- **Intern ID:** SWX-APP-2026-722A1  
- **Offer ID:** SWX-OFR-2026-B1A0C  
- **Project:** Digital Controller (Simulated Practice Case — Synthetic Data Only)  
**Folder Structure**  
- `original-inputs/` — Untouched source files (`practice-data.csv`, `data-dictionary.csv`, `validation-template.csv`).  
- `working-output/truth-table-and-assumptions.md` — Logic equation, clock/reset assumptions, complete 16-row truth table, and field documentation.  
- `working-output/validation-results.csv` — Executed validation cases (`T01` normal, `T02` missing input, `T03` constraint violation).  
- `evidence/validation_log.txt` — Terminal output proving all 16 rows + 2 synthetic edge cases were evaluated.  
**Tools & Workflow**  
1. Inspected `original-inputs/data-dictionary.csv` and `original-inputs/practice-data.csv` (16 synthetic records, 6 fields).  
2. Derived the Boolean specification `expected_output = (~reset) & enable & input_a & input_b` with positive-edge clocking and active-high synchronous reset.  
3. Ran a local Python 3 verification script (no external libraries or production systems) against all 16 original rows plus 2 clearly labeled synthetic edge cases (`SYN-01` missing field, `SYN-02` non-binary input `2`).  
4. Recorded observed outputs and status in `working-output/validation-results.csv` and captured the run log in `evidence/validation_log.txt`.  
**Limitations**  
- Data is synthetic and fictional; no real hardware or timing constraints (setup/hold delays, propagation delay) are modeled in Task 01.  
- RTL implementation (Verilog) and testbench simulation are scheduled for subsequent tasks.  
