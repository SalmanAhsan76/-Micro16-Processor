# MICRO16 – 16-bit processor

Computer Architecture semester project, Bahria University, Fall 2026.

MICRO16 is a multi-cycle processor with eight 16-bit general-purpose registers, a 12-bit address bus and 4096 memory words. It supports ADD, SUB, INC, AND, OR, NOT, MOV, LDI, LOAD, STORE, PUSH, POP, JMP, JZ and HALT.

## Run the project

- **CPUSim 4.0.11:** Open `CPUSim/Micro16_Final_Working.cpu`, open an assembly file from `Test-Programs`, reset, assemble and run. Expected results are in the test folder README.
- **Logisim 2.7.1:** Open `Logisim/Micro16_Redesigned.circ`. Load the basic hexadecimal program into the RAM instance in the main circuit, reset and pulse the clock. Expected R0=30, R1=20 and STOP=1. The hardware draft requires final wiring and integrated execution verification; use your locally corrected circuit if available.

## Verification

Selected arithmetic, logic, stack, memory and branch tests were demonstrated in CPUSim. Integrated Logisim execution is not yet verified. The two simulators run independently and share the instruction encoding, not a live connection.

## Documentation

See the PDF report and HTML project guide in `Documentation`. The report still requires the public repository URL and final submission details. Add the required presentation separately.
