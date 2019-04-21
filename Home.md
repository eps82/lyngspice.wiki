# lyngspice - Another Python wrapper for Ngspice

## Contents
1. [What is Ngspice? And lyngspice?](#what-is-ngspice-and-lyngspice)
2. [Motivation: Why another ngspice library??](#motivation-why-another-ngspice-library)
3. [Installation instructions](#installation-instructions)
4. [Using lyngspice](#using-lyngspice)
5. [Examples](#examples)

![](https://i.imgur.com/th1Fi1G.png)

## What is Ngspice? And lyngspice?

[In the words of its authors](http://ngspice.sourceforge.net/presentation.html), <i>Ngspice is a mixed-level/mixed-signal circuit simulator. Its code is based on three open source software packages: Spice3f5, Cider1b1 and Xspice. It is the open source successor of these venerable packages.</i> In general terms, Ngspice takes a text file with the definition of an electric circuit and one or more types of analysis and it simulates its behaviour generating the solution for each analysis. Ngspice also includes some basic graphic functionality to present the data, or it can just save the results to read them from another program.

Ngspice is also available as a library to launch those simulations from another program. This library is written in C++ but can be called from Python with the proper interface. <b>Lyngspice</b> is a <i>Python</i> library that allows to call Ngspice using purely Python code. Lyngspice is slightly more than a wrapper in that it includes additional functions to use Ngspice more easily, arranging simulations with very few lines of code, and reading and packing the results as dictionaries of arrays, ready to use.

## Motivation: Why another Ngspice library??
Yes, there are certainly plenty of them already. However I ended up writing my own because none of the ones I found met all my criteria:

* Plain netlist input (no convoluted functions to instantiate components or analyses)
* Full access to raw simulation data (don't wrap my data if you're not gonna wrap <i>all</i> of it!)
* Up-to-date (latest ngspice isn't fully backwards compatible, and many Linux distributions keep old versions)
* Easy interface from Python, including external sources (not just a ctypes wrapper)
* DLL reload function to prevent memory leaks (ngspice is great, but it's been known to leak)

If you're interested in simulating circuits <i>from Python</i>, you probably already have a good reason to do so: you have a reasonable idea of how ngspice works, and you want to automate certain tasks. After all, if you were just looking for netlist generation you wouldn't necessarily be here; you don't need anything special to write circuits programmatically (it's just text), and if you just wanted simpler ways of entering components, functions wouldn't help that much (you should be looking for a schematic editor).

It should work both on Python2 and Python3, although Python3 is highly recommended.

So what you have here is a very simple library to launch your netlists and get all your data, no middle man involved. Quick and easy.

## Installation instructions

No installation is needed for lyngspice itself. Add [lyngspice.py](https://github.com/eps82/lyngspice/blob/master/lyngspice/lyngspice.py) to your project locally or place it somewhere in your Python path. That's all.

There are two main dependencies, with an optional third:
* ngspice shared library (latest version 30 tested; should work at least from 27 on)
* numpy
* matplotlib (optional for the examples)

### ngspice shared library

#### Windows

ngspice can be obtained [here](https://sourceforge.net/projects/ngspice/files/ng-spice-rework/). You can get the shared library for Windows (ngspice.dll, in ngspice-xx_dll_64.zip) directly from there. By default lyngspice will look for the DLL in C:\Program Files\Spice\bin_dll\ or C:\Program Files\Spice64\bin_dll\. If you don't want to leave it there, just edit the _LIB_PATHS variable inside [lyngspice.py](https://github.com/eps82/lyngspice/blob/master/lyngspice/lyngspice.py)

#### Linux

For the Linux version you'll have to compile it yourself, as current distributions are usually outdated. Just download the source, uncompress it, and run:

```bash
./configure --with-ngshared
make
sudo make install
```

You may want to compile it with some extras which are disabled by default (but included in the Windows DLL).

```bash
./configure --with-ngshared --enable-xspice --enable-cider --enable-openmp
```

Xspice allows behavioral analog and event driven modeling. Cider is a mixed-mode simulator. OpenMP is a multi-threading option. You can check these options are enabled in your compiled library by running:

```python
from lyngspice import NgSpice
ng = NgSpice()
print(ng.version())
```

You should get something like

```
{'ngspice': '30', 'CIDER': '1.b1', 'XSPICE': True, 'OpenMP': True}
```

#### FreeBSD

FreeBSD should work too, but for some reason I (still) get core dumps. I solved some compilation errors from version 28 but last time I tried the default build was still failing and I found no workaround.

### numpy

Numpy comes with most popular Python distributions for Windows (Winpython, Anaconda...), but you may not have it. Find how to install Python packages [here](https://packaging.python.org/tutorials/installing-packages/). Personally I use pip:

```
pip install numpy
```

Numpy is merely used to return ngspice's data as arrays. I could include a fix to use lists instead, but you should really install numpy, because it's an incredibly useful package.

### matplotlib

Same as above, another package for Python. 

```
pip install matplotlib
```

It is only used for the examples, but once again, I encourage you to install it if you intend to do any half-serious analysis of data from Python. If you're only interested in writing the output as a CSV file for Excel or something like that, then you'd probably be fine (or beyond redemption, perhaps).

## Using lyngspice

lyngspice is meant to be extremely simple to use. If you have a circuit netlist called 'circuit.cir', all you need to do to simulate it is:

```python
from lyngspice import NgSpice
ng = NgSpice()
data, units = ng.run('circuit.cir')
```

The method run() accepts either a string with a file name or a list of strings with the netlist itself, such as:

```python
netlist = [
  'First line is the title, and thus ignored',
  'v1 1 0 1',
  'r1 1 0 100',
  '.op',
  '.end'
]
data,_ = ng.run(netlist) # 'units' is really optional
```
All data is accessible as dictionaries and using exactly the same nomenclature as ngspice (so check their user manual for details!). For example if you run two DC sweeps with .DC and you need the voltage in node 7 from the second analysis, you can retrieve the corresponding array as:

```python
v7 = data['dc2']['V(7)']
```

or alternatively

```python
v7 = data.dc2['V(7)']
```

This is possible because analysis dictionaries are actually a derived class to simplify a little bit the notation. Note that it is not possible to do the same with data vectors themselves as ngspice names them with characters that are reserved in Python ('#', '(', etc). I thought of creating some alternative notation but some equivalence should be established, so I decided to keep it simple for now.

run() and get_data() return a tuple with the data and the units matching the data, which in turn are also tuples with names and units. For example, following the example above,

```python
u_v7 = units.dc2['V(7)'] # u_v7 = ('V', 'voltage')
```

would return a tuple with the type of vector (a voltage) and the units (volts, or 'V'). In general these are not required, as usually we know in advance the kind of data we expect. Might be interesting to derive a numpy.array class where the types are also manipulated (so that volt/Ohm=ampere), but I didn't find the added effort justified in the short term.

Raw ngspice commands can be sent with ng.command(), and when instantiating NgSpice one can pass a file descriptor as its only argument, so ngspice's replies will be sent there. By default NgSpice dumps all outputs onto /dev/null or equivalent, so no error messages are shown either.

You can still call the low level functions from the DLL using ctypes, with the DLL handle in ng._shared

In addition, there are some methods to send raw commands with ng.command(), run it in the background as a separate thread with bg_run(), assign a background callback function with set_thread_callback() or get the data after a background with get_data(). For example, with:

```python
def cooking(is_running, lib_id):
  print("Ding!", is_running)
  return 0

ng.set_thread_callback(cooking)
ng.bg_run(netlist)
```

the function "cooking" would be called once by ngspice when the simulation starts, passing is_running=False, and then when it finishes it will call it again with is_running=True. For a timeout you can either ask ngspice directly if it's done or not or simply check a flag set by your "cooking" function.

When using models or netlists from commercial providers beware of differences with other Spice versions such as LTSpice which by default may not work on the ngspice shared library. Check out these [installation tips](https://github.com/eps82/lyngspice/wiki/LTspice-compatibility) for more details.

## Examples

For now I've included three examples, two of which require matplotlib to run:

* [example_simple.py](https://github.com/eps82/lyngspice/wiki/Examples#basic-dc-analysis): simulate a single circuit (example_simple.cir) in DC and print some outputs
* [example_external_sources.py](https://github.com/eps82/lyngspice/wiki/Examples#external-sources): Use of user-defined voltage/current sources as Python functions f(t) for transient analysis and example of parametric netlists
* [example_montecarlo.py](https://github.com/eps82/lyngspice/wiki/Examples#monte-carlo-ac-analysis): AC analysis with random variations to do statistical characterization, and periodical reset() to eliminate memory leaks when running hundreds of simulations.