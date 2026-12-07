---
type: definition
title: "Oscillator representation on Fock space"
status: draft
depends_on: [grh_is_unitary_rep_2, grh_real_inner, grh_poly_vector, grh_osc_rows, grh_is_harmonic, grh_fock_dual_pair, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "OscillatorRep"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "127-130"
  statement_hash: "9090a6d75636"
  proof_hash: "c59242f299f7"
uses_definitions: []
---

## Statement

Let $`R`$, $`C`$, and $`\iota`$ be finite index sets, with sign functions $`\varepsilon\colon R\to\{\pm1\}`$, $`\varepsilon'\colon C\to\{\pm1\}`$, and $`\eta\colon\iota\to\{\pm1\}`$. Take a [Fock dual pair](grh_fock_dual_pair.md) $`T`$ consisting of a sign $`\sigma\in\{\pm1\}`$, integers $`\gamma,\gamma'`$, and a bijection $`(a,c)\mapsto i_{ac}`$ from $`R\times C`$ to $`\iota`$. Put $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ and $`U(J_\varepsilon)=\{g\in\mathrm{GL}_R(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$, where $`g^*`$ denotes conjugate transpose. Fix a monoid homomorphism $`\Pi`$ from $`U(J_\varepsilon)`$ to the continuous complex-linear endomorphisms of the [Fock space](grh_fock_space.md) $`\mathcal F_\eta`$, with multiplication given by composition.

Write $`d\mu_\iota=\pi^{-{|\iota|}}d\mathrm{vol}`$ for normalized Lebesgue measure on $`\mathbb C^\iota`$ and $`\varphi^\circ_\infty(x)=\exp(-\sum_{j\in\iota}|x_j|^2/2)`$ for the Gaussian vacuum. With $`J_\eta=\mathrm{diag}(\eta)`$, set $`\beta_\eta(x,y)=\exp((y^*J_\eta x-x^*J_\eta y)/2)`$. The space $`\mathcal F_\eta`$ consists of the $`\mu_\iota`$-integrable functions $`u\colon\mathbb C^\iota\to\mathbb C`$ satisfying

```math
u(x)=\int_{\mathbb C^\iota}u(y)\beta_\eta(y,x)\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)\qquad\text{for every }x.
```

It carries the $`L^1(\mu_\iota)`$ norm. The [bounded sesquilinear form](grh_real_inner.md) $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is conjugate-linear in its first argument and is given by $`\langle u,w\rangle_{\mathcal F}=\int\overline{u(x)}w(x)\,d\mu_\iota(x)`$. For each polynomial $`P\in\mathbb C[X_j:j\in\iota]`$, let $`v_P(x)=P(\zeta_\eta(x))\varphi^\circ_\infty(x)`$ be its [polynomial vector](grh_poly_vector.md), where $`\zeta_\eta(x)_j=\overline{x_j}`$ when $`\eta_j=1`$ and $`\zeta_\eta(x)_j=x_j`$ when $`\eta_j=-1`$.

The [row oscillator action](grh_osc_rows.md) $`\rho_T`$ is the complex-linear matrix Lie algebra action specified on the matrix units $`E_{ab}`$ by

```math
\rho_T(E_{ab})=s_{ab}\sum_{c\in C}A_{i_{ac}}\circ L_{i_{bc}}+\gamma\delta_{ab}\,\mathrm{id},
\qquad
s_{ab}=\begin{cases}1&\varepsilon_a=\varepsilon_b,\\\sigma&\varepsilon_a\ne\varepsilon_b.\end{cases}
```

Here the sign used for the operators at $`j=i_{ac}`$ is the induced sign $`\eta_{T,j}=\sigma\varepsilon_a\varepsilon'_c`$. For $`\eta_{T,j}=1`$, $`A_j`$ multiplies by $`X_j`$ and $`L_j=\partial_{X_j}`$. For $`\eta_{T,j}=-1`$, $`A_j=-\partial_{X_j}`$ and $`L_j`$ multiplies by $`X_j`$. The sign function $`\eta`$ used for $`\mathcal F_\eta`$ and $`v_P`$ is an independent parameter.

We say that $`\Pi`$ is an oscillator representation for $`T`$ if the following three conditions hold.

1. $`\Pi`$ is a [unitary representation](grh_is_unitary_rep_2.md) for $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ with growth exponent $`|\iota|`$. That is, for every $`u\in\mathcal F_\eta`$, the map $`g\mapsto\Pi(g)u`$ is continuous. For every $`g\in U(J_\varepsilon)`$ and $`u,w\in\mathcal F_\eta`$, $`\langle\Pi(g)u,\Pi(g)w\rangle_{\mathcal F}=\langle u,w\rangle_{\mathcal F}`$. For every $`u,w`$, $`\overline{\langle u,w\rangle_{\mathcal F}}=\langle w,u\rangle_{\mathcal F}`$, and for every nonzero $`u`$, $`\mathrm{Re}\langle u,u\rangle_{\mathcal F}>0`$. There exists a real constant $`K`$ such that for every $`g\in U(J_\varepsilon)`$,

   $`\displaystyle \|\Pi(g)\|_{\mathrm{op}}\le K\|g\|_{\ell^2\to\ell^2}^{|\iota|}.`$

   The norm on the left is induced by the Fock space norm, and the norm on the right is the operator norm of the underlying matrix on $`\mathbb C^R`$ with its Euclidean norm.

2. $`\rho_T`$ is the derived action of $`\Pi`$ along $`P\mapsto v_P`$. That is, for every $`Y\in\mathrm{Mat}_{R\times R}(\mathbb C)`$ satisfying $`Y^*J_\varepsilon+J_\varepsilon Y=0`$ and every polynomial $`P`$, the real-parameter map $`t\mapsto\Pi(\exp(tY))v_P`$ has derivative at $`t=0`$ in the Fock space norm, with value

   $`\displaystyle \left.\frac{d}{dt}\Pi(\exp(tY))v_P\right|_{t=0}=v_{\rho_T(Y)P}.`$

3. Positivity on harmonic vectors. For every polynomial $`P`$ and every $`z\in U(J_\varepsilon)`$, if $`P\ne0`$, $`P`$ is [harmonic](grh_is_harmonic.md) for $`T`$, that is, $`\partial_{X_{i_{ac}}}\partial_{X_{i_{bc}}}P=0`$ for all $`a,b\in R`$ and $`c\in C`$ with $`\varepsilon_a\ne\varepsilon_b`$, and the underlying complex matrix of $`z`$ is Hermitian positive definite, then

```math
0< \langle v_P,\Pi(z)v_P\rangle_{\mathcal F}
```

in the partial order on $`\mathbb C`$. This means that the coefficient has zero imaginary part and strictly positive real part.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/OscillatorPair.lean#L127-L130)

```lean
/-- π is a continuous unitary representation of U(ε) on Fock space, of norm O(‖g‖^{|R||C|}),
with derivative `oscRows` on polynomials, and ⟨v_P, π(z)v_P⟩ > 0 for z positive definite, P
≠ 0 satisfying `IsHarmonic`. -/
structure OscillatorRep where
  unitary_rep : IsUnitaryRep (Fintype.card ι) π realInner
  derives : IsDerivedAction π (polyVector η) T.oscRows
  inner_pos P z : P ≠ 0 → T.IsHarmonic P → z.1.1.PosDef → 0 < realInner P (π z P)
```
