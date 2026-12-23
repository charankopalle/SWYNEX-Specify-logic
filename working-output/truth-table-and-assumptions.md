**Task 01: Digital Controller — Logic Specification & Truth Table**  
**1. Logic Function**  
The simulated digital controller evaluates as a **2-input AND gate** gated by an active-high **enable** signal and overridden by an active-high **reset** signal:  
`expected_output = (~reset) & enable & input_a & input_b`  
- When `reset = 1`: output is forced to `0` (highest priority).  
- When `reset = 0` and `enable = 0`: output is held at `0`.  
- When `reset = 0` and `enable = 1`: output is `input_a AND input_b` (only `1` when both inputs are `1`).  
**2. Clock & Reset Assumptions**  
- **Clocking:** Synchronous single-clock domain, positive-edge triggered (`posedge clk`). Outputs are registered on the rising clock edge.  
- **Reset Type:** Active-high synchronous reset (`reset = 1` clears `expected_output` to `0` on the next rising clock edge; takes priority over `enable`, `input_a`, and `input_b`).  
- **Enable Type:** Active-high enable (`enable = 1` allows normal AND evaluation; `enable = 0` forces `expected_output = 0`).  
- **Signal Width & Domain:** All control and data inputs (`reset`, `enable`, `input_a`, `input_b`) and `expected_output` are single-bit binary signals (`0` or `1`).  
- **Missing / Invalid Inputs:** Missing values are never silently imputed as `0` or `1`; they must be flagged as invalid (`UNKNOWN / ERROR`). Non-binary values (anything other than `0` or `1`) violate the input domain constraint and must be rejected.  
**3. Complete Truth Table (**`practice-data.csv`**, Synthetic)**  
  
|  |  |  |  |  |  |  |  
| - | - | - | - | - | - | - |  
| **case_id** |  **reset** |  **enable** |  **input_a** |  **input_b** |  **expected_output** |  **Behavior** |  
| T01 |  0 |  0 |  0 |  0 |  0 |  Disabled (`enable=0`) |  
| T02 |  0 |  0 |  0 |  1 |  0 |  Disabled (`enable=0`) |  
| T03 |  0 |  0 |  1 |  0 |  0 |  Disabled (`enable=0`) |  
| T04 |  0 |  0 |  1 |  1 |  0 |  Disabled (`enable=0`) |  
| T05 |  0 |  1 |  0 |  0 |  0 |  Enabled, AND=0 |  
| T06 |  0 |  1 |  0 |  1 |  0 |  Enabled, AND=0 |  
| T07 |  0 |  1 |  1 |  0 |  0 |  Enabled, AND=0 |  
| **T08** |  **0** |  **1** |  **1** |  **1** |  **1** |  **Enabled, AND=1** |  
| T09 |  1 |  0 |  0 |  0 |  0 |  Reset active (`reset=1`) |  
| T10 |  1 |  0 |  0 |  1 |  0 |  Reset active (`reset=1`) |  
| T11 |  1 |  0 |  1 |  0 |  0 |  Reset active (`reset=1`) |  
| T12 |  1 |  0 |  1 |  1 |  0 |  Reset active (`reset=1`) |  
| T13 |  1 |  1 |  0 |  0 |  0 |  Reset overrides enable |  
| T14 |  1 |  1 |  0 |  1 |  0 |  Reset overrides enable |  
| T15 |  1 |  1 |  1 |  0 |  0 |  Reset overrides enable |  
| T16 |  1 |  1 |  1 |  1 |  0 |  Reset overrides enable |  
  
   
**4. Field Dictionary & Units**  
  
|  |  |  |  
| - | - | - |  
| **Field** |  **Example** |  **Meaning / Unit** |  
| `case_id` |  `T01` |  Synthetic identifier; preserve as text |  
| `reset` |  `0` |  Reset control; 1-bit binary (`0` = inactive, `1` = active) |  
| `enable` |  `0` |  Enable control; 1-bit binary (`0` = disabled, `1` = enabled) |  
| `input_a` |  `0` |  Logic input A; 1-bit binary (`0` or `1`) |  
| `input_b` |  `0` |  Logic input B; 1-bit binary (`0` or `1`) |  
| `expected_output` |  `0` |  Controller output; 1-bit binary (`0` or `1`) |  
  
   
