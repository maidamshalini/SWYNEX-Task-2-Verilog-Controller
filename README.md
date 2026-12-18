# SWYNEX Task 2 – Verilog Controller Design

## 1. Project Overview
This project is developed as part of the SWYNEX Technologies VLSI Design Internship.

The project implements a simple digital controller using Verilog HDL and verifies its functionality through simulation.

## 2. Objective
- To write a Verilog program for a digital controller.
- To understand combinational logic implementation.
- To verify the design using a testbench.
- To check the output using multiple test cases.

## 3. Logic Description

The controller output is HIGH only when Reset is LOW and Enable, Input_A and Input_B are HIGH.

**Boolean Expression:**

```verilog
Expected_Output = ~Reset & Enable & Input_A & Input_B;
```

## 4. Inputs and Output

| Signal | Description |
|---|---|
| Reset | Active HIGH reset |
| Enable | Controller enable |
| Input_A | First input |
| Input_B | Second input |
| Expected_Output | Controller output |

## 5. Project Files

- `Controller.v` – Verilog design source code.
- `Controller-tb.v` – Verilog testbench.
- `Task2-Validation-Results.xlsx` – Validation results.
- `Screenshot 2026-12-17 221148.png` – Simulation output evidence.

## 6. Simulation

The design was simulated using EDA Playground.

**EDA Playground Link:**  
http://edaplayground.com/x/uEGj

Four test cases were executed.

## 7. Validation Results

| Test Case | Reset | Enable | Input_A | Input_B | Expected | Observed | Status |
|---|---:|---:|---:|---:|---:|---:|---|
| TC1 - Reset Active | 1 | 0 | 0 | 0 | 0 | 0 | PASS |
| TC2 - All Enabled | 0 | 1 | 1 | 1 | 1 | 1 | PASS |
| TC3 - Input B Disabled | 0 | 1 | 1 | 0 | 0 | 0 | PASS |
| TC4 - Enable Disabled | 0 | 0 | 1 | 1 | 0 | 0 | PASS |

**Result:** All four test cases passed successfully.

## 8. Tools Used

- Verilog HDL
- EDA Playground
- Visual Studio Code
- GitHub
- Microsoft Excel

## 9. Assumptions

- Reset is active HIGH.
- Enable is active HIGH.
- All inputs are binary (0 or 1).
- The design uses combinational logic.
- No clock signal is used.

## 10. Limitations

- This is a basic combinational controller.
- Clock-based timing verification is not included.
- Verification covers the selected four test cases.

## 11. Conclusion

The digital controller was successfully designed using Verilog HDL and verified through simulation. All four test cases produced the expected outputs.

## 12. Internship Details

**Organization:** SWYNEX Technologies  
**Program:** VLSI Design Internship  
**Task:** Task 2 – Write Verilog  
**Student:** Maidam Shalini

## 13. GitHub Repository

https://github.com/maidamshalini/SWYNEX-Task-2-Verilog-Controller
