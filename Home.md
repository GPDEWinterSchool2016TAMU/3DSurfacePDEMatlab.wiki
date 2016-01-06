# Welcome to the 3DSurfacePDEMatlab wiki!

We will put our results and the tasks and maybe answer some common questions here.



## List of Todos:
- [ ] Add README.txt with description of how to run the files and what parameters can be adjusted
- [ ] Add commentary and descriptions to files
- [ ] Decide on what types of tasks we will give the attendees to do in lab
- [ ] Run the tests ourselves to ensure we are getting proper convergence orders.
anything else?


## Tasks for attendees:
- maybe we can present a different surface and a different level set function (may not be the signed distant function) for them to compute
- generate convergence tables for different norms



## Convergence Rates for Parametric Torus Algorithm

<pre>
 n    error   rate
  8 5.494e-01 0.00
 16 2.227e-01 1.30
 32 6.695e-02 1.73
 64 1.753e-02 1.93
128 4.435e-03 1.98
256 1.112e-03 2.00
</pre>

## Convergence Rates for Implicit Torus Algorithm

Using the iso2mesh for mesh generation with constraint: ( |T| <= h^3 )  ( bulk_mesh_generator.m )
<pre>
  h   l2_error  rate 
0.200  0.844     --  
0.100  0.280    1.59 
0.050  0.07965  1.81 
0.025  0.02382  1.74 
</pre>

Using the uniform mesh generator ( uniform_bulk_mesh.m )
<pre>
    h      l2_error   rate 
5.000e-01  1.701e-00   -
2.500e-01  7.602e-01  1.16
1.250e-01  2.619e-01  1.54
6.250e-02  7.536e-02  1.80
3.125e-02  1.967e-02  1.94
</pre>
