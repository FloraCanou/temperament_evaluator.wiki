Technical reference for **Temperament Evaluator v2.0.0**. 

This version was developed and tested on **Python v3.14.7**, **SciPy v1.18.1**, **SymPy v1.14.0**, and **tqdm v4.70.1**. 

**No AI was used** in the development of this library and its documentation. 

# te_common

Common infrastructure. Required by virtually all subsequent modules. 

## Constants

* `AXIS.ROW`
    * 0
* `AXIS.COL`
    * 1
* `LIMIT.MAX_DIGITS`
    * 24
* `PRIME_LIST_LEN`
    * 24
* `PRIME_LIST`
    * [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89]
* `SCALAR.OCTAVE`
    * 1
* `SCALAR.CENT`
    * 1200

## Ratio

`class Ratio (fractions.Fraction)`

Ratio in fraction. Inherits native Python Fraction class. 

### Properties

* `Ratio.num`
    * The numerator. 
* `Ratio.den`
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

`Ratio.from_string (s)` **(deprecated since v2.0.0)**

Creates a ratio from a string. Deprecated since v2.0.0 as string can be entered directly now. 

* `s`
    * String representation of the ratio. 

### Ratio.from_tuple

`Ratio.from_tuple (t)`

Creates a ratio from a list/tuple.

* `t`
    * List/tuple representation of the ratio. 

### Ratio.value

`Ratio.value ()` **(deprecated sinve v2.0.0)**

Returns the value of the ratio as a float. Deprecated since v2.0.0 as conversion is now trivial. 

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
    * Whether to normalize the mapping. Default is `True`. 
    * Overrides `saturate`. **(changed in v1.21.0)**
* `saturate`
    * Whether to saturate the mapping. Default is `False`. 
    * Has no effects if `normalize` is `False`. **(changed in v1.21.0)**

### Properties

* `Subgroup.basis_matrix`
    * The basis matrix. 

### Methods

* [Subgroup.from_ratios](#subgroupfrom_ratios)
* [Subgroup.to_ratios](#subgroupto_ratios)
* [Subgroup.cokernel_basis](#subgroupcokernel_basis)
* [Subgroup.cokernel](#subgroupcokernel)
* [Subgroup.just_tuning_map](#subgroupjust_tuning_map)
* [Subgroup.is_prime](#subgroupis_prime)
* [Subgroup.is_power](#subgroupis_power)
* [Subgroup.is_prime_power](#subgroupis_prime_power)
* [Subgroup.minimal_prime_subgroup](#subgroupminimal_prime_subgroup)
* [Subgroup.reconstruct](#subgroupreconstruct)
* [Subgroup.represent](#subgrouprepresent)
* [Subgroup.restrict](#subgrouprestrict)
* [Subgroup.basis_matrix_to](#subgroupbasis_matrix_to)
* [Subgroup.index](#subgroupindex)

### Subgroup.from_ratios

`Subgroup.from_ratios (ratios, *, normalize = True, saturate = False)`

Constructs a subgroup from a list of ratios. 

* `ratios`
    * the list of ratios. 
* `normalize` **(added since v1.22.0)**
    * Whether to normalize the mapping. Default is `True`. 
    * Overrides `saturate`. 
* `saturate` **(added since v1.22.0)**
    * Whether to saturate the mapping. Default is `False`. 
    * Has no effects if `normalize` is `False`. 

### Subgroup.to_ratios

`Subgroup.to_ratios (evaluate = False)`

Returns a list of ratios in Ratio objects or floats. 

* `evaluate`
    * If set to `True`, returns floats; otherwise returns Ratio objects. 

### Subgroup.cokernel_basis

`Subgroup.cokernel_basis ()` **(added since v2.0.0)**

Returns a basis matrix for the cokernel. Note that trailing zeros in the basis matrix has an effect here. Alias: `Subgroup.cokernel`. 

### Subgroup.cokernel

`Subgroup.cokernel ()` **(added since v2.0.0)**

Alias of [Subgroup.cokernel_basis](#subgroupcokernel_basis). 

### Subgroup.just_tuning_map

`Subgroup.just_tuning_map (scalar = SCALAR.OCTAVE)`

Returns the just tuning map. 

* `scalar`
    * Scales the map. Default is `SCALAR.OCTAVE`, so the map is in octaves. 

### Subgroup.is_prime

`Subgroup.is_prime ()`

Returns whether the subgroup has a basis of only primes. 

### Subgroup.is_power

`Subgroup.is_power ()` **(renamed in v2.0.0, from Subgroup.is_prime_power)**

Returns whether the subgroup has a basis of only primes and/or their powers. 

### Subgroup.is_prime_power

`Subgroup.is_prime_power ()` **(deprecated since v2.0.0)**

Alias of [Subgroup.is_power](#subgroupis_power). Deprecated since v2.0.0. 

### Subgroup.minimal_prime_subgroup

`Subgroup.minimal_prime_subgroup ()`

Returns the smallest prime subgroup that contains this subgroup. 

### Subgroup.reconstruct

`Subgroup.reconstruct (subgroup_monzos)`

Reconstructs a subgroup monzo matrix in terms of JI. Vector/matrix in vector/matrix out, but the length is cast to fit the subgroup's length. Inverse of [Subgroup.represent](#subgrouprepresent). 

* `subgroup_monzos`
    * The monzo vector/matrix in terms of the subgroup. 

### Subgroup.represent

`Subgroup.represent (monzos)`

Represents a monzo matrix in terms of the subgroup. Vector/matrix in vector/matrix out, but the length is cast to fit the subgroup's length. Inverse of [Subgroup.reconstruct](#subgroupreconstruct). 

* `monzos`
    * The monzo vector/matrix in terms of JI. 

### Subgroup.restrict

`Subgroup.restrict (breeds)`

Restricts a breed matrix to the subgroup. Vector/matrix in vector/matrix out, but the length is cast to fit the subgroup's length. 

* `monzos`
    * The breed vector/matrix. 

### Subgroup.basis_matrix_to

`Subgroup.basis_matrix_to (other)` **(deprecated since v2.0.0)**

Returns the basis matrix with respect to another subgroup. Displaced by `relative_basis_matrix` since v2.0.0. 

* `other`
    * The other subgroup. 

### Subgroup.index

`Subgroup.index (other = None)` **(deprecated since v2.0.0)**

Returns what fraction the subgroup is to another subgroup. Defaults to the minimal prime subgroup if not specified. Displaced by relative_index since v2.0.0. 

* `other` **(added since v1.19.0)**
    * The other subgroup. 

## Norm

`class Norm (wtype = None, wmode = 1, wstrength = 1, skew = 0, order = 2)`

Parametric Tenney–Wilson norm profile for the tuning space. See [Parametric Tenney–Wilson norm](https://github.com/FloraCanou/temperament_evaluator/wiki/Parametric-Tenney%E2%80%93Wilson-norm) for how it works. 

* `wtype`
    * Presets for the weight. Overrides `wmode` and `wstrength`. Choose from `"tenney"`, `"equilateral"`, and `"wilson"`/`"benedetti"`. Default is empty. 
* `wmode`
    * Mode of the weight. Default is `1`. 
* `wstrength`
    * Strength of the weight. Default is `1`. 
* `skew`
    * Skew, Mike Battaglia's *k*. Default is `0`, meaning no skew. For **Weil**, use `1`. 
* `order`
    * Order. Default is `2`, meaning **Euclidean**. For **XOP tuning**, use `np.inf`. 

> [!NOTE]
> Skew only works with Euclidean norms as of now.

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
    * Defaults to prime limits. **(changed in v1.22.0)**

### Norm.interval_transform

`interval_transform (subgroup_intervals, subgroup = None)`

Returns the interval-space transform of some intervals in a subgroup **inharmonically**. 

* `subgroup_intervals`
    * The subgroup-interval matrix to be transformed. 
* `subgroup`
    * Subgroup for the subgroup-interval matrix. 
    * Defaults to prime limits. **(changed in v1.22.0)**

## relative_basis_matrix

`relative_basis_matrix (subgroup1, subgroup2 = None)` **(added since v2.0.0)**

Returns the basis matrix of the first subgroup with respect to the other subgroup. Defaults to the minimal prime subgroup if not specified. Otherwise equivalent to `subgroup2.represent (subgroup1.basis_matrix)`. 

* `subgroup1`
    * The first subgroup. 
* `subgroup2`
    * The other subgroup. 
    * Defaults to the minimal prime subgroup. 

## relative_index

`relative_index (subgroup1, subgroup2 = None)` **(added since v2.0.0)**

Returns what fraction the first subgroup is to the other subgroup. Defaults to the minimal prime subgroup if not specified. **1**: it's a formally prime subgroup; **inf**: it's a degenerate subgroup. Used to validate temperament complexity and badness. 

* `subgroup1`
    * The first subgroup. 
* `subgroup2`
    * The other subgroup. 
    * Defaults to the minimal prime subgroup. 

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

`monzo2ratio (monzo, *, subgroup = None)`

Converts a monzo to a ratio.

* `monzo`
    * The monzo to be converted. 
* `subgroup` **(deprecated since v2.0.0)**
    * Subgroup for the monzo. 

## ratio2monzo

`ratio2monzo (ratio, *, subgroup = None)`

Converts a ratio to a monzo.

* `ratio`
    * The ratio to be converted. 
* `subgroup` **(deprecated since v2.0.0)**
    * Subgroup for the monzo. 

## breeds2mp

`breeds2mp (subgroup_breeds, subgroup)`

Converts an array of breeds in a subgroup to the corresponding array of breeds in the minimal prime subgroup. 

* `subgroup_breeds`
    * The subgroup-breed matrix to be converted. 
* `subgroup`
    * Subgroup for the subgroup-breed matrix. 

# te_optimizer

Optimizes tunings. Custom norm profile, constraints and destretch are supported. 

Requires `te_common`. 

> [!TIP]
> We recommend to use [Temperament.tune](#temperamenttune) instead, which has a more accessible interface.

## wrapper_main

`wrapper_main (breeds, target = None, norm = Norm (), inharmonic = False, constraint = None, destretch = None, show = True)`

Returns and displays the optimal generator tuning map, tempered tuning map, and error map in cents for a temperament. 

### Parameters

* `breeds`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `target`
    * Subgroup to be considered. Defaults to prime limits. 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * Whether, for subgroup temperaments, to treat the subgroup basis elements as if they were primes. 
* `constraint`
    * Subgroup to be contrained to pure. Defaults to empty. 
* `destretch`
    * Ratio to be destretched to pure. Defaults to empty. 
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

#### Parameters

* `breeds`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `target`
    * Subgroup to be considered. Defaults to prime limits. 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * Whether, for subgroup temperaments, to treat the subgroup basis elements as if they were primes. 
* `constraint`
    * Subgroup to be contrained to pure. Defaults to empty. 
* `destretch`
    * Ratio to be destretched to pure. Defaults to empty. 
* `show`
    * Whether to display the result. 

# te_temperament_measures

Analyses tunings and computes temperament measures. 

Requires `te_common`, `te_optimizer`, and optionally `te_symbolic`. 

## Temperament

`class Temperament (domain, kernel, *, normalize = True, saturate = True)` **(changed in v2.0.0)**

Regular temperament profile. 

* `domain`
    * Subgroup to be considered. 
* `kernel`
    * Subgroup to be tempered out. 
* `normalize`
    * Whether to normalize the domain and kernel. 
    * Overrides `saturate`. 
* `saturate`
    * Whether to saturate the kernel with respect to the domain. 
    * Has no effects if `normalize` is `False`. 

### Properties

* `Temperament.domain`
    * Subgroup being considered. 
* `Temperament.kernel`
    * Subgroup being tempered out. 
* `Temperament.mapping`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `Temperament.comma_basis`
    * Subgroup (kernel-to-domain) comma basis matrix. 

### Methods

* [Temperament.from_mapping](#temperamentfrom_mapping)
* [Temperament.from_comma_basis](#temperamentfrom_comma_basis)
* [Temperament.from_comma_space](#temperamentfrom_comma_space)
* [Temperament.form](#temperamentform)
* [Temperament.tune](#temperamenttune)
* [Temperament.wedgie](#temperamentwedgie)
* [Temperament.temperament_measures](#temperamenttemperament_measures)

### Temperament.from_mapping

Constructs a temperament from subgroup (domain-to-kernel) mapping. 

`Temperament.from_mapping (mapping, domain = None)` **(added since v2.0.0)**

* `mapping`
    * Subgroup (domain-to-kernel) mapping matrix. 
* `domain`
    * Subgroup to be considered. Defaults to prime limits. 

### Temperament.from_comma_basis

Constructs a temperament from subgroup (kernel-to-domain) comma basis. 

`Temperament.from_comma_basis (comma_basis, domain = None)` **(added since v2.0.0)**

* `comma_basis`
    * Subgroup (kernel-to-domain) comma basis. 
* `domain`
    * Subgroup to be considered. Defaults to prime limits. 

### Temperament.from_comma_space

`Temperament.from_comma_space (commas, target = None)` **(deprecated since v2.0.0)**

Constructs a temperament from its comma space (kernel). Deprecated since v2.0.0. Construct the temperament directly. 

* `commas`
    * Subgroup to be tempered out. 
* `target`
    * Subgroup to be considered. Defaults to prime limits. 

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
    * Subgroup to be constrained to pure. Default is empty. 
* `destretch`
    * Ratio to be destretched to pure. Default is empty. 
* `ftype`
    * Renormalized form to tune the temperament in. See [#Temperament.form](#temperamentform). Default is empty. 

### Temperament.wedgie

`Temperament.wedgie (norm = Norm (wmode = 0, wstrength = 0), show = True)`

Returns and displays the wedgie for the temperament. Similar to [breeds2wedgie](#breeds2wedgie) but supports transformation, useful for computational purposes. 

* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `show`
    * Whether to display the result. Default is `True`. 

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
    * Scales the error. Default is `1200` (cents).
* `badness_scale`
    * Scales the badness. Default is `1` (octaves). 

## breeds2wedgie

`breeds2wedgie (breeds)`

Takes a mapping, returns the corresponding wedgie. Use [Temperament.wedgie](#Temperamentwedgie) if you need transformation. 

* `breeds`
    * Mapping of the temperament to be converted. 

## wedgie2breeds

`wedgie2breeds (wedgie)

Takes a wedgie, returns the corresponding mapping if decomposable, or `None` otherwise. Gene Ward Smith's algorithm.

* `wedgie`
    * Wedgie of the temperament to be converted. 

# te_equal

Tools related to equal temperaments. Example usages: 
* To construct higher-rank temperaments using equal temperaments. 
* To find the GPVs for a temperament. 

Requires `te_common`, `te_optimizer`, and `te_temperament_measures`. 

## is_gpv

`is_gpv (breed, subgroup = None)`

Checks if a breed is a generalized patent val (GPV) on a subgroup. 

### Parameters

* `breed`
    * The breed in question. 
* `subgroup`
    * Subgroup for the breed. 

## is_pv

Checks if a breed is a patent val (PV) on a subgroup. 

### Parameters

* `breed`
    * The breed in question. 
* `subgroup`
    * Subgroup for the breed. 

## gpv_roll_recursive

`gpv_roll_recursive (breed, subgroup = None, n = 1)`

Finds the *n*-th next GPV for a GPV. 

### Parameters

* `breed`
    * The breed that's supposedly a GPV. 
* `subgroup`
    * Subgroup for the breed. 
* `n`
    * The offset in the set of all GPVs. Default is `1`. 

## breed2warts

`breed2warts (breed, subgroup = None)`

Converts a breed to a wart notation. 

### Parameters

* `breed`
    * The breed to be converted. 
* `subgroup`
    * Subgroup for the breed. 

## warts2breed

`warts2breed (warts, subgroup)`

Converts a wart notation to a breed

### Parameters

* `warts`
    * The wart notation string. 
* `subgroup`
    * Subgroup for the wart notation. 

## et_construct

`et_construct (et_list, subgroup)`

Constructs a temperament from equal temperaments. 

### Parameters

* `et_list`
    * The equal temperament list in wart notation. 
* `subgroup`
    * Subgroup for the equal temperament list. 

## et_sequence

`et_sequence (monzos = None, subgroup = None, ntype = "breed", norm = Norm (), inharmonic = False, cond = "error", pv = False, prog = True, threshold = 20, search_range = 1200)`

Finds the optimal GPV sequence for a temperament from its comma list. 

### Parameters

* `monzos`
    * The commas in monzo matrix (an array of column vectors) to be tempered out. Default is empty, implying **JI**. 
* `subgroup`
    * Custom subgroup of the val. Default is prime limits. 
    * \* At least one of the above must be specified, for the script to know the dimensionality. 
* `ntype`
    * Averaging normalizer. See [#Temperament.temperament_measures](#temperamenttemperament_measures). 
* `norm`
    * Norm profile for the tuning space. See [#Norm](#norm). 
* `inharmonic`
    * If set to `True`, for subgroup temperaments, the subgroup basis will be treated as if they were primes. Default is `False`. 
* `cond`
    * Condition on which the sequence is generated. Choose from `"error"`, `"badness"`/`"simple badness"`, `"logflat badness"`, or `"none"`. Default is `"error"`. 
* `pv`
    * If set to `True`, only patent vals will be considered. Default is `False`. 
* `prog`
    * If set to `True`, threshold will be updated on iteration. Default is `True`. 
* `threshold`
    * Temperaments failing this will not be shown. Default is `20`. 
* `search_range`
    * Specifies the upper bound where to stop searching. Default is `1200`. 

## is_monotonic

`is_monotonic (breed, monzos, show = False)`

Checks if a breed is monotonic with respect to a set of intervals. 

### Parameters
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

### Parameters

* `breeds`
    * Mapping of the temperament. 
* `subgroup`
    * Custom subgroup of the temperament. 
* `normalize`
    * Whether to normalize the mapping. Default is `True`. 
    * Overrides `saturate`. **(changed in v1.21.0)**
* `saturate`
    * Whether to saturate the mapping. Default is `True`. 
    * Has no effects if `normalize` is `False`. **(changed in v1.21.0)**

### Methods

* [TemperamentLattice.temperamental_norm](#temperamentlatticetemperamental_norm)
* [TemperamentLattice.temperamental_complexity_spectrum](#temperamentlatticetemperamental_complexity_spectrum)

### TemperamentLattice.temperamental_norm

`temperamental_norm (monzo, norm = Norm (), oe = False, show = True)`

Shows the temperamental complexity of an interval

### TemperamentLattice.temperamental_complexity_spectrum

`temperamental_complexity_spectrum (monzos, norm = Norm (), oe = True)`

Shows the complexity spectrum of a temperament. 

## diamond_monzos_gen

`diamond_monzos_gen (limit, eq = None, excl = [], comp = True, sort = None)`

Generates a monzo matrix for a tonality diamond. 

### Parameters

* `limit`
    * The limit of the tonality diamond. 
* `eq`
    * The equave. Default is empty. 
* `excl`
    * A list of harmonics to be excluded. Default is an empty list. 
* `comp`
    * If set to `True`, equave complements will be included. Default is `True`. 
* `sort`
    * Only `"size"` for now, which sorts the result by interval size. Default is empty. 
