---
type: definition
title: "Archimedean line-term operator"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_is_base_adapted, grh_space_hom, grh_line_term]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lineTermReal"
  module: "Lib.Weil.DualPair.ThetaIntegralLaws"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ThetaIntegralLaws.lean"
  lines: "24-28"
  statement_hash: "3047783d6d30"
  proof_hash: "0cff9c2d0cca"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for its adele ring. Let $`n,n',r,r'`$ be finite index sets with sign functions $`s,s',t,t'`$, respectively, taking values in $`\mathbb Z^\times=\{\pm1\}`$. Let $`W,W',V,V'`$ be the corresponding [pointed Hermitian spaces](grh_space_2.md). A pointed space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*Jx`$ is the diagonal sign matrix at every infinite place and the identity at the finite places, with $`J`$ embedded entrywise into the adeles.

Let $`A`$ be a [splitting](grh_splitting.md) of $`W'`$ over $`W`$ and $`X`$ a splitting of $`V'`$ over $`V`$, both indexed by the singleton $`U=\{\ast\}`$. Each splitting consists of isotropic frames $`k,l`$ with $`l^*Jk=1`$ and an isometric embedding $`i`$ of the smaller space orthogonal to both frames. Its ambient dimension is the smaller dimension plus $`2`$. Assume both splittings are [base-adapted](grh_is_base_adapted.md), meaning that the columns of their adelic frames $`(l,k,i)`$ in standard coordinates are orthonormal at every infinite place and have integral entries at every finite place. Let $`\beta\in\{\mathrm{false},\mathrm{true}\}`$ and let $`a:V_E^\infty\to\mathbb C`$.

Write $`H'=\mathrm{Hom}(W',V')`$ and $`H=\mathrm{Hom}(W,V)`$ for the pointed [Hom spaces](grh_space_hom.md). For a source $`Y_1`$ and a target $`Y_2`$, the Hom space $`\mathrm{Hom}(Y_1,Y_2)`$ has Gram matrix $`J_{Y_2}\otimes(J_{Y_1}^{-1})^{\mathsf T}`$ and adelic frame $`x_{Y_2}\otimes(x_{Y_1}^{-1})^{\mathsf T}`$. The archimedean signs $`\epsilon'`$ and $`\epsilon`$ of $`H'`$ and $`H`$ are $`\epsilon'(w,(i,j))=t'(i)s'(j)`$ on $`V_E^\infty\times(r'\times n')`$ and $`\epsilon(w,(i,j))=t(i)s(j)`$ on $`V_E^\infty\times(r\times n)`$. For a sign function $`\eta`$ on a finite set $`I`$, write $`\mathcal F_\eta`$ for the Fock space of integrable functions $`f:\mathbb C^I\to\mathbb C`$ with the $`L^1`$ norm for $`d\mu_I=\pi^{-|I|}\,d\mathrm{vol}`$ and the reproducing identity

```math
f(z)=\int_{\mathbb C^I} f(y)\exp\!\left(\frac{z^*\mathrm{diag}(\eta)y-y^*\mathrm{diag}(\eta)z}{2}\right)\exp\!\left(-\frac{\|z-y\|_2^2}{2}\right)\,d\mu_I(y)
\qquad (z\in\mathbb C^I).
```

Use the successive witness choices from the existence statement in [Poisson summation for the two line terms and their adapted frames](../assets/grh_tsum_line_term.md), applied to $`A`$, $`X`$ and $`\beta`$, to fix a splitting $`D`$ of $`H'`$ over $`H`$ and a basis change $`u\in\mathrm{GL}_P(\mathbb A_E)`$, where

```math
P=\big((U\times(n\sqcup U))\sqcup(r\times U)\big)\sqcup(U\times U).
```

The chosen witnesses satisfy: $`1`$ is adapted to $`u`$ for $`D`$, and, for every $`b\in\mathbb A_E`$,

```math
L^\beta_{A,X}(b)=Z_D\big((u^{-1})^*\widetilde b\big),
```

where $`L^\beta_{A,X}`$ is the [adelic line-term operator](grh_line_term.md), $`Z_D(\cdot)`$ is the mixed-model term of $`D`$, and $`\widetilde b:P\to\mathbb A_E`$ is zero on the left summand and equals $`b`$ on the right summand. The adaptedness condition says that the frame $`[l_D(u^{-1})^*\mid k_Du\mid i_D]`$ has orthonormal columns at each infinite place and integral finite entries. Here $`l_D,k_D,i_D`$ are in standard adelic coordinates. The witness specification prescribes this frame as follows. Write $`l_X,k_X,i_X`$ for the adelic frames of $`X`$, write $`A_{\ell}=\tilde\ell^{\vee}_A`$, $`A_k=\tilde k^{\vee}_A`$, $`A_i=\tilde\iota^{\vee}_A`$ for the $`l`$-, $`k`$- and complement coordinate matrices of $`A`$, and write $`F_{W'}`$ and $`F_V`$ for the standard adelic forms of $`W'`$ and $`V`$. With brackets denoting column concatenation in the indicated order, the $`l`$-block is

```math
\left[\left[l_X\otimes[A_i^{\mathsf T}\mid A_k^{\mathsf T}]\ \middle|\ i_X\otimes A_k^{\mathsf T}\right]\ \middle|\ B_\beta\right],
```

and the $`k`$-block is

```math
\left[\left[k_X\otimes[(i_A^*F_{W'})^{\mathsf T}\mid A_{\ell}^{\mathsf T}]\ \middle|\ (i_XF_V)\otimes A_{\ell}^{\mathsf T}\right]\ \middle|\ C_\beta\right].
```

Here $`i_A`$ is the adelic embedding of $`A`$. For $`\beta=\mathrm{true}`$ set $`(B_\beta,C_\beta)=(k_X\otimes A_k^{\mathsf T},l_X\otimes A_{\ell}^{\mathsf T})`$. For $`\beta=\mathrm{false}`$ set $`(B_\beta,C_\beta)=(l_X\otimes A_{\ell}^{\mathsf T},k_X\otimes A_k^{\mathsf T})`$. The $`i`$-block is $`i_X\otimes A_i^{\mathsf T}`$.

Let $`\mathcal M^{\mathrm{mix}}_h`$ be [the archimedean mixed Schrödinger–Fock model constructed from the chosen adaptedness witness](../assets/grh_gap_mixed_model.md) $`h`$ for $`(D,1,u)`$. Its slice $`S_h`$ takes a complex vector indexed by $`V_E^\infty\times P`$ and returns a continuous complex-linear map from $`\mathcal F_{\epsilon'}`$ to $`\mathcal F_{\epsilon}`$. Define $`z_a:V_E^\infty\times P\to\mathbb C`$ by

```math
z_a(w,p)=\begin{cases}
0,&p\text{ belongs to the left summand of }P,\\
a(w),&p\text{ belongs to the right summand }U\times U.
\end{cases}
```

We write $`L^\beta_{A,X,\infty}(a)`$ for the archimedean line-term operator

```math
L^\beta_{A,X,\infty}(a)=S_h(z_a)\in\mathcal L_{\mathbb C}(\mathcal F_{\epsilon'},\mathcal F_{\epsilon}),
```

where $`\mathcal L_{\mathbb C}`$ denotes the space of continuous complex-linear maps.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ThetaIntegralLaws.lean#L24-L28)

```lean
/-- The real counterpart of `lineTerm`: the slice, in the mixed model of the adapted
splitting chosen from `tsum_lineTerm`, at the point with last coordinates a ∈ ℂ^f and
others 0. -/
@[irreducible] noncomputable def lineTermReal {E} [Field E] [CMType E] [WeilData E] {n n' r r'}
  [Fintype n] [Fintype n'] [Fintype r] [Fintype r'] {s s' t t'} {W : Space E n s} {W' :
  Space E n' s'} {V : Space E r t} {V' : Space E r' t'} (A : W'.Splitting W Unit) (X :
  V'.Splitting V Unit) [IsBaseAdapted A] [IsBaseAdapted X] β (a : _ → ℂ) := (tsum_lineTerm A X
  β).2.choose_spec.choose_spec.2.1.mixedModel.slice fun (x, y) ↦ a x * y.isRight.toNat
```
