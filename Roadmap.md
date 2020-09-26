## Qucs Roadmap

This document describes the long term goals of the Qucs project. It should evolve with the user needs and provide focus to the development. This list provides a overview of current and future features. The list presented here is an extension of the original roadmap available in <http://qucs.sourceforge.net/road.html>.

This list should serve as base to track the status of each action point. Enhancements can be handled in two ways:

* For simpler enhancements an issue/bug ticket shall be created and referenced back here. The pertinent discussion and documentation should be done on the body of each ticket.
* For more complex enhancements a [[Qucs Enhancement Proposal]] should be created and reference back here.

The open action points can be further categorized concerning the difficulty or amount of work as (Easy, Medium, Hard) and priority (0-3, 0 is the highest). See the _Port to Qt4 / Qt5_ for an example.

Tickets will be tracked individually and assigned to milestones leading to stable releases.

### Stage 0 - Qt5 support

* [ ] support Qt5 (see [[https://github.com/Qucs/qucs/pull/898]])
  * [x] QgraphicsView [ [[QEP: QGraphicsView]] ]
  * [x] mouse actions and undo
  * [ ] drawings
  * [x] symbols (components and wires)
  * [ ] other elements (diagrams, simulationcommands, labels)
  * [ ] write pdfs

### Stage 1 - Simple GUI and simulator

* [ ] Support for multiple languages.
  * [x] Means to translate the graphical user interface.
  * [ ] Means to translate the help and manuals.
* [ ] Controls for standard types of simulations.
  * [x] DC
  * [x] Transient
  * [ ] Transient Noise Analysis
  * [x] AC
  * [x] AC Noise
  * [x] S-Parameter
  * [x] S-Parameter Noise
  * [ ] Harmonic Balance
  * [ ] Transient simulation using convolution for devices defined in the frequency domain.
* [x] Create data representation, visualizations (diagrams).
* [x] Implement an easy to use schematic editor.

### Stage 2 - Implementation of powerful circuit analysis tools
* [ ] Co-simulation (analog + Verilog/VHDL)
  * [ ] simulator interfaces, VPI, PLI
* [ ] Improvements in the GUI regarding usability and design.
* [ ] (qucsator?) Large signal S-parameter simulation (LSSP) based on harmonic balance.
* [x] Symbolically defined devices.
* [x] Verilog-AMS interface. [ [[QEP: Verilog-AMS interface]] ]
  * [x] Static, compile time
  * [x] Dynamic, interactive compile and load
  * [ ] Automatic compile and load modules based on annotated schematic/netlist
  * [ ] Command line interface
  * [ ] Use automatic differentiation (ADOL-C, Eigen Auto Diff) on Verilog-AMS interface.
* [ ] (qucsator?) Use 3rd party libraries (algebra, solvers).
  * [ ] Eigen
  * [ ] KLU
* [ ] Code parallelization.
* [ ] Interface to high-level programming languages [ [[QEP: SWIG interface]] ]
  * [ ] Python
  * [ ] Octave
* [ ] Better SPICE compatibility.
  * [ ] SPICE 2g6, 3f5, PSpice, HSPICE, and XYCE formats
  * [ ] Enable the inclusion of `.model` cards into schematic components and netlist.
* [ ] Interface to other software tools
  * [ ] alternative schematic formats
  * [ ] alternative netlist formats
  * [ ] alternative data formats
* [ ] Efficient data storage
  * [ ] HDF5
* [ ] Support simulation engines
  * [x] qucsator
  * [ ] ngspice
  * [ ] xyce
  * [ ] gnucap (without gnucsator)
  * [x] Icarus-Verilog
  * [x] FreeHDL
  * [ ] GHDL
  * [ ] Verilator
  * [ ] openEMS
  * [ ] FastHenry, FastCap
* [ ] test/maintenance infrastructure
  * [x] support for googletest (C++) framework
  * [ ] comprehensive unit test
  * [x] system testing, qucs-test
    * [x] test `qucs` schematic-to-netlist
    * [x] test `qucsator` simulator
  * [x] Continuous integration (Travis)
  * [ ] Static analysis (Clang Static Analyzer, Cppcheck)
  * [ ] Automated C++ code formatting (clang-format)
* [ ] Documentation
  * [x] support for Doxygen
  * [ ] comprehensive C++ code documentation 
  * [x] tutorials, technical manuals in PDF (LaTex)
  * [ ] convert LaTex documentation to a format suitable for translation

### Stage 3 - Support for more design and synthesis tools

* [x] Attenuator design tool.
* [x] Smith-Chart tool for noise and power matching
* [x] Filter synthesis tool.
* [x] Optimizer
  * [x] ASCO.
* [x] Transmission line calculator.
* [x] Device model and subcircuit library manager.


### Stage 4 - Implementation of (support for?) industry standard device models.

* [ ] Implementation of BSIM series.
  * [x] BSIM4
  * [ ] BSIM6
* [x] Implementation of HICUM.
* [ ] Implementation of MEXTRAM.
* [ ] Implementation of VBIC.
* [x] Implementation of EPFL-EKV.
* [ ] Implementation of HiSIM
* [ ] Implementation of IGBJT


### Stage 5 - Design realization, production, verification.

* [ ] Layout editor for PCB and chip.
  * [ ] KiCad
  * [ ] KLayout
* [ ] Layout tools: DRC, ERC, LVS, ...
* [ ] Monte Carlo simulation (device mismatch and process mismatch) based on real technology data.
* [ ] Automated data acquisition from measurement equipment; ease the use of measurement setups.