The **parametric Tenney–Wilson norm** is a unified norm that uses a parameter, called *mode*, to extrapolate and interpolate the Tenney and Wilson norms. For a prime harmonic *q*, its interval norm is defined as 

$$ \left\lVert q \right\rVert = \left( \frac{1}{2} f^\left[ m\right] (q) \right)^s $$

where *f* is called the *modal weighter*, and the bracketed superscript denotes function iteration. *f* is given by

$$ f (q) = 2 \log_2 (q) $$

The two parameters are
* *m*, the mode of the weight, and
* *s*, the strength of the weight. 

Generally speaking, the mode *m* determines how fast the weight curve rolls off, and the strength *s* is the amount of weight applied to each prime (negative value means inverse application). Technically, each mode *m* can take a distinct strength *s*(*m*), but for simplicity's sake, we limit it to one-hot configurations here. This combination already provides a vast number of distinct weight curves that should cover most if not all tuning demands in practice. 

The common norms can be specified as follows. 
* The **Wilson norm** corresponds to the 0th mode with a unit strength: *m* = 0, *s* = 1, so that ‖*q*‖ = *q*/2. 
* The **Tenney norm** corresponds to the 1st mode with a unit strength: *m* = 1, *s* = 1, so that ‖*q*‖ = log2(*q*). 
* The **equilateral norm** corresponds to any mode with zero strengths: *s* = 0, so that ‖*q*‖ = 1. 

Note the extra 1/2 factor in this definition of the Wilson norm. This fixes the weight of prime 2 to unity and is necessary for this unified definition. We might call it the **normalized Wilson norm**, to distinguish it from the original Wilson norm. 

## Extrapolation and interpolation

Ceteris paribus, mode 2 provides a mellower weight curve than mode 1, mode 3 provides an even mellower weight curve than mode 2, and so on. The only exception is the norms of prime 3, which actually get higher with higher modes, as is the case with Tenney (mode 1) to Wilson (mode 0). 

Negative modes provides recursively exponential weight curves. Specifically, mode -1 with a unit strength gives ‖*q*‖ = exp2(*q*/2)/2. Even lower modes grow even more quickly. 

In general, higher modes tend to work better with higher strengths and vice versa. Any values that produce extreme-looking curves are not recommended to use in the Temperament Evaluator due to their questionable degrees of robustness. 

Since the norm is defined on function iteration, the non-integer modes do not generally have analytical expressions, and are difficult to evaluate. Until a workable routine is found, we currently disallow non-integer modes. 
