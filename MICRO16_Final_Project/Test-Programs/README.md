# MICRO16 test programs

Open each .asm file separately in CPUSim 4.0.11 with the working MICRO16 machine. Reset registers and memory before each test, then assemble, load and run. All tests should halt normally. These programs collectively cover all 15 instructions. The expected results are based on the project instruction encoding and prior demonstrated tests; this package has not been rerun in the simulator.

| Program | Expected result |
|---|---|
| 01_Arithmetic.asm | R0=81, R1=30 |
| 02_Logical.asm | R0=6, R1=15, R2=-16 (FFF0) |
| 03_Stack.asm | R2=200, R3=100, SP=0 |
| 04_Memory_BaseOffset.asm | R2=150, RAM[105 decimal]=150 |
| 05_Memory_Direct.asm | R2=250, RAM[300 decimal]=250 |
| 06_Jump.asm | R0=10, R1=50 |
| 07_JZ_Taken.asm | R0=0, R2=0, R3=50 |
| 08_JZ_NotTaken.asm | R0=10, R2=99, R3=50 |

Direct addressing and jumps use an extra word supplied by `.data 1`. Addresses in the table are decimal. Negative results are signed 16-bit values.
