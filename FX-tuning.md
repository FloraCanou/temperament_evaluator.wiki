Since v1.10.0, we added the feature of mapping matrix renormalization. This is powered by a simple algorithm called **fast approximate tuning** (**FX tuning**) to determine if a breed corresponds to a positive or negative generator in the mapping matrix. 

Traditionally, Frobenius tuning is used for that purpose, but otherwise normed tunings technically do the same. FX tuning short-circuits the question of optimization and focuses on the abstract property of how a temperament splits intervals. More importantly, it is faster. 

***

**Definition – fast approximate tuning**

The fast approximate tuning is the tuning that sets the formal primes that correspond to the pivots in each mapping row just. 

Formally, given a mapping matrix *V* in HNF and a just tuning map *J* = ⟨1 log2(3) log2(5) … log2(*p*)], the generator tuning map *G* is

$$ G = J'(V')^{-1} $$

where

$$
\begin{align}
V' &= V_{(:,  C)} \\
J' &= J_C \\
C &= \left\lbrace \min \left\lbrace j \mid v_{ij} \neq 0 \right\rbrace \mid \text{all } i \right\rbrace
\end{align}
$$

***

Below is a simple implementation of FX and Frobenius for performance test. 

```
import numpy as np
from scipy import linalg

def fx (breeds, subgroup_basis):
    cols = [next (j for j, bj in enumerate (breeds[i]) if bj != 0) 
        for i in range (breeds.shape[0])]
    return np.log2 (subgroup_basis)[cols] @ linalg.inv (breeds[:, cols])

def frob (breeds, subgroup_basis):
    return np.log2 (subgroup_basis) @ linalg.pinv (breeds)
```

|                      | FX tuning (μs) | Frob. tuning (μs) |
| -------------------- | -------------- | ----------------- |
| 15et, 7-limit        | 31.1           | 67.1              |
| Blackwood, 7-limit   | 33.4           | 67.9              |
| Meantone, 7-limit    | 33.7           | 68.4              |
| BPS, 3.5.7-subgroup  | 33.9           | 68.1              |
| Sensamagic, 11-limit | 36.3           | 77.3              |