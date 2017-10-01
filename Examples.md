# Basic DC analysis

[<b>example_simple.py</b>](https://github.com/eps82/lyngspice/blob/master/examples/example_simple.py)

The first example uses a very simple test circuit, a voltage divider with two resistors, described in [example_simple.cir](https://github.com/eps82/lyngspice/blob/master/examples/example_simple.cir):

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
I won't go through details on [ngspice syntax](http://ngspice.sourceforge.net/docs/ngspice-manual.pdf), but just in case you're not familiar with it I'll just explain the basics.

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

"data" is a kind of dictionary, which is why we can list all the available analyses with:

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

data.op1 is a dictionary containing all data, so we check all the labels to find the string <b>#branch</b> that will tell us it is a current, and then print it. Here we actually only have one current and we know its name so we could simply do something like:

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

# External sources

[<b>example_external_sources.py</b>](https://github.com/eps82/lyngspice/blob/master/examples/example_external_sources.py)

ngspice's shared library allows the use of voltage and current sources defined <i>outside</i> ngspice as functions. For example, if you generated a sequence of bits b[n] you wanted to transmit as an ASK modulation of 10kbps with a carrier frequency of 1MHz, you could write something like:

```python
import numpy as np
def ask_generator(t):
  # b[n] is defined somewhere
  return b[np.floor(t*10e3)] * np.cos(2*np.pi*t*1e6)
```

and then add it to your NgSpice instance with:

```python
ng.add_external_source('vask', ask_generator)
```

declaring your generator in your netlist with:

```
vask node1 node2 external
```

In [example_external_sources.py](https://github.com/eps82/lyngspice/blob/master/examples/example_external_sources.py) we have a function to generate <i>functions</i> depending on certain parameters. In particular we want to generate a digitized cosine function using 4-bit quantization with a [R-2R ladder](https://en.wikipedia.org/wiki/Resistor_ladder#R.E2.80.932R_resistor_ladder_network_.28digital_to_analog_conversion.29):

![](https://upload.wikimedia.org/wikipedia/commons/4/41/R2r-ladder.png)

Thus we define a function that creates a function that returns the n-th bit of a quantized cosine distributed between 0 and (2**N)-1.

```python
# Returns a function bit_generator(t) that generates a square wave [0, V0]
# This wave is the n-th control bit in a N-bit DAC producing a cosine function at 'freq' Hz
def generate_bit_generator(N, n, freq, V0):
  def bit_generator(t):
    x = np.cos(2*np.pi*freq*t)
    xq = np.round((x+1.0)*((2.0**N)-1.0)/2.0)   # Scale amplitude between 0 and (2**N)-1 and quantize it
    xqn = (xq//(2**n)) % 2                      # Take the n-th bit
    return xqn * V0    
  return bit_generator
```

Then we generate the netlist of a resistor ladder of four steps for our digital-to-analog converter with:

```python
netlist = ['R-2R network with external sources']
for n in range(N):
  netlist.append('r%d_0 %d %d %f' % (n, n+1, n, (1+(n==0))*R))
  netlist.append('r%d_1 a%d %d %f' % (n, n, n+1, 2*R))
  netlist.append('va%d a%d %d dc 0 external' % (n, n, 0))
  ng.add_external_source('va%d' % n, generate_bit_generator(N, n, 100e3, 1.0))
  
netlist += [
    '.tran 10n 50u',
    '.end'
    ]
```

The result is a scalable DAC of N bits (N=4):

```
R-2R network with external sources
r0_0 1 0 100.000000
r0_1 a0 1 100.000000
va0 a0 0 dc 0 external
r1_0 2 1 50.000000
r1_1 a1 2 100.000000
va1 a1 0 dc 0 external
r2_0 3 2 50.000000
r2_1 a2 3 100.000000
va2 a2 0 dc 0 external
r3_0 4 3 50.000000
r3_1 a3 4 100.000000
va3 a3 0 dc 0 external
.tran 10n 50u
.end
```

The transient simulation then calculates a few periods and we use matplotlib to plot the output of the DAC (a quantized cosine waveform) and its input (its control bits):

![](https://i.imgur.com/hcYIu9l.png)

![](https://i.imgur.com/PVBd1kj.png)

# Monte Carlo AC analysis

[<b>example_montecarlo.py</b>](https://github.com/eps82/lyngspice/blob/master/examples/example_montecarlo.py)

This example does an AC sweep (small signal frequency analysis) of a [non-inverting amplifier using an operational amplifier](https://en.wikipedia.org/wiki/Operational_amplifier_applications#Non-inverting_amplifier). A capacitor is placed in parallel with R2 to introduce a pole in the transfer function, reducing its bandwidth. The opamp model is a simple [subcircuit](https://github.com/eps82/lyngspice/blob/master/examples/opamp_model.cir) with a voltage-controlled voltage source and some input/output resistances

Instead of using fixed values for R1, R2 and C2, we create a function that returns a netlist function of those parameters:

```python
def netlist_non_inverting_lowpass(r2, r1, c2):
  return [
      'Non-inverting amplifier with single pole',
      '.include opamp_model.cir',
      'vin in 0 dc 0 ac 1',
      'r2 out 1 %e' % r2,
      'c2 out 1 %e' % c2,
      'r1 1 0 %e' % r1,
      'xopamp in 1 out opamp',
      '.ac dec 10 1k 10meg',
      '.end'
      ]
```

The circuit can be run simply with:

```python
data,_ = ng.run(netlist_non_inverting_lowpass(r2=R2, r1=R1, c2=C2))
```

What the Python example does is repeat the simulation 250 times for different values of R1, R2 and C2 introducing small variations around their average values using a gaussian distribution. Note that we print the progress of the simulations every 10 runs, but we also reload the library to prevent memory leaks:

```python
if not n%10:
    print('%f%%' % (100*n/Nmc))
    ng.reset()
```

All transfer functions are then combined in a single plot:

![](https://i.imgur.com/BI2bGRb.png)

At low frequencies the AC gain converges quickly to the gain in DC, to the point that Gain[1kHz]≈Gain[0Hz]. So we then plot the distribution of this DC gain as a histogram:

![](https://i.imgur.com/Qu9Aav7.png)

This kind of analysis is very common in actual designs where components are subject to tolerances that can affect the performance of the circuit as a whole significantly, so by introducing these variations in the simulation we get an estimation of the <i>yield</i>, or how likely it will be for our circuit to meet the specification. Although the number of samples in our example is relatively low, we could say confidently most of our simulations are within 6±0.5dB, and nearly 100% of them within 6±1dB.

Bear in mind ngspice itself already includes functions to generate random variables and expressions, and this example could have been written with a static netlist and the right definitions. However Python gives a more complete control over each element, allowing to for example randomize the test stimulus to evaluate a given ADC/DAC with different patterns (frequencies/amplitudes, waveforms from a file...)