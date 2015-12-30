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
TODO: add rates here

## Convergence Rates for Implicit Torus Algorithm

Using the iso2mesh for mesh generation with constraint: ( |T| <= h^3 )  ( bulk_mesh_generator.m )
<pre>
h    l2_error  rate 
0.2   0.844     --  
0.1   0.280    1.59 
0.05  0.07965  1.81 
0.025 0.02382  1.74 
</pre>

Using the uniform mesh generator ( uniform_bulk_mesh.m )
<pre>
n  l2_error  rate
16  0.7602    -- 
32  0.2619   1.537
64  0.075361 1.797
128 0.01967  1.938
</pre>
