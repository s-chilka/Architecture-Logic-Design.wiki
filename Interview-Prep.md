### Power

**P**_static = **V** * **I** <br />
**I**_switch = **C** * **V** * **f** * **a** <br />
**P**_switch = **C** * **V^2** * **f** * **a** <br />
**P**_total = **P**_switch + **P**_leakage <br />


### Performance
* [Ratio's & Proportional Reasoning [PDF]](https://www.nctm.org/Handlers/AttachmentHandler.ashx?attachmentID=Pp2mJ8iXqFA%3D#:~:text=The%20two%20methods%20that%20Bonita,other%20is%20invariant%20as%20the)

* CPU Performance Equations: <br />
Instruction Execution Time : Time Taken to complete 1 instruction <br />
CPU Execution Time : Time taken to Execute a Program <br />
CPI : Cycles Per Instruction <br />

`CPU_TIME = (Instructions/Program) * (Clk Cycles/Instruction) * (Seconds/Clk Cycle)` <br /><br />
`Relative Performance = (Performance Machine A / Performance Machine B) = (Execution Time B / Execution Time A)` <br /><br />
`CPI = # Clk Cycles / Instruction ` <br /><br />
`Clock Rate = # Clk Cycles / Program Time` <br /><br />

**Amadahls Law**: Focus on feature improvement with greater Taffected <br />
`Timproved (s) = (Taffected (s)/improvement factor) + Tunaffected (s)` <br />

### CPU Architecture
1. Pipe Lining<br />
   * Pipe Stages<br />
   1. **IF: Fetch**: Fetch Instruction from Instruction Memory<br />
   2. **ID: Decode**: Decode Instruction Read from Register File<br />
   3. **EX: Execute**: Execute Opcode in ALU Block<br />
   4. **MEM: Memory Access**: Read/Write to Memory. Update Program Counter <br />
   5. **WB: Write Back**: from Memory to Register File (For Load Operation)<br /><br />
 
   * Pipe Hazards<br />
     - **Data Hazard:** Caused due to data dependency in operands. Data WB has not happened before being used by current Instruction in Pipe.<br />
     - **Control Hazard:** Caused due to Branch Operation where next address has not been computed before current access to that address location.<br />
     - **Solutions:** Insert NOP, Data Forwarding.<br /> 
2. Cache

### Logic Design
#### Parity
* Even Parity: When the parity Bit is set to 1'b0 when even number of 1's exist in the data and 1'b1 when odd number of 1's exist in data
* Odd Parity: When the parity Bit is set to 1'b1 when even number of 1's exist in the data and 1'b0 when odd number of 1's exist in data

### Googly's
* [Which Bulb is brighter? [CIRCUITS]](https://www.electricaltechnology.org/2018/09/which-bulb-glows-brighter-connected-in-series-parallel.html)