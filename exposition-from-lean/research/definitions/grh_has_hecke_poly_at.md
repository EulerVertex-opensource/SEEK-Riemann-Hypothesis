---
type: definition
title: "Having a prescribed Hecke polynomial at a split finite place"
status: draft
depends_on: [grh_hecke_poly_2, grh_hecke_split, lib_unitary_group_hermitian_adelic, lib_spherical_hecke_operators_gln, grh_supported_on, grh_hecke_gl, grh_right_regular]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HasHeckePolyAt"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "131-133"
  statement_hash: "df0f4c375b86"
  proof_hash: "508f7992cd83"
uses_definitions: []
---

## Statement

This predicate says that a function is fixed by the specified compact subgroup at a split finite place and satisfies simultaneous scalar Hecke equations whose scalars give the prescribed polynomial.

Let $`E`$ be a CM number field, $`n`$ a finite index set, $`M`$ an arbitrary set, and $`f:G_f(E,n)\to(M\to\mathbb C)`$. Let $`w`$ be a finite place of $`E`$ with $`\overline w\ne w`$, where $`\overline w`$ is the conjugate place, and let $`P\in\mathbb C[X]`$. Put $`N=|n|`$ and let $`q_w=\mathrm N(\mathfrak p_w)`$ be the absolute norm of the prime ideal $`\mathfrak p_w`$ underlying $`w`$.

Write $`\rho_{\mathrm{reg}}`$ for the right regular representation on these functions, so that
```math
(\rho_{\mathrm{reg}}(a)f)(g)(m)=f(ga)(m).
```
Set
```math
K_w=K_0\cap G_{f,\{w\}},
\qquad
G_{f,\{w\}}=
\bigcap_{\substack{v\text{ a finite place of }E\\v\ne w,\ \overline v\ne w}}
\ker(g\mapsto g_v).
```
Here $`K_0`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of $`G_f(E,n)`$, the intersection of $`G_f(E,n)`$ with the integral general linear group $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, the group $`G_{f,\{w\}}`$ is the [subgroup of elements supported](grh_supported_on.md) on $`\{w\}`$ and its conjugate, and $`g\mapsto g_v`$ is the component at $`v`$. Thus $`K_w`$ is the integral subgroup supported at $`w`$ and $`\overline w`$.

For each $`j\in\mathbb N`$, let
```math
T_{w,j}=(\rho_{\mathrm{reg}}\circ\iota_w)(T_j)
=T^{\rho_{\mathrm{reg}}}_{w,j}.
```
The split-place embedding $`\iota_w:\mathrm{GL}_n(E_w)\to G_f(E,n)`$ sends $`a`$ to $`a^{(w)}\bigl((a^{-1})^{(w)}\bigr)^*`$, where $`a^{(w)}`$ is the adelic matrix with $`a`$ at $`w`$ and the identity at every other finite place, and $`E_w`$ is the completion at $`w`$. The [local Hecke operator](grh_hecke_gl.md) $`(\rho_{\mathrm{reg}}\circ\iota_w)(T_j)`$, which is the [Hecke operator at the split place](grh_hecke_split.md) $`T^{\rho_{\mathrm{reg}}}_{w,j}`$, is precisely the Hecke operator attached to a function for this restricted representation, the integral subgroup $`\mathrm{GL}_n(\mathcal O_w)`$ of $`\mathrm{GL}_n(E_w)`$, and the indicator function $`\mathbf{1}_{D_{w,j}}`$ (with value $`1`$ on $`D_{w,j}`$ and $`0`$ outside it) of the valuation locus
```math
D_{w,j}=\bigl\{g\in\mathrm{GL}_n(E_w)\mid (\forall a,b\in n,\ v_w(g_{ab})\le 1)\ \land\ (\forall a,b\in n,\ v_w((g^{-1})_{ab})\le \exp(1))\ \land\ v_w(\det g)=\exp(-j)\bigr\},
```
where $`v_w`$ is the multiplicative valuation on $`E_w`$, normalized by $`v_w(\varpi)=\exp(-1)`$ for a uniformizer $`\varpi`$ of $`\mathcal O_w`$, with $`\exp(m)`$ denoting the element corresponding to $`m\in\mathbb Z`$ in the multiplicatively written value group. For $`0\le j\le N`$, the locus $`D_{w,j}`$ is the [basic double coset of level](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`j`$ (reducing to the identity singleton $`\{I\}`$ when $`N=j=0`$); for $`j>N`$, the locus $`D_{w,j}`$ is empty, so $`\mathbf{1}_{D_{w,j}}=0`$ and $`T_{w,j}=0`$.

We say that $`f`$ has Hecke polynomial $`P`$ at $`w`$ if
```math
\begin{aligned}
f\text{ has Hecke polynomial }P\text{ at }w
\quad\Longleftrightarrow\quad&
\bigl[\forall k\in K_w\ \forall g\in G_f(E,n)\ \forall m\in M,
\ f(gk)(m)=f(g)(m)\bigr]\\
&\land\ \exists t:\mathbb N\to\mathbb C,\quad
P=\sum_{j=0}^{N}(-1)^j q_w^{\binom j2}t(j)X^{N-j}
\quad\land\quad
\forall j\in\mathbb N,\ T_{w,j}f=t(j)\,f.
\end{aligned}
```
The polynomial condition says that $`P`$ is the [Hecke polynomial](grh_hecke_poly_2.md) $`P_{q_w,N,t}`$. The integer $`q_w`$ is viewed in $`\mathbb C`$ in the polynomial formula, and scalar multiplication of functions is pointwise. The sum includes both endpoints; thus $`N-j\ge0`$ throughout it. The Hecke equations hold for every natural $`j`$, including $`j>N`$. No nonzero condition on $`f`$, nonemptiness condition on $`n`$ or $`M`$, or monicity condition on $`P`$ is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L131-L133)

```lean
def HasHeckePolyAt w (hw : _ ≠ w) (P : ℂ[X]) :=
  f ∈ levelSpace (rightRegular ℂ ..) (maxCompactAt n w) ∧ ∃ t, P = heckePoly w.q
  (Fintype.card n) t ∧ ∀ j, heckeSplit (rightRegular ℂ ..) hw j f = t j • f
```
