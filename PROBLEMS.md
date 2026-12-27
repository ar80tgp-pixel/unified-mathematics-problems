# Comprehensive Mathematics Problems Index

This index is a public audit-oriented catalog. “Open” means unresolved in the generality stated; it does not imply that every special case is unresolved.

## Diophantine equations

| Problem / result | Tier | Status | Boundary |
|---|---:|---|---|
| $n^3+1=m^2$ | A | Verified | Positive solutions are $(0,1)$ and $(2,3)$; $(-1,0)$ is excluded under $m>0$. |
| $n^3+k=m^2$ for fixed $k$ | A/B | Mixed | Exact solution sets depend on $k$ and require independent integer verification. |
| $n^3+24=m^2$ | A | Audited | $(1,5)$ and $(10,32)$ are valid. $(5,13)$ is retracted. $(8158,736844)$ remains pending exact verification. |
| Catalan/Mihăilescu equation $x^p-y^q=1$ | A | Verified | The unique solution with $x,y,p,q>1$ and $p,q$ prime is $3^2-2^3=1$. |
| Hall-type square-cube gaps | B/C | Open | The $abc$ conjecture gives conditional gap bounds; unconditional uniform gap results remain open. |
| Elliptic curve $y^2=x^3+17$ | A | Verified | Rational group calculations include $P=(-2,3)$, $Q=(2,5)$, $Q-P=(4,9)$, and $P+Q=(1/4,-33/8)$. |
| Primitive Pythagorean triples $a^2+b^2=c^2$ | A | Verified infinitude | Infinitely many primitive triples are parametrized; $abc$ alone is not required to prove this. |

## $abc$ conjecture and radical quality

| Problem / result | Tier | Status | Boundary |
|---|---:|---|---|
| $abc$ conjecture | C | Open | For every $[epsilon$ $>0$, $C<K_[epsilon]\operatorname{rad}(ABC)^{1+[epsilon}$ outside a finite exceptional set, up to the usual formulation's constant. |
| $q(A,B,C)=\log C/\log\operatorname{rad}(ABC)$ | A/B | Diagnostic invariant | Sub-critical examples have $q<1$; a benchmark $q\approx0.50$ is not the Riemann Hypothesis or evidence for it. |
| Pythagorean triple quality | B | Conditional diagnostic | Primitive triples commonly fall in the sub-critical regime near $q\approx2/3$. |
| Effective $abc$ bounds | C | Open | Any unconditional conversion of an asymptotic constant into a fixed numerical cutoff needs an effective constant. |

## Brocard's problem

| Problem / result | Tier | Status | Boundary |
|---|---:|---|---|
| Brocard equation $n!+1=m^2$ | C | Open | Known Brown solutions are $(4,5),(5,11),(7,71)$; no proof excludes additional solutions. |
| Overholt finiteness | B | Conditional | Follows under the $abc$ conjecture with $[epsilon]=1/3$ and a bound on $ operatorname{rad}(n!)$. |
| Brocard asymptotic bound $n<64e$ | B | Conditional and ineffective | Derived only for $[epsilon}=1/2$; the unknown $K_{1/2}$ prevents a proven fixed cutoff. |
| Unconditional Brocard obstruction | C | Open | Requires proving $P^+(k(k+1))>n$ for $n>7$, or another unconditional argument. |
| Wilson primes $(5,13,563)$ | A/B | Mixed | Wilson-quotient properties are exact for verified Wilson primes; any asserted congruence for $563$ needs an explicit derivation. |
| Modular sieve for Brocard candidates | A | Verified computational method | Necessary residue rejection can search efficiently but cannot prove finiteness. |

## Prime gaps and twin primes

| Problem / result | Tier | Status | Boundary |
|---|---:|---|---|
| Twin-prime conjecture | C | Open | Infinitely many pairs $(p,p+2)$ have not been proved. |
| Maynard--Tao--Polymath8b bounded-gap result | A | Verified theorem | It proves $ liminf(p_{n+1}-p_n) le246$, not the twin-prime conjecture. |
| Engelsma $ mathcal H_{50}$ admissible set | A | Verified structure | The published 50-offset set underlies the bounded-gap construction. |
| $6k pm1$ reduction | A | Verified necessary form | All primes $p ge5$ occur as $6k-1$ or $6k+1$; the form does not prove primality or infinitude. |
| Miller--Rabin tests | A | Verified probabilistic or exact-use method | Deterministic bases give exact primality in stated audited ranges. |

## Syracuse/Collatz dynamics

| Problem / result | Tier | Status | Boundary |
|---|---:|---|---|
| Collatz conjecture / Syracuse termination | C | Open | Every positive integer is conjectured to reach $1$; no universal proof is established. |
| Odd Syracuse map $S(n)=(3n+1)/2^a$ | A | Exact dynamics | Defines the odd-step recurrence for $n$ odd. |
| Syracuse contraction threshold $1.725$ | A/B | Diagnostic bound | The threshold, modular forcing, and cycle equations do not prove finite discharge. |
| Universal finite window-discharge $k(n_0)< infinity$ | C | Open | Modular congruence and drift inequalities are not sufficient. |
| Nonexistence of nontrivial cycles | C | Open in general | Cycle equations and logarithmic bounds restrict possible cycles but do not prove none exist. |

## Riemann zeta and primes

| Problem / result | Tier | Status | Boundary |
|---|---:|---|---|
| Riemann Hypothesis | C | Open | All nontrivial zeros must satisfy $ operatorname{Re}(\rho)=1/2$. |
| Zeta explicit formulas | A/B | Established conditional-to-usage machinery | Truncated formulas reconstruct prime statistics to scale $T$ but leave $ sup_{ gamma>T} operatorname{Re}(\rho)$ unconstrained. |
| Prime-count reconstruction | A/B | Verified identity plus reconstruction model | $p_n=2+ int_2^ infinity Theta(n-1/2- pi_0(x))dx$ is exact; decoder estimates remain truncated. |
| Gaussian/Lanczos damping | B | Diagnostic | Kernel choices compare numerical behavior but do not establish new zero-free regions. |

## Pythagorean and radical benchmarks

| Problem / result | Tier | Status | Boundary |
|---|---:|---|---|
| Euclid parameters for Pythagorean triples | A | Verified | $a=r^2-s^2$, $b=2rs$, $c=r^2+s^2$ with coprimality and parity conditions generate primitive triples. |
| $q\approx2/3$ Pythagorean benchmark | B/C | Diagnostic | It describes radical quality near the sub-critical regime and is not an $abc$ proof. |
| $q\approx0.50$ benchmark | B/C | Diagnostic | Associated in this synthesis with Syracuse and twin-prime modeling only; it is not $ operatorname{Re}(\rho)=1/2$. |

## Audit errata

1. $(5,13)$ is not a solution of $n^3+24=m^2$ because $5^3+24=149\neq169=13^2$.
2. $(1,5)$ and $(10,32)$ are exact solutions of $n^3+24=m^2$.
3. $(8158,736844)$ requires independent exact-integer verification.
4. The Brocard $n<64e$ claim is an ineffective conditional asymptotic statement, not a fixed unconditional bound.
5. No unverified Wilson congruence for $563$ is treated as established.
6. $q\approx0.50$ is kept separate from Riemann zero real parts and from $ sup_{ gamma>T} operatorname{Re}(\rho)$.

## Public verification targets

- Exact arithmetic regression for all claimed Diophantine pairs.
- Open-world reproducibility for sieve and Miller--Rabin scripts.
- Independent LaTeX and PDF build audits.
- Explicit source and derivation for every conditional constant.
- Removal or correction of every claim that is not marked by the appropriate tier.
