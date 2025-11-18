## `te_common`

Common functions. Required by virtually all subsequent modules. 

### `te_common.Ratio`

Use this class to create a ratio in fraction notation. Parameters: 
* `num`: the numerator. 
* `den`: the denominator. 

Methods: 
* `value`: returns the value of the ratio as a float.
* `oct_count`: returns the number of full octaves the ratio has.
* `eq_count`: enter a ratio for the equave, returns the number of full equaves the ratio has. Parameters: 
    * `eq`: *required*. The equave. 
* `oct_reduce`: returns the octave-reduced ratio.
* `eq_reduce`: enter a ratio for the equave, returns the equave-reduced ratio. Parameters: 
    * `eq`: *required*. The equave. 
* `oct_complement`: returns the octave-complement ratio.
* `eq_complement`: enter a ratio for the equave, returns the equave-complement ratio. Parameters: 
    * `eq`: *required*. The equave. 

### `te_common.Subgroup`

Use this class to create a just intonation subgroup. Parameters: 
* `ratios`: list of ratios, fractional notation supported. 
* `monzos`: matrix of monzos, alternative way to initialize it. 

Methods: 
* `basis_matrix_to`: returns the basis matrix with respect to another subgroup. 
* `ratios`: returns a list of ratio objects or floats. Parameters: 
    * `evaluate`: if set to `True`, returns floats; otherwise returns ratio objects. 
* `just_tuning_map`: returns the just tuning map. Parameters: 
    * `scalar`: scales the map. Default is `1`, so the map is in octaves. 
* `is_prime`: returns whether the subgroup has a basis of only primes. 
* `is_prime_power`: returns whether the subgroup has a basis of only primes and/or their powers. 
* `minimal_prime_subgroup`: returns the smallest prime subgroup that contains this subgroup. 
* `index`: returns what fraction the subgroup is to its minimal prime subgroup. **1**: it's a prime subgroup. **inf**: it's a degenerate subgroup. 

### `te_common.Norm`

Use this class to create a norm profile for the tuning space. See [this article](https://github.com/FloraCanou/temperament_evaluator/wiki/Tenney%E2%80%93Wilson-parametric-norm-profile) for how it works. Parameters: 
* `wtype`: Presets for the weight. Overrides `wmode` and `wstrength`. Choose from `"tenney"`, `"equilateral"`, and `"wilson"`/`"benedetti"`. Default is empty. 
* `wmode`: Mode of the weight. Default is `1`. 
* `wstrength`: Strength of the weight. Default is `1`. 
* `wamount`: Alias for `wstrength`. **Deprecated since v1.13.0**. 
* `skew`: Skew, Mike Battaglia's *k*. Default is `0`, meaning no skew. For **Weil**, use `1`. 
* `order`: Order. Default is `2`, meaning **Euclidean**. For **XOP tuning**, use `np.inf`. 

**Note: Skew only works with Euclidean norms as of now.**

### `te_common.breeds2mp`

Use this function to convert an array of breeds in a subgroup to the corresponding array of breeds in the minimal prime subgroup. Parameters: 
* `breeds`: *first positional*, *required*. Mapping of the temperament. 
* `subgroup`: *second positional*, *required*. Subgroup of the temperament. 

## `te_optimizer`

Optimizes tunings. Custom norm profile, constraints and destretch are supported. *It is recommended to use `te_temperament_measures.tune` instead, which has a more accessible interface.*

Requires `te_common`. 

### `te_optimizer.wrapper_main`

Use this function to optimize a temperament. Parameters: 
* `breeds`: *first positional*, *required*. Mapping of the temperament. 
* `subgroup`: *optional*. Custom subgroup of the temperament. Default is prime harmonics. 
* `norm`: *optional*. Norm profile for the tuning space. See [`te_common.Norm`](#te_commonnorm). 
* `inharmonic`: *optional*. For subgroup temperaments, treats the basis as if they were primes. Default is `False`. 
* `constraint`: *optional*. Constrains this subgroup to pure. Default is empty. 
* `destretch`: *optional*. Destretches this ratio to pure. Default is empty. 
* `show`: *optional*. Displays the result. Default is `True`. 

**Note: a single monzo should be entered as a vector. A monzo list should be entered as an array of column vectors.** 

## `te_optimizer_legacy`

Legacy single-file edition (doesn't require `te_common.py`). Support for subgroup tuning is limited. 

## `te_symbolic`

Solves Euclidean tunings symbolically. *It is recommended to use `te_temperament_measures.tune` instead, which has a more accessible interface.*

Requires `te_common`. 

### `te_symbolic.wrapper_symbolic`

Use this function to solve for a Euclidean tuning of a temperament. Parameters: 
* `breeds`: *first positional*, *required*. Mapping of the temperament. 
* `subgroup`: *optional*. Custom subgroup of the temperament. Default is prime harmonics. 
* `norm`: *optional*. Norm profile for the tuning space. See [`te_common.Norm`](#te_commonnorm). 
* `inharmonic`: *optional*. For subgroup temperaments, treats the basis as if they were primes. Default is `False`. 
* `constraint`: *optional*. Constrains this subgroup to pure. Default is empty. 
* `destretch`: *optional*. Destretches this ratio to pure. Default is empty. 
* `show`: *optional*. Displays the result. Default is `True`. 

## `te_temperament_measures`

Analyses tunings and computes temperament measures from the temperament mapping matrix. 

Requires `te_common`, `te_optimizer`, and optionally `te_symbolic`. 

### `te_temperament_measures.Temperament`

Use this class to construct a temperament object. 

Parameters: 
* `breeds`: *first positional*, *required*. Mapping of the temperament. 
* `subgroup`: *optional*. Custom subgroup of the temperament. 
* `saturate`: *optional*. Whether to saturate the mapping. Default is `True`. 
* `normalize`: *optional*. Whether to normalize the mapping. Default is `True`. 

Methods: 
* `tune`: calls `wrapper_main`/`wrapper_symbolic` and shows the generator, tuning map, error map, tuning error, and tuning bias. Parameters: 
    * `optimizer`: *optional*. Selects the optimizer. Choose from `"main"` (default) and `"sym"`. 
        * `"main"`: calls the main optimizer. 
        *- `"sym"`: calls the symbolic solver, if the conditions are met; otherwise calls the main optimizer. 
    * `norm`: *optional*. Norm profile for the tuning space. See [`te_common.Norm`](#te_commonnorm). 
    * `inharmonic`: *optional*. For subgroup temperaments, treats the basis as if they were primes. Default is `False`. 
    * `constraint`: *optional*. Constrains this subgroup to pure. Default is empty. 
    * `destretch`: *optional*. Destretches this ratio to pure. Default is empty. 
    * `ftype`: *optional*. Tunes the temperament in a renormalized form. Choose from `"none"`, `"flip"`, `"shift"`, `"reduce"`, `"flip-reduce"`, and `"shift-reduce"`. Default is empty. 
        * `"none"`: does nothing. A message will still be displayed. 
        * `"flip"`: flips negative generators. 
        * `"shift"`: shifts negative generators, but flips negative generators if they're (*c* - *p*)-sheared, where *c* is the cot and *p* is the ploid. 
        * `"reduce"`: equave-reduces all generators. 
        * `"flip-reduce"`: flips negative generators; then equave-reduces all generators. 
        * `"shift-reduce"`: shifts negative generators, but flips negative generators if they're (*c* - *p*)-sheared, where *c* is the cot and *p* is the ploid; then equave-reduces all generators. 
* `temperament_measures`: shows the complexity, error, and badness (simple and logflat). Parameters: 
    * `ntype`: *optional*. Averaging normalizer. Choose from `"breed"` (default), `"smith"`, `"sintel"` and `"none"`. 
    * `norm`: *optional*. Norm profile for the tuning space. See [`te_common.Norm`](#te_commonnorm). 
    * `inharmonic`: *optional*. For subgroup temperaments, treats the basis as if they were primes. Default is `False`. 
    * `error_scale`: *optional*. Scales the error. Default is `1200` (cents).
    * `badness_scale`: *optional*. Scales the badness. Default is `1` (octaves). 
* `wedgie`: returns and shows the wedgie for the temperament. 
* `comma_basis`: returns and shows the comma basis for the temperament. 

**Note: a single monzo should be entered as a vector. A monzo list should be entered as an array of column vectors.** 

## `te_equal`

Tools related to equal temperaments. Example usages: 
* To construct higher-rank temperaments using equal temperaments. 
* To find the GPVs from the comma list. 

Requires `te_common`, `te_optimizer`, and `te_temperament_measures`. 

### `te_equal.is_gpv`

Use this function to test whether a breed is a generalized patent val (GPV). Parameters: 
* `breed`: *first positonal*, *required*. The breed. 
* `subgroup`: *optional*. The subgroup for the breed. 

### `te_equal.is_pv`

Use this function to test whether a breed is a patent val (PV). Parameters: 
* `breed`: *first positonal*, *required*. The breed. 
* `subgroup`: *optional*. The subgroup for the breed. 

### `te_equal.gpv_roll_recursive`

Use this function to find the *n*-th next GPV for a GPV. Parameters: 
* `breed`: *first positonal*, *required*. The breed that's supposedly a GPV. 
* `subgroup`: *optional*. The subgroup for the breed. 
* `n`: *optional*. The offset in the set of all GPVs. Default is `1`. 

### `te_equal.breed2warts`

Use this function to convert a breed to a wart notation. Parameters: 
* `breed`: *first positonal*, *required*. The breed. 
* `subgroup`: *optional*. The subgroup for the breed. 

### `te_equal.warts2breed`

Use this function to convert a wart notation to a breed. Parameters: 
* `warts`: *first positonal*, *required*. The wart notation string. 
* `subgroup`: *second postional*, *required*. The subgroup for the wart notation. 

### `te_equal.et_construct`

Use this function to quickly construct temperaments from equal temperaments. Parameters: 
* `et_list`: *first positional*, *required*. The equal temperament list. 
* `subgroup`: *second positional*, *required*. The subgroup for the equal temperament list. 

### `te_equal.comma_construct`

Use this function to quickly construct temperaments from commas. Parameters: 
* `monzos`: *first positional*, *required*. The monzo matrix representing the commas. 
* `subgroup`: *optional*. The subgroup for the commas. Default is prime harmonics. 

### `te_equal.et_sequence`

Use this function to iterate through all GPVs. Parameters: 
* `monzos`: *optional\**. The commas to be tempered out. Default is empty, implying **JI**. 
* `subgroup`: *optional\**. Custom subgroup for the mapping. Default is prime harmonics. 
    * \* At least one of the above must be specified, for the script to know the dimensionality. 
* `ntype`: *optional*. Averaging normalizer. See [`te_temperament_measures.Temperament`](#te_temperament_measurestemperament). 
* `norm`: *optional*. Norm profile for the tuning space. See [`te_common.Norm`](#te_commonnorm). 
* `inharmonic`: *optional*. For subgroup temperaments, treats the basis as if they were primes. Default is `False`. 
* `cond`: *optional*. Supports `"error"`, `"badness"`, or `"logflat badness"`. Default is `"error"`. 
* `pv`: *optional*. If set to `True`, only patent vals will be considered. Default is `False`. 
* `prog`: *optional*. If set to `True`, threshold will be updated on iteration. Default is `True`. 
* `threshold`: *optional*. Temperaments failing this will not be shown. Default is `20`. 
* `search_range`: *optional*. Specifies the upper bound where to stop searching. Default is `1200`. 

**Note: a single monzo should be entered as a vector. A monzo list should be entered as an array of column vectors.** 

### `te_equal.is_monotonic`

Use this function to test whether a breed is monotonic with respect to a set of intervals. Parameters: 
* `breed`: *first positonal*, *required*. The breed. 
* `monzos`: *second positional*, *required*. The monzo matrix representing the intervals. 
* `show`: *optional*. Displays the number of steps the intervals are mapped to. Default is `False`. 

## `te_lattice`

Not fully functional yet. Currently able to find the complexity spectrum from the temperament map. 

Support for subgroup temperaments is limited. 

Requires `te_common` and `te_temperament_measures`. 

### `te_lattice.TemperamentLattice`

Use this class to construct a temperament object. 

Parameters: 
* `breeds`: *first positional*, *required*. Mapping of the temperament. 
* `subgroup`: *optional*. Custom subgroup of the temperament. 
* `saturate`: *optional*. Whether to saturate the mapping. Default is `True`. 
* `normalize`: *optional*. Whether to normalize the mapping. Default is `True`. 

Methods: 
* `temperamental_norm`: shows the temperamental complexity of an interval. 
* `temperamental_complexity_spectrum`: shows the complexity spectrum of a temperament. 

### `te_lattice.diamond_monzos_gen`

Use this function to generate a monzo list for a tonality diamond. Parameters: 
* `limit`: *first positional*, *required*. The limit of the tonality diamond. 
* `eq`: *optional*. The equave. Default is empty. 
* `excl`: *optional*. A list of harmonics to be excluded. Default is an empty list. 
* `comp`: *optional*. If set to `True`, equave complements will be included. Default is `True`. 
* `sort`: *optional*. Only `"size"` for now, which sorts the result by interval size. Default is empty. 