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

## Assimilating for Enhancement factor, _E_
It is possible (though untested) that alternately inverting for the basal traction, β, under grounded ice and the ice flow enhancement factor, _E_, over ice shelves, will improve the inversion. This can be done through manual iteration of the code described below.

Glen's flow law states that 

ε' = A τ^n

where ε is strain rate, τ is shear stress, _n_ is the creep exponent (usually assumed to equal 3) and _A_ is the creep constant. _A_ has the form of the Arrhenius equation and depends on ice temperature and fabric:

A = A0 exp(Q/(RT))

where _A0_ is a prefactor, _T_ is kelvin temperature, _Q_ is the activation energy for creep, and R is the universal gas constant. In this case, we had an additional term called _E_ for fitting the inversion:

A = E A0 exp(Q/(RT))

_E_ is known as an enhancement factor.

Because there is no basal traction, _β_, over the ice shelves, the inversion for _β_ cannot be performed there. However, an inversion for _E_ is possible over the ice shelves. It's therefore possible to improve the overall inversion by combining the two in tandem:

1. Optimize J(u,β) so that _β_ is smooth and u matches observations. 

2. Optimize _E_ in the same way and calculate corresponding _β_ at the grounding line.

3. Repeat steps 1 and 2 until _E_ and _β_ are not changing. 

 