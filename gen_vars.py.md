##### Table of Contents  
[Overview](#overview)  
[Change input data](#change-input-data)  
[Stitch together data](#stitch-together-data)  
[Scaling parameters](#scaling-parameters)

## Overview

This script puts data on the previously-generated mesh, in effect changing it from a brick into a realistic ice sheet. The data includes surface and bed geometries, ice temperature and velocity, subglacial geothermal flux, surface accumulation, etc. This is the place to change the input data fields if desired. 

This script can be run in parallel. It may have other names as well, such as gen_thwaites_vars_basin.py.

##Change input data
As described in the documentation for generating a mesh, new data sources can be introduced by the user. The data files can be placed in the data/[Location] directory in the cslvr home directory. A new function must then be added to cslvr/data_factory.py with a description of the data. Use other functions in data_factory.py as a guide.

Depending on what you all the new data, several parts of this script may need to be edited to use the new data. Below is an example to include a new geothermal flux field. This editing comes after adding a new entry in DataFactory called ```get_qgeo_schroeder```.

1. Call the DataFactory function:

   ``` q_geo_schroed = DataFactory.get_qgeo_schroeder(thklim = 0.0) ```

2. Use that to call DataInput:

   ``` sch= DataInput(q_geo_schroed,  mesh=mesh) ```

3. Use get_expression to extract the data values:

   ``` q_geo = sch.get_expression("q_geo_schroed", near=False)```
   
4. Initialize the values:

   ``` model.init_q_geo(q_geo) ```
   
5. Add it to the list of variables to save:

   ``` 
   lst = [model.S,
          model.B,
          model.mask,
          model.q_geo,
          model.T_surface,
          model.adot,
          model.u_ob,
          model.v_ob,
          model.U_mask,
          model.lat_mask]
   ```

Note: It's easiest to not change the name of the field in the list. If the name is changed, it needs to be updated during initialization in data_assimilation.py and potentially gen_submeshes.py depending on which field was changed. 

## Stitch together data
To add datasets which do not cover the entire domain, it may be necessary to stitch together more than one dataset. This would in effect update the dataset with larger extent only in those places where the smaller dataset exists, refining those parts of the domain where better information is available. 

First, read in both datasets. This may require creating a new DataFactory function for them, as described above.
```
measures = DataFactory.get_ant_measures(res=900)
q_geo_schroed = DataFactory.get_qgeo_schroeder(thklim = 0.0)

dm = DataInput(measures, mesh=mesh)
sch= DataInput(q_geo_schroed,  mesh=mesh)

q_geo = d1.get_expression("ghfsr",    near=False)
q_geo_sch = sch.get_expression("q_geo_schroed", near=False)
```

Then, just before calling the initialize function, do the computation to stitch the two together. 
```
q_geo_n=Function(model.Q)
q_geo_n.interpolate(q_geo_sch) #This is the smaller dataset

qgeo_n_v = q_geo_n.vector().array()
qgeo_v = model.q_geo.vector().array()
qgeo_v[qgeo_n_v != 1e6] = qgeo_n_v[qgeo_n_v != 1e6]
```
This method replaces the larger dataset, qgeo_v, with data from the small dataset, qgeo_n_v, wherever the latter is not equal to 1e6. The value 1e6 was chosen because this method is not able to look for NANs, so qgeo_n_v was set to equal 1e6 wherever it was NAN. This was done previously in cslvr/datafactory.py under the function ```get_qgeo_schroeder()```:
``` 
# retrieve data :
    x       = array(data.variables['eastings'][:])
    y       = array(data.variables['northings'][:])
    q_geo_schroed = array(data.variables['geothermal_flux'][:]) * 60 * 60 * 24 * 365 / 1000
    where_are_NaNs = isnan(q_geo_schroed)
    q_geo_schroed[where_are_NaNs] = 1e6
```
Finally, initialize the geothermal flux like normal. Note the final, stitched geothermal flux was called still called qgeo_v, as it has been before.
```
model.init_q_geo(q_geo_v)
```
##Scaling parameters
Scaling the values of an input data field may be of interest for sensitivity tests, for example. This can be easily done after reading in the values of some data, e.g. gfhsr:
```
bedmap1['new_gf'] = gfhsr*n
```