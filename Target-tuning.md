The principle of a **target tuning** is very similar to that of a norm-based tuning, that is: 

$$
\begin{align}
& \text{find} && G \\
& \text{that minimizes} && \left\lVert (GV - J) M_T \right\rVert_q \\
& \text{subject to} && (GV - J)M_C = O
\end{align}
$$

for a generator tuning map *G*, a temperament mapping matrix *V*, a just tuning map *J*, a target monzo list *M*<sub>*T*</sub>, a *q*-norm, and optionally a constrained monzo list *M*<sub>*C*</sub>. The only exception is the introduction of a target interval set represented by the monzo list *M*<sub>*T*</sub>, which transforms the error map on the subgroup basis elements (*GV* - *J*) to an error map on the target intervals. 

Below is a minimalistic script to compute target tunings, adapted from the [main optimizer](https://github.com/FloraCanou/temperament_evaluator/blob/main/lib/te_optimizer.py) of the Temperament Evaluator. Extra care should be taken when using it for minimax or minimean, since it doesn't guarantee the result by power-limit method when the solution is non-unique. 

```
import numpy as np
from scipy import linalg

def target_tuning (mapping, subgroup_basis, targets, order):
    just_tuning_map = 1200*np.log2 (subgroup_basis)
    mapping_t = mapping @ targets
    just_tuning_map_t = just_tuning_map @ targets

    tgt_generators_0 = just_tuning_map[:mapping.shape[0]] #initial guess
    cons_object = optimize.LinearConstraint (mapping[:, 0].T, 
        lb = just_tuning_map[0], ub = just_tuning_map[0])
    
    res = optimize.minimize (
        lambda tgt_generators: linalg.norm (tgt_generators @ mapping_t - just_tuning_map_t, ord = order), 
        tgt_generators_0, method = "COBYQA", constraints = cons_object)
    print (res.message)

    tgt_generators = res.x
    tgt_tuning_map = tgt_generators @ mapping
    return tgt_generators, tgt_tuning_map
```