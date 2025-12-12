**Commonwart** is a standard for wart notation, the shorthand notation for breeds with numbers and letters. 

Commonwart is, of course, created and maintained by FloraC, the author of this article. It is based on three independent implementations of wart notation: Graham Breed's Temperament Finder, Sintel's Temperament Calculator, and this wiki's subject – the Temperament Evaluator. Because this is a small project, the full specification is given right here.

----

**Specification – Commonwart**

A wart notation is a shorthand notation that uniquely identifies a breed, that is, an equal temperament val. A wart notation consists of an equal temperament number that is a positive integer, preceded by a wart prefix, and followed by a wart suffix. 

The wart prefix and wart suffix consist of lowercase letters of the ISO basic Latin alphabet, i.e. the modern English alphabet. These letters are called *wart letters*, with the *n*-th letter of the alphabet referring to the *n*-th prime number; Commonwart takes no stances on the limit of supported primes. Wart letters have different meanings in the prefix and suffix, detailed next. 

A wart prefix comprises a single wart letter which specifies the formal interval of equivalence (formal equave) of the breed. The *n*-th letter of the alphabet signifies that the formal equave is the *n*-th prime. If the formal equave is the first prime, i.e. octave, the wart prefix may be omitted, in which case the notation begins with the equal division number. 

The formal equave and the equal temperament number uniquely identify a patent val. A wart suffix, then, comprises zero to multiple wart letters to specify the deviations from the patent val. The *n*-th letter of the alphabet signifies that the *n*-th prime is being altered from the patent val, and the letter which appears *m* times refers to the (*m* + 1)-th most accurate mapping for that prime.

As the formal equave is pure in this process, using wart suffix to modify the map of this prime is ambiguous (and redundant anyway). Therefore, wart suffix must not be used to modify the map of the formal equave. 

----

Listed below are observed differences of each implementation from the specification as of December 2025. 

:ice_cube:: This feature concerns input. :octocat:: This feature concerns output. 

In the Temperament Finder: 
* :ice_cube::octocat: Wart letters are supported up to "o", the 15th prime (47). 
* :ice_cube::octocat: The wart letter "p" is used to make explicit that the number refers to the patent val, despite that "p" is logically the letter for the 16th prime (53). Combination of "p" and other wart letters is not allowed. 
* :ice_cube::octocat: The wart letter "q" and after refers to each non-prime basis element of composite/fractional subgroup, respectively and temporarily. 
* :ice_cube: If the wart prefix is omitted and the first element of the subgroup basis is not 2, the formal equave is *inferred* from the equal temperament number and the subgroup basis. For example, "13" of 3.5.7 would refer to ⟨13 19 23], whereas "25" of 3.5.7 would refer to ⟨40 58 70]. 
* :ice_cube: Wart suffix may be used to modify the map of the formal equave. The first appearance of the letter is interpreted as minus 1 step for that prime. For example, "12a" would refer to ⟨11 19 28 34]. 

In the Temperament Calculator: 
* :ice_cube: Wart prefix is not supported. Instead, the formal equave is derived from the first element of the subgroup basis. 
* :ice_cube: Wart letters are supported up to "o", the 15th prime (47). 
* :ice_cube: The wart letter "p" has no effects, despite that "p" is logically the letter for the 16th prime (53). "q" and after are reserved. 
* :ice_cube: Wart suffix may be used to modify the map of the formal equave. The first appearance of the letter is interpreted as minus 1 step for that prime. For example, "12a" would refer to ⟨11 19 28 34]. 

In the Temperament Evaluator: 
* :ice_cube::octocat: Wart letters are supported up to "x", the 24th prime (89). "y" and "z" are reserved. 
