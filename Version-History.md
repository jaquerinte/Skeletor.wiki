Skeletor
========================================================
Version
--------------------------------------------------------
Version 1.3.0: Added -a for verilator for custom asserts dessing by @vorixo.
- added \`default_nettype none
- Fix error with multiple defines one per file
--------------------------------------------------------
Version 1.2.3: Change to $$ for dump Verilog.
- Change the verilator dump form $$$ to $$ for simplicity
- Fix error with not counting lines in the verilator dump for the error handling

--------------------------------------------------------
Version 1.2.2: Change to $$$ for dump Verilog.
- Change the verilator dump form $ to $$$ for some functions in verilog entering in conflic

--------------------------------------------------------
Version 1.0.0: Base version of the Skeletor compiler.
- Added suport por dumping verilog code into skeletor (Note: this verilator code is dump and in not checked by the skeletor compiler).
- Added -V for version cheking. 