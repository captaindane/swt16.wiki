Welcome to the swt16 wiki!

swt16 is a sweet 16 bit processor.
It is written in Verilog and comes with a simulation environment using Verilator.

The below might become the new ISA table at one point ;-)

|                             | Assembly             | b15 .. b12 | b11 .. b8 | b7 .. b4 | b3 .. b0 | Type   |  
| -------------               | -------------        | ---------- | ----------| -------- | -------- | ------ |
| jump and link by immediate  | `jal rd, <address>`  |  0000      |   xxxx    |    rd    |   0010   | J long |
|                             |                      |  immB                                        |        |
| jump and link by register   | `jalr rd, rs1`       |  0001      |   rs1     |    rd    |   0010   | J      |

This is a work in progress.