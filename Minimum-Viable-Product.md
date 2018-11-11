Goals
=====

- Register Compiler (RC) uses systemrdl-compiler to extract tree of register properties.
- RC consumes .RDL input file(s) and transforms them to the output according to specification file .SPEC
- RC generates synthesisable SystemVerilog code
- SystemVerilog output should be tested with following tools: Verilator (with enabled Linting), ModelSim (Simulation), Vivado (Synthesis)
- RC generates UVM-SystemC register model
- RC generates restructuredText documentation for Sphinx
- RC generates simplified text file documentation
- RC generates C/C++ headers representing register offsets and macros
- The generated SV register backend uses APB protocol
- The generated SV register exposed interface is APB
- Supported register types: rw, r, w, woclr.
- Supported level interrupt with sticky bit and 'woclr'.

Future plans (out of MVP scope)
-------------------------------

- Output formats: VHDL, pure SystemC model
- Headers: different styles, e.g. STM-library-like
- Exposed interface: Support various protocols (AXI4-Lite, Avalon-MM, ...)
- Tested with Vivado XSim (simulation) and Intel Quartus (synthesis) software
- Support more combinations of sw/hw properties