# Public Mathematics Problems Index

This catalog separates established results (Tier A), conditional reductions (Tier B), and open or exploratory claims (Tier C).

## Diophantine equations

| Problem or result | Tier | Status and boundary |
|---|---|---|
| n cubed plus 1 equals m squared | A | The positive solutions are (0,1) and (2,3). |
| n cubed plus k equals m squared | A/B | Exact solution sets depend on k. Candidate solutions require independent integer verification. |
| n cubed plus 24 equals m squared | A | (1,5) and (10,32) are verified. (5,13) is retracted. (8158,736844) remains pending independent verification. |
| x to the p minus y to the q equals 1 | A | Mihailescu's theorem proves the unique solution 3 squared minus 2 cubed equals 1 under the standard conditions. |
| Hall-type square-cube gaps | B/C | abc gives conditional bounds. Uniform unconditional gap bounds remain open. |
| y squared equals x cubed plus 17 | A | Exact rational-point calculations include P=(-2,3), Q=(2,5), Q-P=(4,9), and P+Q=(1/4,-33/8). |
| Primitive Pythagorean triples | A | Euclid's parametrization proves infinitude. abc is not needed for this result. |

## abc conjecture and radical quality

| Problem or result | Tier | Status and boundary |
|---|---|---|
| abc conjecture | C | Open. For every positive epsilon, formulations relate C to a constant times rad(ABC) to the power 1 plus epsilon, with finitely many exceptions or an explicitly bounded exceptional set. |
| q(A,B,C) = log(C) / log(rad(ABC)) | A/B | A logarithmic quality invariant. Sub-critical values satisfy q < 1 but do not prove a conjecture. |
| Pythagorean quality near 2/3 | B | A diagnostic observation for primitive triples, not an abc proof. |
| q approximately 0.50 benchmark | B/C | A diagnostic benchmark. It is not evidence for the Riemann Hypothesis and is not a statement that Riemann zeros have real part 1/2. |
| Effective abc constants | C | Open or formulation-dependent. An asymptotic constant cannot generally become a fixed numerical cutoff without an effective value. |

## Brocard's problem

| Problem or result | Tier | Status and boundary |
|---|---|---|
| n! plus 1 equals m squared | C | Open. Known Brown solutions are (4,5), (5,11), and (7,71); no unconditional result excludes additional solutions. |
| n less than 64e under abc | B | Ineffective asymptotic bound for sufficiently large n. The unknown K-sub-1/2 prevents a proven fixed cutoff. |
| Overholt finiteness under abc | B | Conditional finiteness with abc and epsilon = 1/3. It is not an unconditional proof. |
| Unconditional Brocard obstruction | C | Requires proving that the largest prime factor of k(k+1) exceeds n for n greater than 7, or another unconditional argument. |
| Dyadic splitting | A | For n!+1=(2k+1)^2, the 2-adic valuation and odd prime factors split across k and k+1. |
| Wilson primes | A/B | 5 and 13 are established Wilson primes. Any congruence for 563 requires an explicit derivation before use. |

## Prime gaps and twin primes

| Problem or result | Tier | Status and boundary |
|---|---|---|
| Twin-prime conjecture | C | Open: infinitely many pairs (p,p+2) have not been proved. |
| Maynard-Tao-Polymath8b | A | It proves bounded prime gaps at liminf no more than 246; it does not prove twin primes. |
| Engelsma H-sub-50 | A | The 50-offset admissible set underlies the bounded-gap construction. |
| 6k plus or minus 1 reduction | A | Every prime p at least 5 has this form, but the form is necessary rather than sufficient and does not prove infinitude. |
| 4k plus or minus 1 as a prime filter | A | It fails because composite numbers such as 9 and 15 also occur. |
| Miller-Rabin audit | A | Deterministic bases give exact primality conclusions only within the stated verified range. |

## Syracuse/Collatz dynamics

| Problem or result | Tier | Status and boundary |
|---|---|---|
| Collatz conjecture | C | Open: every positive integer is conjectured to reach 1. |
| Odd Syracuse map S(n)=(3n+1)/2^a | A | Exact recurrence for odd n. |
| 1.725 drift threshold | A/B | Restricts possible contraction arguments but does not prove universal finite discharge. |
| Universal finite window discharge | C | Open. Modular forcing and cycle equations are insufficient by themselves. |
| Nonexistence of nontrivial cycles | C | Open in full generality. Cycle formulas restrict possible cycles but do not prove they cannot exist. |

## Riemann zeta and primes

| Problem or result | Tier | Status and boundary |
|---|---|---|
| Riemann Hypothesis | C | Open: all nontrivial zeros are conjectured to have real part 1/2. |
| Zeta explicit formulas | A/B | Established analytic machinery reconstructs prime statistics only to the chosen truncation scale T. |
| Prime reconstruction | A/B | The exact Heaviside integral describes prime indexing; numerical decoders remain approximations. |
| Damping kernels | B | Gaussian and Lanczos damping are diagnostic tools, not proof mechanisms for RH. |
| Zeta localization above T | B/C | Truncated formulas do not determine zeros above T or the supremum of their real parts. |

## Errata and audit rules

1. (5,13) is not a solution of n cubed plus 24 equals m squared: 149 is not 169.
2. (1,5) and (10,32) are exact solutions of n cubed plus 24 equals m squared.
3. (8158,736844) requires independent exact-integer verification.
4. The Brocard n less than 64e claim is conditional and ineffective, not an unconditional fixed cutoff.
5. No unverified Wilson congruence for 563 is treated as established.
6. The q approximately 0.50 benchmark is separate from Riemann zero real parts and from zeta localization above T.

## Contributions

Contributions should preserve the tier boundaries, cite derivations exactly, and add independent verification for numerical claims. No open problem should be labeled solved without a reproducible proof and peer-auditable test path.
