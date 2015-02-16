## QEP: Qucs schematic simulation with ngspice

```
Author: Vadim Kuznetsov
Status: Draft
Created: 23/11/2014
```

### Aims 

The purpose of this enhancement is to implement simulation kernel selction
feature for Qucs. You can use `spice` simulation kernel instead of `qucsator`.
It is known that `qucsator` can simulate not all circuits. It concerns
especially time-domain simualtion. With this feature we can use good old
`spice` simulation kernel to simulate various electronic circuits. This feature
may be way to overcome issues #34 and #41.

We should use free and open-source `spice` implementation `ngspice`
<http://ngspice.sourceforge.net/>. The most of Linux distributions already have
`ngspice` in their repos.

### Tasks

* Implement qucs schematic to spice netlist converter. This converter
will be executed from Qucs GUI. Problems: there may be spice-incompatible
components and simulations. We can ignore or try to convert them.
* Implement `Ngspice simulation` dialog window. This dialog may be similar to
`Simmessage` dialog (`simmessage.cpp`)
* Implement `ngspice` numeric result output postprocessor. We need to convert
`ngspice` output data to `qucs` XML dataset. 

### Status

You can see current state of source code at test branch at my fork of qucs:
<https://github.com/ra3xdh/qucs/tree/spice4qucs>.

The following features are implemented now:
* spice netlist generator. Only RCL-components, AC,DC,pulse sources, and relay
are supported. AC and Transient simulations are supported. 
The list of supported components:
 * resistor
 * inductor
 * capacitor
 * ac source
 * dc source
 * CCVS
 * CCCS
 * VCVS
 * VCCS
 * rectangular pulse source
 * single pulse source
 * relay
 * diode
 * BJT
 * JFET
 * MOSFET
 * Current and voltage probes
* Rudimental simulation dialog (`dialogs/ngspicesimdialog.cpp`).
* Ngspice numeric output postprocessor. 

You can discuss this feature at <https://github.com/Qucs/qucs/issues/77>. Here you can find screenshots of `ngspice`
simulation of RCL circuit in action.