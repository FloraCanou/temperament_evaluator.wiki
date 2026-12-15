Technical reference for **Temperament Evaluator v1.22.0**. 

This version was developed and tested on **Python v3.14.7**, **SciPy v1.18.1**, **SymPy v1.14.0**, and **tqdm v4.70.1**. 

**No AI was used** in the development of this library and its documentation. 

# te_common

Common infrastructure. Required by virtually all subsequent modules. 

## Constants

* `AXIS.ROW`
    * 0
* `AXIS.COL`
    * 1
* `AXIS.VEC`
    * 2
* `PRIME_LIST_LEN`
    * 24
* `PRIME_LIST`
    * [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89]
* `SCALAR.OCTAVE`
    * 1
* `SCALAR.CENT`
    * 1200

## Ratio

`class Ratio (num, den)`

Ratio in fraction notation. 

### Properties

* `num`
    * The numerator. 
* `den`
    * The denominator. 

### Methods

* [Ratio.from_string](#ratiofrom_string)
* [Ratio.from_tuple](#ratiofrom_tuple)
* [Ratio.value](#ratiovalue)
* [Ratio.oct_count](#ratiooct_count)
* [Ratio.eq_count](#ratioeq_count)
* [Ratio.oct_reduce](#ratiooct_reduce)
* [Ratio.eq_reduce](#ratioeq_reduce)

### Ratio.from_string

`Ratio.from_string (s)`

Creates a ratio from a string.

* `s`
    * String representation of the ratio. 

### Ratio.from_tuple

`Ratio.from_tuple (t)`

Creates a ratio from a list/tuple.

* `t`
    * List/tuple representation of the ratio. 

### Ratio.value

`Ratio.value ()`

Returns the value of the ratio as a float.

### Ratio.oct_count

`Ratio.oct_count ()`

Returns the number of full octaves the ratio has.

### Ratio.eq_count

`Ratio.eq_count (eq)`

Enter a ratio for the equave, returns the number of full equaves the ratio has. 

* `eq`
    * The equave. 

### Ratio.oct_reduce

`Ratio.oct_reduce ()`

Returns the octave-reduced ratio.

### Ratio.eq_reduce

`Ratio.eq_reduce (eq)`

Enter a ratio for the equave, returns the equave-reduced ratio. 

* `eq`
    * The equave. 

### Ratio.oct_complement

`Ratio.oct_complement ()`

Returns the octave-complement ratio.

### Ratio.eq_complement

`Ratio.eq_complement (eq)`

Enter a ratio for the equave, returns the equave-complement ratio. 

* `eq`
    * The equave. 

## Subgroup

`class Subgroup (monzos, *, normalize = True, saturate = False)`

Subgroup profile of just intonation. 

* `monzos`
    * The basis of the subgroup in monzo matrix (an array of column vectors). 
* `normalize`
    * Whether to normalize the mapping. 
    * Overrides `saturate`. **(changed in v1.21.0)**
* `saturate`
    * Whether to saturate the mapping. 
    * Has no effects if `normalize` is `False`. **(changed in v1.21.0)**

### Properties

* `Subgroup.basis_matrix`
    * The basis matrix. 

### Methods

* [Subgroup.from_ratios](#subgroupfrom_ratios)
* [Subgroup.to_ratios](#subgroupto_ratios)
* [Subgroup.basis_matrix_to](#subgroupbasis_matrix_to)
* [Subgroup.just_tuning_map](#subgroupjust_tuning_map)
* [Subgroup.is_prime](#subgroupis_prime)
* [Subgroup.is_prime_power](#subgroupis_prime_power)
* [Subgroup.minimal_prime_subgroup](#subgroupminimal_prime_subgroup)
* [Subgroup.index](#subgroupindex)

### Subgroup.from_ratios

`Subgroup.from_ratios (ratios, *, normalize = True, saturate = False)`

Constructs a subgroup from a list of ratios. 

* `ratios`
    * the list of ratios. 
* `normalize` **(added since v1.22.0)**
    * Whether to normalize the mapping. 
    * Overrides `saturate`. 
* `saturate` **(added since v1.22.0)**
    * Whether to saturate the mapping. 
    * Has no effects if `normalize` is `False`. 

### Subgroup.to_ratios

`Subgroup.to_ratios (evaluate = False)`

Returns a list of ratios in Ratio objects or floats. 

* `evaluate`
    * If set to `True`, returns floats; otherwise returns Ratio objects. 

### Subgroup.basis_matrix_to

`Subgroup.basis_matrix_to (other)`

Returns the basis matrix with respect to another subgroup. 

* `other`
    * The other subgroup. 

### Subgroup.just_tuning_map

`Subgroup.just_tuning_map (scalar = SCALAR.OCTAVE)`

Returns the just tuning map. 

* `scalar`
    * Scales the map. 
    * Default is `SCALAR.OCTAVE`, so the map is in octaves. 

### Subgroup.is_prime

`Subgroup.is_prime ()`

Returns whether the subgroup has a basis of only primes. 

### Subgroup.is_prime_power

`Subgroup.is_prime_power ()`

Returns whether the subgroup has a basis of only primes and/or their powers. 

### Subgroup.minimal_prime_subgroup

`Subgroup.minimal_prime_subgroup ()`

Returns the smallest prime subgroup that contains this subgroup. 

### Subgroup.index

`Subgroup.index (other = None)`

Returns what fraction the subgroup is to another subgroup. Defaults to the minimal prime subgroup if not specified. **1**: it's a formally prime subgroup; **inf**: it's a degenerate subgroup. 

* `other` **(added since v1.19.0)**
    * The other subgroup. 

## Norm

`class Norm (wtype = None, wmode = 1, wstrength = 1, skew = 0, order = 2)`

Parametric Tenney–Wilson norm profile for the tuning space. See [Parametric Tenney–Wilson norm](https://github.com/FloraCanou/temperament_evaluator/wiki/Parametric-Tenney%E2%80%93Wilson-norm) for how it works. 

* `wtype`
    * Presets for the weight. Choose from `"tenney"`, `"equilateral"`, and `"wilson"`/`"benedetti"`. 
    * Overrides `wmode` and `wstrength`. 
* `wmode`
    * Mode of the weight. 
    * Has no effects if `wtype` is set.
* `wstrength`
    * Strength of the weight. 
    * Has no effects if `wtype` is set.
* `skew`
    * Skew, Mike Battaglia's *k*. 
    * Default means no skew. For **Weil**, set this to `1`. 
* `order`
    * Order. 
    * Default means **Euclidean**. For **XOP tuning**, set this to `np.inf`. 

> [!NOTE]
> Skew only works with Euclidean norms as of now.

### Properties

* `Norm.wmode`
    * Mode of the weight.
* `Norm.wstrength`
    * Strength of the weight.
* `Norm.skew`
    * Skew, Mike Battaglia's k.
* `Norm.order`
    * Order.

### Methods

* [Norm.val_transform](#normval_transform)
* [Norm.interval_transform](#norminterval_transform)

### Norm.val_transform

`val_transform (subgroup_vals, subgroup = None)`

Returns the val-space transform of some vals in a subgroup **inharmonically**. 

* `subgroup_vals`
    * The subgroup-val matrix to be transformed. 
* `subgroup`
    * Subgroup for the subgroup-val matrix. 
    * Default means prime limits. **(changed in v1.22.0)**

### Norm.interval_transform

`interval_transform (subgroup_intervals, subgroup = None)`

Returns the interval-space transform of some intervals in a subgroup **inharmonically**. 

* `subgroup_intervals`
    * The subgroup-interval matrix to be transformed. 
* `subgroup`
    * Subgroup for the subgroup-interval matrix. 
    * Default means prime limits. **(changed in v1.22.0)**

## canonicalize

`canonicalize (main, saturate = True, axis = AXIS.ROW, *, normalize = None)`

Normalizes a matrix to Hermite normal form, and optionally saturates it along a certain axis. 

* `main`
    * Main matrix to be canonicalized. 
* `saturate`
    * Whether to saturate the matrix. 
* `axis`
    * Axis along which to conduct the canonicalization. 
* `normalize` **(deprecated since v1.21.0)**
    * Has no effect. 

## monzo2ratio

`monzo2ratio (subgroup_monzo, subgroup = None)`

Converts a monzo to a ratio, subgroup monzo supported.

* `subgroup_monzo`
    * The subgroup monzo to be converted. 
* `subgroup`
    * The corresponding subgroup. 

## ratio2monzo

`ratio2monzo (ratio, subgroup = None)`

Converts a ratio to a monzo, subgroup monzo supported.

* `ratio`
    * The ratio to be converted. 
* `subgroup`
    * Subgroup for the subgroup monzo. 

## breeds2mp

`breeds2mp (breeds, subgroup)`

Converts an array of breeds in a subgroup to the corresponding array of breeds in the minimal prime subgroup. 

* `breeds`
    * The subgroup-breed matrix to be converted
* `subgroup`
    * The corresponding subgroup. 

## show_monzo_list

`show_monzo_list (monzos, subgroup = None)`

Takes an array of monzos and show them in a readable manner.

* `monzos`
    * The subgroup-monzo matrix to be displayed.
* `subgroup`
    * The corresponding subgroup. 

# te_optimizer

Optimizes tunings. Custom norm profile, constraints and destretch are supported. 

Requires `te_common`. 

> [!TIP]
> We recommend to use [Temperament.tune](#temperamenttune) instead, which has a more accessible interface.

## wrapper_main

`wrapper_main (breeds, target = None, norm = Norm (), inharmonic = False, constraint = None, destretch = None, show = True)`

Returns and displays the optimal generator tuning map, tempered tuning map, and error map in cents for a temperament. 

* `breeds`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `target`
    * Subgroup to be considered. 
    * Default means prime limits. 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * Whether, for subgroup temperaments, to treat the subgroup basis elements as if they were primes. 
* `constraint`
    * Subgroup to be contrained to pure. 
    * Default means no constraint.
* `destretch`
    * Ratio to be destretched to pure. 
    * Default means no destretch.
* `show`
    * Whether to display the result. 

# te_symbolic

Solves Euclidean tunings symbolically. 

Requires `te_common`. 

> [!TIP]
> We recommend to use [Temperament.tune](#temperamenttune) instead, which has a more accessible interface.

## wrapper_symbolic

`wrapper_sym (breeds, target = None, norm = Norm (), inharmonic = False, constraint = None, destretch = None, show = True, *, subgroup = None)`

Returns and displays the optimal generator tuning map, tempered tuning map, and error map in cents for a temperament. Also displays the corresponding projection maps. 

* `breeds`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `target`
    * Subgroup to be considered. 
    * Default means prime limits. 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * Whether, for subgroup temperaments, to treat the subgroup basis elements as if they were primes. 
* `constraint`
    * Subgroup to be contrained to pure. 
    * Default means no constraint.
* `destretch`
    * Ratio to be destretched to pure. 
    * Default means no destretch.
* `show`
    * Whether to display the result. 

# te_temperament_measures

Analyses tunings and computes temperament measures from the temperament mapping matrix. 

Requires `te_common`, `te_optimizer`, and optionally `te_symbolic`. 

## Temperament

`class Temperament (breeds, subgroup = None, *, normalize = True, saturate = True)`

Regular temperament profile. 

* `breeds`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `subgroup`
    * Subgroup to be considered. 
* `normalize`
    * Whether to normalize the mapping. 
    * Overrides `saturate`. **(changed in v1.21.0)**
* `saturate`
    * Whether to saturate the mapping. 
    * Has no effects if `normalize` is `False`. **(changed in v1.21.0)**

### Properties

* `mapping`
    * Subgroup (domain-to-kernel) mapping matrix.
* `subgroup`
    * Subgroup being considered. 

### Methods

* [Temperament.from_comma_space](#temperamentfrom_comma_space)
* [Temperament.form](#temperamentform)
* [Temperament.tune](#temperamenttune)
* [Temperament.temperament_measures](#temperamenttemperament_measures)
* [Temperament.wedgie](#temperamentwedgie)
* [Temperament.comma_basis](#temperamentcomma_basis)

### Temperament.from_comma_space

`Temperament.from_comma_space (commas, target = None)` **(added since v1.17.0)**

Constructs a temperament from its comma space (kernel). 

* `commas`
    * Subgroup to be tempered out. 
* `target`
    * Subgroup to be considered. 
    * Default means prime limits. 

### Temperament.form

`Temperament.form (ftype = "none")`

Returns the mapping renormalized to various forms. 

* `ftype`
    * Choose from `"none"`, `"flip"`, `"shift"`, `"reduce"`, `"flip-reduce"`, and `"shift-reduce"`. Default is "none". 
        * `"none"`: does nothing. A message will still be displayed. 
        * `"flip"`: flips negative generators. 
        * `"shift"`: shifts negative generators, but flips negative generators if they're (*c* - *p*)-sheared, where *c* is the cot and *p* is the ploid. 
        * `"reduce"`: equave-reduces all generators. 
        * `"flip-reduce"`: flips negative generators; then equave-reduces all generators. 
        * `"shift-reduce"`: shifts negative generators, but flips negative generators if they're (*c* - *p*)-sheared, where *c* is the cot and *p* is the ploid; then equave-reduces all generators. 

### Temperament.tune

`Temperament.tune (optimizer = "main", norm = Norm (), inharmonic = False, constraint = None, destretch = None, ftype = None)`

`Temperament.optimize (…)`

`Temperament.optimise (…)`

`Temperament.analyse (…)`

`Temperament.analyze (…)`

Calls `wrapper_main`/`wrapper_symbolic` and shows the generator, tuning map, error map, tuning error, and tuning bias. 

* `optimizer`
    * Selects the optimizer. Choose from `"main"` (default) and `"sym"`. 
        * `"main"`: calls the main optimizer. 
        * `"sym"`: calls the symbolic solver if the conditions are met; otherwise calls the main optimizer. 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * Whether, for subgroup temperaments, to treat the subgroup basis elements as if they were primes. 
* `constraint`
    * Subgroup to be contrained to pure. 
    * Default means no constraint.
* `destretch`
    * Ratio to be destretched to pure. 
    * Default means no destretch.
* `ftype`
    * Renormalized form to tune the temperament in. See [#Temperament.form](#temperamentform). 
    * Default means canonical form. 

### Temperament.temperament_measures

`Temperament.temperament_measures (ntype = "breed", norm = Norm (), inharmonic = False, error_scale = SCALAR.CENT, badness_scale = SCALAR.OCTAVE)`

Shows the complexity, error, and badness (simple and logflat). 

* `ntype`
    * Averaging normalizer. Choose from `"breed"` (default), `"smith"`, `"sintel"` and `"none"`. 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * Whether, for subgroup temperaments, to treat the subgroup basis elements as if they were primes. 
* `error_scale`
    * Scales the error. 
* `badness_scale`
    * Scales the badness. 

### Temperament.wedgie

`Temperament.wedgie (norm = Norm (wmode = 0, wstrength = 0), show = True)`

Returns and displays the wedgie for the temperament. Similar to [breeds2wedgie](#breeds2wedgie) but supports transformation, useful for computational purposes. 

* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `show`
    * Whether to display the result. 

### Temperament.comma_basis 

`Temperament.comma_basis (show = True)`

Returns and displays a subgroup (kernel-to-domain) comma basis for the temperament. 

* `show`
    * Whether to display the result. 

## breeds2wedgie

`breeds2wedgie (breeds)`

Takes a mapping, returns the corresponding wedgie. Use [Temperament.wedgie](#Temperamentwedgie) if you need transformation. 

* `breeds`
    * Mapping of the temperament to be converted. 

## wedgie2breeds

`wedgie2breeds (wedgie)`

Takes a wedgie, returns the corresponding mapping if decomposable, or `None` otherwise. Gene Ward Smith's algorithm.

* `wedgie`
    * Wedgie of the temperament to be converted. 

# te_equal

Tools related to equal temperaments. Example usages: 
* To construct higher-rank temperaments using equal temperaments. 
* To find the GPVs from the comma list. 

Requires `te_common`, `te_optimizer`, and `te_temperament_measures`. 

## is_gpv

`is_gpv (breed, subgroup = None)`

Checks if a breed is a generalized patent val (GPV) on a subgroup. 

* `breed`
    * The subgroup breed in question. 
* `subgroup`
    * The corresponding subgroup. 

## is_pv

Checks if a breed is a patent val (PV) on a subgroup. 

* `breed`
    * The subgroup breed in question. 
* `subgroup`
    * The corresponding subgroup.

## gpv_roll_recursive

`gpv_roll_recursive (breed, subgroup = None, n = 1)`

Finds the *n*-th next GPV for a GPV. 

* `breed`
    * The subgroup breed that's supposedly a GPV. 
* `subgroup`
    * The corresponding subgroup.
* `n`
    * The offset in the set of all GPVs. 

## breed2warts

`breed2warts (breed, subgroup = None)`

Converts a breed to a wart notation. 

* `breed`
    * The subgroup breed to be converted. 
* `subgroup`
    * The corresponding subgroup.

## warts2breed

`warts2breed (warts, subgroup)`

Converts a wart notation to a breed

* `warts`
    * The wart notation string. 
* `subgroup`
    * The corresponding subgroup. 

## et_construct

`et_construct (et_list, subgroup)`

Constructs a temperament from equal temperaments. 

* `et_list`
    * The equal temperament list in wart notation. 
* `subgroup`
    * Subgroup for the equal temperament list. 

## et_sequence

`et_sequence (monzos = None, subgroup = None, ntype = "breed", norm = Norm (), inharmonic = False, cond = "error", pv = False, prog = True, threshold = 20, search_range = 1200)`

Finds the optimal GPV sequence for a temperament from its comma list. 

* `monzos`
    * The commas in monzo matrix (an array of column vectors) to be tempered out. 
    * Default means **JI**. 
* `subgroup`
    * Subgroup to be considered. 
    * Default means prime limits. 
    * \* At least one of the above must be specified, for the script to know the dimensionality. 
* `ntype`
    * Averaging normalizer. See [#Temperament.temperament_measures](#temperamenttemperament_measures). 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * Whether, for subgroup temperaments, to treat the subgroup basis elements as if they were primes. 
* `cond`
    * Condition on which the sequence is generated. Choose from `"error"`, `"badness"`/`"simple badness"`, `"logflat badness"`, or `"none"`. 
* `pv`
    * Whether to only consider patent vals.
* `prog`
    * Whether to update the threshold on iteration. 
* `threshold`
    * Temperaments whose metric fails to reach this value will not be shown.
* `search_range`
    * Specifies the upper bound where to stop searching. 

## is_monotonic

`is_monotonic (breed, monzos, show = False)`

Checks if a breed is monotonic with respect to a set of intervals. 

* `breed`
    * The breed in question. 
* `monzos`
    * The monzo matrix (an array of column vectors) representing the intervals. 
* `show`
    * Displays the number of steps the intervals are mapped to. Default is `False`. 

# te_lattice

Not fully functional yet. Currently able to find the complexity spectrum from the temperament map. 

Support for subgroup temperaments is limited. 

Requires `te_common` and `te_temperament_measures`. 

## TemperamentLattice

`class Temperament (breeds, subgroup = None, *, normalize = True, saturate = True)`

Specialized regular temperament profile. 

* `breeds`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `subgroup`
    * Subgroup to be considered. 
* `normalize`
    * Whether to normalize the mapping. 
    * Overrides `saturate`. **(changed in v1.21.0)**
* `saturate`
    * Whether to saturate the mapping. 
    * Has no effects if `normalize` is `False`. **(changed in v1.21.0)**

### Properties

* `mapping`
    * Subgroup (domain-to-kernel) mapping matrix.
* `subgroup`
    * Subgroup being considered. 

### Methods

* [TemperamentLattice.temperamental_norm](#temperamentlatticetemperamental_norm)
* [TemperamentLattice.temperamental_complexity_spectrum](#temperamentlatticetemperamental_complexity_spectrum)

### TemperamentLattice.temperamental_norm

`TemperamentLattice.temperamental_norm (monzo, norm = Norm (), oe = False, show = True)`

Shows the temperamental norm of an interval. 

### TemperamentLattice.temperamental_complexity_spectrum

`TemperamentLattice.temperamental_complexity_spectrum (monzos, norm = Norm (), oe = True)`

Shows the complexity spectrum of a temperament. 

## diamond_monzos_gen

`diamond_monzos_gen (limit, eq = None, excl = [], comp = True, sort = None)`

Generates a monzo matrix for a tonality diamond. 

* `limit`
    * The limit of the tonality diamond. 
* `eq`
    * The equave. 
* `excl`
    * A list of harmonics to be excluded. 
* `comp`
    * Whether to include equave complements. 
* `sort`
    * Only `"size"` for now, which sorts the result by interval size. 
