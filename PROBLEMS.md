# Public Mathematics Problems Index

This catalog separates established results (Tier A), conditional reductions (Tier B), and open or exploratory claims (Tier C).

## Diophantine equations

| Problem or result | Tier | Status and boundary |
|---|---|---|
| $n^3+1=m^2$ | A | The positive solutions are $(0,1)$ and $(2,3)$. |
| $n^3+k=m^2$ | A/B | Exact solution sets depend on $k$. Candidate solutions require independent integer verification. |
| $n^3+24=m^2$ | A | $(1,5)$ and $(10,32)$ are verified. $(5,13)$ is retracted. $(8158,736844)$ remains pending independent verification. |
| $x^p-y^q=1$ | A | Mihailescu's theorem proves the unique solution $3^2-2^3=1$ under the standard conditions. |
| Hall-type square-cube gaps | B/C | $abc$ gives conditional bounds. Uniform unconditional gap bounds remain open. |
| $y^2=x^3+17$ | A | Exact rational-point calculations include $P=(-2,3)$, $Q=(2,5)$, $Q-P=(4,9)$, and $P+Q=(1/4,-33/8)$. |
| Primitive Pythagorean triples | A | Euclid's parametrization proves infinitude. $abc$ is not needed for this result. |

## $abc$ conjecture and radical quality

| Problem or result | Tier | Status and boundary |
|---|---|---|
| $abc$ conjecture | C | Open. For every $\epsilon>0$, an effective or ineffective exceptional set formulation relates $C$ to $K_\epsilon\operatorname{rad}(ABC)^{1+\epsilon}$. |
| $q(A,B,C)=\log C/\log\operatorname{rad}(ABC)$ | A/B | A logarithmic quality invariant. Sub-critical values satisfy $q<1$ but do not prove a conjecture. |
| Pythagorean quality near $2/3$ | B | A diagnostic observation for primitive triples, not an $abc$ proof. |
| $q\approx0.50$ benchmark | B/C | A diagnostic benchmark. It is not evidence for the Riemann Hypothesis and is not $\operatorname{Re}(\rho)=1/2$. |
| Effective $abc$ constants | C | Open or formulation-dependent. An asymptotic constant cannot generally become a fixed numerical cutoff without an effective value. |

## Brocard's problem

| Problem or result | Tier | Status and boundary |
|---|---|---|
| $n!+1=m^2$ | C | Open. Known Brown solutions are $(4,5),(5,11),(7,71)$; no unconditional result excludes additional solutions. |
| $n<64e$ under $abc$ | B | Ineffective asymptotic bound for sufficiently large $n$. The unknown $K_{1/2}$ prevents a proven fixed cutoff. |
| Overholt finiteness under $abc$ | B | Conditional finiteness with $abc$ and $[epsilon]=1/3$. It is not an unconditional proof. |
| Unconditional Brocard obstruction | C | Requires proving $P^+(k(k+1))>n$ for $n>7$, or another unconditional argument. |
| Dyadic splitting | A | For $n!+1=(2k+1)^2$, the $2$-adic valuation and odd prime factors split across $k$ and $k+1$. |
| Wilson primes | A/B | $5$ and $13$ are established Wilson primes. Any congruence for $563$ must have an explicit derivation before use. |

## Prime gaps and twin primes

| Problem or result | Tier | Status and boundary |
|---|---|---|
| Twin-prime conjecture | C | Open: infinitely many pairs $(p,p+2)$ have not been proved. |
| Maynard-Tao-Polymath8b | A | It proves $liminf_{n\to\infty}(p_{n+1}-p_n)le246$; it does not prove twin primes. |
| Engelsma $\mathcal{H}_{50}$ | A | The 50-offset admissible set underlies the bounded-gap construction. |
| $6k\pm1$ reduction | A | Every prime $p\ge5$ has this form, but the form is necessary rather than sufficient and does not prove infinitude. |
| $4k\pm1$ as a prime filter | A | It fails because composite numbers such as $9$ and $15$ also occur. |
| Miller-Rabin audit | A | Deterministic bases give exact primality conclusions only within the stated verified range. |

## Syracuse/Collatz dynamics

| Problem or result | Tier | Status and boundary |
|---|---|---|
| Collatz conjecture | C | Open: every positive integer is conjectured to reach $1$. |
| Odd Syracuse map $S(n)=(3n+1)/2^a$ | A | Exact recurrence for odd $n$. |
| $1.725$ drift threshold | A/B | Restricts possible contraction arguments but does not prove universal finite discharge. |
| Universal $k(n_0)<\infty$ | C | Open. Modular forcing and cycle equations are insufficient by themselves. |
| Nonexistence of nontrivial cycles | C | Open in full generality. Cycle formulas restrict possible cycles but do not prove they cannot exist. |

## Riemann zeta and primes

| Problem or result | Tier | Status and boundary |
|---|---|---|
| Riemann Hypothesis | C | Open: all nontrivial zeros are conjectured to satisfy $operatorname{Re}(\rho)=1/2$. |
| Zeta explicit formulas | A/B | Established analytic machinery reconstructs prime statistics only to the chosen truncation scale $T$. |
| Prime reconstruction | A/B | $p_n=2+int_2^{infty}\Theta(n-1/2-pi_0(x))dx$ is exact; numerical decoders remain approximations. |
| Damping kernels | B | Gaussian and Lanczos damping are diagnostic tools, not proof mechanisms for RH. |
| $sup_{\gamma>T}operatorname{Re}(\rho)$ | B/C | Truncated localization does not determine zeros above $T$. |

## Errata and audit rules

1. $(5,13)$ is not a solution of $n^3+24=m^2$: $5^3+24=149\neq169=13^2$.
2. $(1,5)$ and $(10,32)$ are exact solutions of $n^3+24=m^2$.
3. $(8158,736844)$ requires independent exact-integer verification.
4. The Brocard $n<64e$ claim is conditional and ineffective, not an unconditional fixed cutoff.
5. No unverified Wilson congruence for $563$ is treated as established.
6. $q\approx0.50$ is separate from Riemann zero real parts and from $sup_{\gamma>T}operatorname{Re}(\rho)$.

## Contributions

Contributions should preserve the tier boundaries, cite derivations exactly, and add independent verification for numerical claims. No open problem should be labeled solved without a reproducible proof and peer-auditable test path.
