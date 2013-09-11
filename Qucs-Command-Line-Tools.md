## qucs
Translate schematic (.sch) into netlist
<pre>
$qucs -h
missing
</pre>

## qucsator
Qucsator is the simulation backend. It is a command line circuit simulator.
Available options:
<pre>
$qucsator
Usage: /Users/guilherme/local/qucs-master/bin/qucsator [OPTION]...

  -h, --help     display this help and exit
  -v, --version  display version information and exit
  -i FILENAME    use file as input netlist (default stdin)
  -o FILENAME    use file as output dataset (default stdout)
  -b, --bar      enable textual progress bar
  -g, --gui      special progress bar used by gui
  -c, --check    check the input netlist and exit
</pre>

## qucsconv
<pre>
$qucsconv
Usage: /Users/guilherme/local/qucs-master/bin/qucsconv [OPTION]...

  -h, --help      display this help and exit
  -v, --version   display version information and exit
  -i  FILENAME    use file as input file (default stdin)
  -o  FILENAME    use file as output file (default stdout)
  -if FORMAT      input data specification (e.g. spice)
  -of FORMAT      output data specification (e.g. qucs)
  -a, --noaction  do not include netlist actions in the output
  -g  GNDNODE     replace ground node
  -d  DATANAME    data variable specification
  -c, --correct   enable node correction
</pre>

## qucsdigilib
<pre>
$qucsdigilib -h
Usage: /Users/guilherme/local/qucs-master/bin/qucsdigilib &lt;<netlist.txt> &lt;directory> &lt;entity> &lt;library>
Directory has to contain the file 'netlist.txt'.
</pre>

## qucsveri
<pre>
$qucsveri -h
Usage: /Users/guilherme/local/qucs-master/bin/qucsveri &lt;netlist.txt> &lt;output.dat> &lt;time> &lt;directory> &lt;bindirectory> [&lt;convoption>]
Directory has to contain the file 'netlist.txt'.
</pre>

## qucsdigilib 
<pre>
$qucsdigilib
Usage: /Users/guilherme/local/qucs-master/bin/qucsdigilib &lt;netlist.txt> &lt;directory> &lt;entity> &lt;library>
Directory has to contain the file 'netlist.txt'.
</pre>

