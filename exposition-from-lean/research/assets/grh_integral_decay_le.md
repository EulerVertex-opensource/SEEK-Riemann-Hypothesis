---
type: lemma
title: "Integrability and a uniform bound for inverse powers of the operator norm"
status: draft
source:
  kind: note
depends_on: [grh_measure_ball_le_covering]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_decay_le"
  module: "Lib.DiscreteSeries.Haar.RegularRepL2"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/RegularRepL2.lean"
  lines: "66-72"
  statement_hash: "9c56f1f336b5"
  proof_hash: "bf9cee5b9414"
---

## Statement

Let $`I`$ be a nonempty finite set of cardinality $`N`$, and let $`J\in\mathbb C^{I\times I}`$ satisfy $`J^*=J`$ and $`J^2=1`$. Equip the matrix space with the operator norm induced by the Euclidean norm on $`\mathbb C^I`$, and write $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$. Let $`S`$ be a group with a topology and its Borel $`\sigma`$-algebra, and assume that every left and right translation on $`S`$ is measurable. Let $`\nu`$ be a right-invariant measure on $`S`$ that is finite on compact sets, and let $`j\colon S\to U(J)`$ be a group homomorphism that is a proper map. If $`c\in\mathbb N`$ satisfies $`8N^2< c`$, then for every $`y\in U(J)`$ the real-valued function $`s\mapsto (2/\|j(s)y\|)^c`$ is $`\nu`$-integrable and satisfies

```math
\int_S \left(\frac{2}{\|j(s)y\|}\right)^c\,d\nu(s)
\le 16^c\,\nu_{\mathbb R}\bigl(\{s\in S:\|j(s)-1\|\le 1\}\bigr).
```

Here $`1`$ denotes the identity matrix, and $`\nu_{\mathbb R}(E)`$ is the real-valued measure of $`E`$, which equals $`\nu(E)`$ viewed as a real number when $`\nu(E)<\infty`$ and is zero when $`\nu(E)=\infty`$.

## Proof

Fix $`y\in U(J)`$. Set $`u(s)=\|j(s)y\|`$, $`B=\{s\in S:\|j(s)-1\|\le 1\}`$, $`V=\nu(B)`$, and $`d=2N^2`$. For $`g\in U(J)`$ we have $`g^{-1}=Jg^*J`$. Since $`J`$ is unitary, $`\|g^{-1}\|=\|g\|`$. As $`I`$ is nonempty, $`1=\|1\|\le\|g^{-1}\|\,\|g\|=\|g\|^2`$. Taking $`g=j(s)y`$ gives $`u(s)\ge 1`$. Properness gives continuity of $`j`$. Multiplication by the fixed matrix $`y`$ and the operator norm are continuous, so $`u`$ is continuous and hence Borel measurable. The closed unit ball about $`1`$ in $`U(J)`$ is compact, since $`U(J)`$ is closed in the finite-dimensional matrix space. Its preimage $`B`$ under the proper map $`j`$ is compact, so $`V<\infty`$.

Fix $`R\ge 1`$, put $`f(s)=j(s)y`$ and $`A_R=\{s:u(s)\le R\}`$, and use the packing argument in the proof of the [covering bound for the measure of an operator-norm ball](grh_measure_ball_le_covering.md). Choose a maximal subset $`C\subseteq A_R`$ whose distinct elements have images under $`f`$ at distance at least $`1/R`$. The open matrix balls of radius $`1/(2R)`$ about these images are disjoint and lie in the ball of radius $`R+1/(2R)`$ about zero. Comparing their Lebesgue volumes in real dimension $`d`$ bounds the size of every finite subset of $`C`$ by $`(1+2R^2)^d\le(3R^2)^d`$. This also justifies the choice of $`C`$ by successive addition, since the process must terminate.

For each $`s\in A_R`$, maximality gives $`t\in C`$ with $`\|f(s)-f(t)\|<1/R`$. Since $`\|f(t)^{-1}\|=\|f(t)\|\le R`$, the identity $`j(st^{-1})-1=(f(s)-f(t))f(t)^{-1}`$ gives $`\|j(st^{-1})-1\|\le 1`$. Hence $`A_R\subseteq\bigcup_{t\in C}Bt`$. Each $`Bt`$ is the preimage of the Borel set $`B`$ under the measurable right translation $`s\mapsto st^{-1}`$ and has measure $`V`$ by right invariance. Finite subadditivity gives $`\nu(A_R)\le |C|V`$. Thus, in the extended nonnegative reals,

```math
\nu\bigl(\{s\in S:u(s)\le R\}\bigr)
\le (3R^2)^d\,V.
```

The Borel sets $`A_m`$ for integers $`m\ge 1`$ have finite measure by the covering bound and exhaust $`S`$, so $`\nu`$ is $`\sigma`$-finite. Since $`c>4d`$ and $`u(s)\ge 1`$, integration of $`cR^{-c-1}`$ from $`u(s)`$ to infinity gives
```math
u(s)^{-c}=\int_1^\infty cR^{-c-1}\mathbf{1}_{A_R}(s)\,dR.
```
The condition $`u(s)\le R`$ is measurable in $`(s,R)`$, so Tonelli's theorem applies to this nonnegative integrand. Writing the integrals first as nonnegative integrals and using the covering bound gives
```math
\begin{aligned}
\int_S u(s)^{-c}\,d\nu(s)
&=c\int_1^\infty R^{-c-1}\nu_{\mathbb R}(A_R)\,dR\\
&\le c\,3^d\nu_{\mathbb R}(B)\int_1^\infty R^{2d-c-1}\,dR
=\frac{c}{c-2d}\,3^d\nu_{\mathbb R}(B).
\end{aligned}
```
Here $`c-2d>c/2>0`$, so the bound is finite and at most $`3^{d+1}\nu_{\mathbb R}(B)`$. Thus the measurable function $`u^{-c}`$ is integrable, and its real integral satisfies the same bound. Because $`u(s)\ge 1`$ and $`c`$ is a natural number, $`u(s)^{-c}=1/u(s)^c`$. Consequently $`(2/u(s))^c=2^c u(s)^{-c}`$. Multiplying by the constant $`2^c`$ preserves integrability and multiplies the integral by $`2^c`$. Finally, $`c>4d`$ implies $`d+1\le c`$, so $`3^{d+1}\le 3^c\le 8^c`$. Since $`\nu_{\mathbb R}(B)\ge 0`$, the resulting bound is at most $`2^c8^c\nu_{\mathbb R}(B)=16^c\nu_{\mathbb R}(B)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/RegularRepL2.lean#L66-L72)

```lean
/-- Let j : S → U(J) be a proper group homomorphism, J a hermitian involution of size n ≥ 1, ν right
invariant, finite on compacts, c > 8n² natural, y∈U(J). Then (2/‖j(s)y‖)^c is ν-integrable with
integral ≤ 16^c·ν{‖j(s)−1‖ ≤ 1} (operator norms). -/
lemma integral_decay_le y : letI f s := (2 / ‖(j s * y).1.1‖) ^ c
  Integrable f ν ∧ ∫ s, f s ∂ν ≤ 16 ^ c * ν.real {s | ‖(j s).1.1 - 1‖ ≤ 1} := by
  have := integral_rpow_neg_le_of_layers c (fun _ ↦ U.one_le_norm _) (fun R ↦
    (measure_ball_le_covering ν j y le_rfl ·
    le_rfl)) 3 (measure_ball_ne_top_of_isProperMap ν hj _) (Continuous.measurable (by fun_prop))
  simp_all [mul_pow, division_def, Integrable.const_mul]
  grw [this.2, ← pow_succ, (_ : _ + 1 ≤ c), ← mul_assoc, ← mul_pow] <;> bound
```
