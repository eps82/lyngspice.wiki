# Basic DC analysis

<b>example_simple.py</b>

The first example uses a very simple test circuit, a voltage divider with two resistors, described in "example_simple.cir":

```
Very basic example
r1 1 2 50
r2 2 0 50
vg 1 0 1
.op
.end
```

This netlist corresponds to the following circuit:

```
Artist's rendition of the netlist

         1-----/\/\/\/---2---/\/\/\/---.
        _|_     r1=50Ohm     r2=50Ohm  |
 vg=1V / + \                           |
       \_-_/                           |
         |                             |
       -----                         -----
        ---                           ---
```
I won't go through details on ngspice syntax (which is thoroughly explained at http://ngspice.sourceforge.net/docs/ngspice-manual.pdf), but just in case you're not familiar with it I'll just explain the basics.

The first line is generally the title, and it is ignored by the simulator. It is also possible to name the circuit somewhere else using the keyword ".title", but this should be clear enough.

The next three lines instantiate three components: two resistors R1 and R2, and a voltage source called VG. Ngspice is case-insensitive, but it stores variables as lower case (so for example if you ask it to extract the transconductance of a transistor called M0 with ".SAVE @M0[GM]" it will actually return a vector called "@m0[gm]"), so I recommend using lowercase to avoid mistakes.

Two-terminal components like these take three arguments: the first two are the nodes to which they are connected, the third one is the "value" of the component. For example, the resistor R1 is connected between nodes 1 and 2, and it has a value of 50 ohms. Nodes are arbitrarily labeled with numbers or combinations of letters and numbers, and they don't have to be prepredefined: if a component mentions nodes 1 and 2, these nodes will be automatically created. Node 0 (also known as <i>gnd</i>) is called ground and it must be present in the circuit.

.op is just a single-point DC analysis, from "operating point". It will calculate the DC currents and voltages in the circuit.

.end just tells ngspice the netlist ends there so it can begin the simulation.

This circuit can be simulated on Python simply with:

```python
from lyngspice import NgSpice
ng = NgSpice()
data, units = ng.run('example_simple.cir')
```

"data" is a kind of dictionary, which is why we can list all the available analyses with

```python
print("Analyses: " + str(list(data.keys())))
```

However it is a <i>special</i> kind of dictionary so the analyses are also available as properties:

```python
data_op1 = data['op1']  # } These two are the same
data_op1 = data.op1     # }
```

Unless we choose specifically what to save, by default ngspice will return the voltage at each node with respect to ground as <i><b>V(</b>node_name<b>)</b></i> (note "V" is uppercase), and the current of all voltage sources as <i>voltage_source_name<b>#branch</b></i>. 

In the example print directly the voltages as:

```python
print("V(1)=%f %s" % (data.op1['V(1)'], str(units.op1['V(1)'])))
print("V(2)=%f %s" % (data.op1['V(2)'], str(units.op1['V(2)'])))  
```

and the currents as:

```python
for vector_name, vector_data in data.op1.items():
  if '#branch' in vector_name:
    print("%s=%e %s" % (vector_name, vector_data, str(units.op1[vector_name])))
```

data.op1 is a dictionary containing all data, so we check all the labels to find the string <b>#branch</b> that will tell us it is a current, and then print it. Here we actually only have one current and we know its name so we could simply do something like

```python
ig = data.op1['vg#branch']
```

Remember ngspice will always return a kind of "analysis" or chunk of data called <b>const</b>, including the Planck constant or the so-called elementary charge (magnitude of the charge of an electron or proton). We can print them all with:

```python
for constant_name, value in data.const.items():
  try:
    print('%s = %e' % (constant_name, value))
  except:
    print('%s = %e+j%e' % (constant_name, value.real, value.imag))
```

Constants can be real or imaginary (complex) numbers so with try/except we first try to try print them as real, and if it's not possible we'll print them as imaginary.