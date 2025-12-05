Since v1.9.0, we switched to the [COBYQA method](https://docs.scipy.org/doc/scipy/reference/optimize.minimize-cobyqa.html#optimize-minimize-cobyqa) for our main optimizer. This has massively improved the accuracy. Beware however, that it still has limits, with constrained tunings of particular concern. 

## Choice of the optimizational unit

In the Temperament Evaluator, optimization is performed in the unit of cents. This is chosen not only because it's very practical but because our test shows that further scaling doesn't improve accuracy for most main-sequence temperaments with the current method. 

Certain choice of unit improves accuracy for certain kinds of temperaments. It follows that an additional term to configure the optimizational unit would theoretically make sense. However, this feature has been assessed and rejected. The reason is that the point of such an additional term is to reduce the error of the result, but if the user doesn't know the true value, they can't see if changing the term has made the result closer to it, whereas if the user knows, they don't need optimization. It turns out this term would only add meaningless complexity to the algorithm. 

## Current limits

For most of such tunings, it is safe to assume a tolerance of a fraction of a microcent. In other words, the first 6 decimal places should be accurate. However, there are a number of caveats to this figure. First, it tends to scale with the inaccuracy of the temperament itself, with the tunings of exotemperaments such as father erring by as much as several microcents. Second, with very complex temperaments where a prime is reached by hundreds of generator steps, the errors in the tuning map and error map can be way greater than in the generator tuning map. 

Make sure to double check the figures if you're documenting them on the [Xenharmonic Wiki](https://en.xen.wiki/w/Main_Page), for example, even though the accuracy is more than enough for any sane musical purposes. 

| Tuning                  | Computed value (¢) | True value (¢)   | Unsigned error (μ¢) |
| ----------------------- | ------------------ | ---------------- | ------------------- |
| Father, 5-limit CTE     | 1937.468 685 902   | 1937.468 684 899 | ~ 1.003             |
| Father, 5-limit CEE     | 1957.820 644 501   | 1957.820 643 500 | ~ 1.001             |
| Father, 5-limit CBE     | 1931.530 934 208   | 1931.530 929 309 | ~ 4.899             |
| Blackwood, 7-limit CTE  | 2786.313 713 870   | 2786.313 713 865 | ~  .005             |
| Meantone, 7-limit CTE   | 1896.952 137 737   | 1896.952 137 737 | <  .001             |
| Meantone, 7-limit CWE   | 1896.656 198 703   | 1896.656 198 703 | <  .001             |
| Meantone, 7-limit CEE   | 1896.884 349 733   | 1896.884 349 752 | ~  .019             |
| Meantone, 7-limit CBE   | 1897.014 734 962   | 1897.014 734 962 | <  .001             |
| Meantone, 7-limit CTOP  | 1897.645 846 133   | 1897.645 846 857 | ~  .724             |
| Meantone, 7-limit CTC   | 1896.882 590 845   | 1896.882 590 647 | ~  .198             |
| BPS, 3.5.7-subgroup CTE |  441.143 147 022   |  441.143 147 023 | ~  .001             |
| Quectismic, 5-limit CTE | 1901.955 309 743   | 1901.955 309 720 | ~  .023             |

Care must be taken with very complex microtemperaments, for which the optimizer might be unsuitable. One particularly tricky case is demonstrated by quectismic, where the computed error on prime 5 has its sign flipped from true value as it accumulates after hundreds of generators: 

|                    | Error maps of 5-limit CTE quectismic            |
| ------------------ | :---------------------------------------------: |
| Computed value (¢) | [0.000 000 000, +0.000 308 878, +0.000 006 160] |
| True value (¢)     | [0.000 000 000, +0.000 308 855, -0.000 001 888] |
