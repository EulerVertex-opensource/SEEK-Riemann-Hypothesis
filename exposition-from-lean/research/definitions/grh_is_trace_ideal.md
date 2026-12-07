---
type: definition
title: "Trace-ideal predicate for a family of matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsTraceIdeal"
  module: "New.Selmer.RibetFirstOrder"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetFirstOrder.lean"
  lines: "67-71"
  statement_hash: "f7bc6742fff9"
  proof_hash: "08936db068c9"
---

## Statement

The trace-ideal condition requires a subalgebra to contain variable and characteristic-polynomial coefficient families, and a submodule to contain specified trace families.

Let $`O,A,L`$ be commutative rings with specified $`O`$-algebra structures on $`A`$ and $`L`$ and an $`A`$-algebra structure on $`L`$. Let $`Y,G,J,K`$ be arbitrary sets and $`\sigma`$ a finite set. Put $`R=(Y\to L[X_j\mid j\in J])`$, with pointwise operations. Let $`S`$ be an $`O`$-subalgebra of $`R`$ and $`\mathcal J`$ an $`S`$-submodule of $`R`$, with the action given by pointwise multiplication. Fix
```math
u:Y\to G\to\mathrm{Mat}_{\sigma}(A),\qquad p\in O,\qquad \tau,\varphi:K\to G,\qquad k:K\to J,\qquad \varepsilon:J\to O[T].
```
Here the matrix family is denoted by $`u`$. Write $`\iota:A\to L`$ for the specified algebra map, $`C:L\to L[X_j\mid j\in J]`$ for the constant-polynomial map, and $`\chi_M(T)=\det(TI-M)`$. We say that $`(S,\mathcal J)`$ is a trace ideal for $`(u,p,\tau,\varphi,k,\varepsilon)`$ if
```math
\begin{aligned}
&(S,\mathcal J)\text{ is a trace ideal for }(u,p,\tau,\varphi,k,\varepsilon)\iff\\
&\quad \bigl(\forall j\in J,\ (x\mapsto X_j)\in S\bigr)\\
&\quad {}\land\bigl(\forall g\in G\ \forall r\in\mathbb N,\ (x\mapsto C(\iota([T^r]\chi_{u(x,g)})))\in S\bigr)\\
&\quad {}\land\Bigl(\forall g\in G,\ (x\mapsto C(\iota(p\cdot\mathrm{tr}(u(x,g)))))\in\mathcal J\\
&\qquad {}\land\ \forall i\in K,\ \bigl(x\mapsto
 C(\iota(\mathrm{tr}((u(x,\tau(i))-I)u(x,g))))\\
&\hspace{100pt}{}-X_{k(i)}C(\iota(\mathrm{tr}(q_i(u(x,\varphi(i)))u(x,g))))\bigr)\in\mathcal J\Bigr),\\
&q_i(T)=(T-1)\varepsilon(k(i))(T)\in O[T].
\end{aligned}
```
All displayed families have domain $`Y`$. Here $`I`$ is the identity matrix, $`p\cdot a`$ is the product of $`a`$ with the image of $`p`$ in $`A`$ under the structure map $`O\to A`$, and evaluation of $`q(T)=\sum_r a_rT^r\in O[T]`$ at a matrix $`M`$ means
```math
q(M)=\sum_r\bigl(a_rI\bigr)M^r,
```
with $`a_r`$ mapped to $`A`$ by the structure map.
The univariate indeterminate $`T`$ is distinct from the multivariate variables $`X_j`$. No group structure on $`G`$, multiplicativity of $`u`$, nonzero condition on $`p`$, or compatibility between $`O\to L`$ and $`O\to A\to L`$ is required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetFirstOrder.lean#L67-L71)

```lean
def IsTraceIdeal {A K} [CommRing A] [Algebra O A] [Algebra A L] (u : Y → G → Matrix σ σ A) (p :
  O) (τ φ : K → G) (k : K → J) (ε : J → O[X]) := (∀ j, (fun _ ↦ .X j) ∈ S) ∧ (∀ g k,
  (fun x ↦ .C (algebraMap A L ((u x g).charpoly.coeff k))) ∈ S) ∧ ∀ g, (fun x ↦ .C (algebraMap A L
  (p • (u x g).trace))) ∈ 𝒥 ∧ ∀ i, (fun x ↦ .C (algebraMap A L ((u x (τ i) - 1) * u x g).trace) - .X
  (k i) * .C (algebraMap A L (((.X - 1) * ε (k i)).aeval (u x (φ i)) * u x g).trace)) ∈ 𝒥
```
