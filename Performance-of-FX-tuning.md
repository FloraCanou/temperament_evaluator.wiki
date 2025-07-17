Since v1.10.0, we added the feature of mapping matrix renormalization. This is powered by a simple algorithm called **fast approximate tuning** (**FX tuning**) to determine if a breed corresponds to a positive or negative generator in the mapping matrix. 

Traditionally, Frobenius tuning is used for that purpose, but otherwise normed tunings technically do the same. FX tuning short-circuits the question of optimization and focuses on the abstract property of how a temperament splits intervals. More importantly, it is faster. 

Below is a simple implementation of FX and Frobenius for performance test. 

```
import numpy as np
from scipy import linalg

def fx (breeds, subgroup):
    cols = [next (j for j, bj in enumerate (breeds[i]) if bj != 0) for i in range (breeds.shape[0])]
    return np.log2 (subgroup)[cols] @ linalg.inv (breeds[:, cols])

def frob (breeds, subgroup):
    return np.log2 (subgroup) @ linalg.pinv (breeds)
```

|                      | FX tuning (μs) | Frob. tuning (μs) |
| -------------------- | -------------- | ----------------- |
| 15et, 7-limit        | 31.1           | 67.1              |
| Blackwood, 7-limit   | 33.4           | 67.9              |
| Meantone, 7-limit    | 33.7           | 68.4              |
| BPS, 3.5.7-subgroup  | 33.9           | 68.1              |
| Sensamagic, 11-limit | 36.3           | 77.3              |