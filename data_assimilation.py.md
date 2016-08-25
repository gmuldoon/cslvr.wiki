# Overview
This script can be run in parallel and is where the model physics are evaluated.

##  Solver method
[IPOpt](http://www.coin-or.org/Ipopt/documentation/) is the preferred method for solving the nonlinear optimization in data_assimilation.py. However, not everyone has it available. If you are missing IPOpt, change 'method' in ```wop_kwargs``` and ```uop_kwargs``` to the [Limited-memory BFGS algorithm] (https://en.wikipedia.org/wiki/Limited-memory_BFGS) like so:

```
wop_kwargs = {'max_iter'            : 350,
              'bounds'              : (0.0, 100.0),
              'method'              : 'l_bfgs_b',
              'adj_save_vars'       : w_opt_save_vars,
              'adj_callback'        : None}

uop_kwargs = {'control'             : d3model.beta,
              'bounds'              : (1e-5, 1e7),
              'method'              : 'l_bfgs_b',
              'max_iter'            : 1000,
              'adj_save_vars'       : u_opt_save_vars,
              'adj_callback'        : None,
              'post_adj_callback'   : adj_post_cb_ftn}
```
## Restart

## Assimilating for Enhancement factor, E
It is possible (though untested) that alternately inverting for the basal traction, $\beta$, under grounded ice and the ice flow enhancement factor, $E$ over ice shelves, will improve the inversion. This can be done through manual iteration of the code described below.

Glen's flow law states that $\epsilon$ = $A$ $\tau^n$ where $\epsilon$ is strain rate, $\tau$ is shear stress, $n$ is the creep exponent (usually assumed to equal 3) and $A is the creep constant. $A$ depends on ice temperature and fabric and is usually expressed as:
[img]http://www.sciweavers.org/tex2img.php?eq=%20A%20%3D%20A_0%20exp%28%5Cfrac%7BQ%7D%7BRT_h%7D%29%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0[/img]
A = A_0 exp(\frac{Q}{RT_h})​
<img src="http://latex.codecogs.com/gif.latex?

 