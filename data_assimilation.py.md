# Overview
This script can be run in parallel and is where the model physics are evaluated.

##  Solver method
[IPOpt](http://www.coin-or.org/Ipopt/documentation/) is the preferred method for solving the nonlinear optimization in data_assimilation.py. However, not everyone has it available. If you are missing IPOpt, change 'method' in ```wop_kwargs``` and ```uop_kwargs``` to the [Limited-memory BFGS algorithm] (https://en.wikipedia.org/wiki/Limited-memory_BFGS) like so:

```
<pre>
wop_kwargs = {'max_iter'            : 350,
              'bounds'              : (0.0, 100.0),
              <b>'method'              : 'l_bfgs_b',</b>
              'adj_save_vars'       : w_opt_save_vars,
              'adj_callback'        : None}

uop_kwargs = {'control'             : d3model.beta,
              'bounds'              : (1e-5, 1e7),
              <b>'method'              : 'l_bfgs_b',</b>
              'max_iter'            : 1000,
              'adj_save_vars'       : u_opt_save_vars,
              'adj_callback'        : None,
              'post_adj_callback'   : adj_post_cb_ftn}
</pre>
```
## Restart

## Assimilating for Enhancement factor, E