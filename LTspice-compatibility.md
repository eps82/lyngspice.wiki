For the most part you should be able to run LTspice netlists (often provided for commercial components) on ngspice; this is the case for lyngspice as well, but since it is using the shared library and not the entire simulator installation there's some extra digging required.

You should first create a file called "spinit" and place it in the same path as your script. This text file should contain the following:

```
codemodel ./spice2poly.cm
codemodel ./analog.cm
codemodel ./digital.cm
codemodel ./xtradev.cm
codemodel ./xtraevt.cm
codemodel ./table.cm
```

These files should be found in the ngspice installation directory, typically Program Files/Spice64/lib/ngspice on Windows or /usr/local/lib/ngspice/Spice/lib/ngspice on Linux. You can either copy those cm files to your working directory or just write the full path instead of ./

LTspice adds .lib entries when using special components such as diodes or transistors, which include the required models; if the netlist is run it will silently try to use its own models if it can't find the custom ones. Make sure the proper models are instantiated in the netlist.

Some manufacturers use functions and definitions in their models that do not exist in ngspice. A way to solve this is to define them explicitly at the beginning of your netlist:

```
.param pi = 3.141593
.func IF(a,b,c) 'ternary_fcn( a , b , c )'
.func LIMIT(x, y, z) {min(max(x, min(y, z)), max(z, y))}
.func PWR(x,a) {(MAX(ABS(x), 1e-313))**a}
.func PWRS(x,a) {sgn(x) * PWR(x,a)}
.func stp(x) {u(x)}
.func log10(x) {ln(x)/ln(10)}
.func SQRT(x) {(MAX(x, 1e-313))**0.5}
.func INT(x) {sgn(x)*floor(ABS(x))}
.func URAMP(x) {max(x,0)}
.func POW(x,a) 
+ {(((a-(int(a)))==0)||(sgn(x)>=0))*( max(exp(ln(uramp(x))*a),0) + 
+ (2*(0.5-ABS((int(a))-2*int(a/2))))*max(exp(ln(uramp(-1*x))*a),0) )}
```

Shout-out to [David Rojas](https://github.com/davidrojas) for these helpful tips.