---
type: definition
title: "Adelic line-term operator for source and target splittings"
status: draft
depends_on: [grh_a, grh_mat_to_vec, grh_weil_data, grh_std_form_2, grh_space_hom, grh_is_vacuum_model, grh_adelic_heis, grh_raw_theta, grh_heis_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lineTerm"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "165-167"
  statement_hash: "34fcf18966d4"
  proof_hash: "772368cdc2b1"
uses_definitions: [grh_splitting_zero_term, grh_formalization_conventions]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A=\mathbb A(E)=\mathbb C^{V_E^\infty}\times\mathbb A_f(E)`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. For a matrix over $`E`$, the subscript $`\mathbb A`$ denotes entrywise application of the diagonal embedding given by the $`\Phi_w`$ at infinity and the canonical embedding into the finite adeles.

The Weil data consist of the hypothesis that $`E`$ contains a primitive $`5040`$th root of unity, a splitting character $`\upsilon`$, an element $`j\in E`$, and a finite idele $`\alpha\in\mathbb A_f(E)^\times`$. The splitting character is a continuous unitary idele character trivial on $`E^\times`$. It satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ and equals $`\prod_w x_w/|x_w|`$ over the infinite places when the finite component of $`x`$ is an integral unit. Its value at the local idele of the chosen uniformizer is $`-1`$ at every finite place fixed by conjugation. The data require $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. At every finite place $`w`$, the valuation of $`(j\alpha\bar\alpha)_w`$ is the exponential, in the multiplicative value group, of the multiplicity of the prime of $`w`$ in the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$.

Take finite index sets $`n,n',r,r'`$ with sign functions $`s,s',t,t'`$ respectively, valued in $`\mathbb Z^\times=\{1,-1\}`$. Let $`W,W',V,V'`$ be the corresponding pointed Hermitian spaces. Such a space $`U`$ of index set $`I`$ and signs $`\epsilon`$ has a Gram matrix $`J_U`$ over $`E`$ and a frame $`x_U\in\mathrm{GL}_I(\mathbb A)`$ with $`x_U^*(J_U)_{\mathbb A}x_U=J_{\epsilon,\mathbb A}`$. Here $`*`$ denotes conjugate transpose and the [standard form](grh_std_form_2.md) $`J_{\epsilon,\mathbb A}`$ is $`\mathrm{diag}(\epsilon)`$ at infinity and the identity at the finite places.

Take splittings $`A`$ of $`W'`$ over $`W`$ and $`X`$ of $`V'`$ over $`V`$, both with singleton isotropic index set $`p=\{*\}`$. In general, a splitting $`D`$ of $`U`$ over $`U_0`$ with isotropic index set $`p`$ has matrices $`k_D,l_D\in\mathrm{Mat}_{I\times p}(E)`$ and $`i_D\in\mathrm{Mat}_{I\times I_0}(E)`$, where $`I`$ and $`I_0`$ index $`U`$ and $`U_0`$. Its defining conditions are
```math
k_D^*J_Uk_D=l_D^*J_Ul_D=0,\qquad l_D^*J_Uk_D=1,\qquad i_D^*J_Ui_D=J_{U_0},\qquad i_D^*J_Uk_D=i_D^*J_Ul_D=0,\qquad |I|=|I_0|+2|p|.
```
Write $`\tilde k_D=x_U^{-1}(k_D)_{\mathbb A}`$, $`\tilde\ell_D=x_U^{-1}(l_D)_{\mathbb A}`$, and $`\tilde\iota_D=x_U^{-1}(i_D)_{\mathbb A}x_{U_0}`$ for the frames in standard adelic coordinates. Put $`C_D^k=\tilde\ell_D^*J_{\epsilon,\mathbb A}`$ and $`C_D^l=\tilde k_D^*J_{\epsilon,\mathbb A}`$, where $`\epsilon`$ is the sign function of $`U`$.

Write $`\mathrm{Hom}(S,T)`$ for the pointed [Hom space](grh_space_hom.md) with target-row and source-column indexing, product signs, Gram matrix $`J_T\otimes J_S^{-T}`$, and adelic frame $`x_T\otimes x_S^{-T}`$. For a splitting $`D`$ of $`U`$ over $`U_0`$ and a pointed space $`T`$ of index set $`I_T`$, the induced source splitting of $`\mathrm{Hom}(U,T)`$ over $`\mathrm{Hom}(U_0,T)`$ has index set $`I_T\times p`$ and matrices, in the order $`k,l,i`$,
```math
J_T^{-1}\otimes(k_D^*J_U)^T,\qquad 1\otimes(l_D^*J_U)^T,\qquad 1\otimes(J_{U_0}^{-1}i_D^*J_U)^T.
```
The induced target splitting of $`\mathrm{Hom}(T,U)`$ over $`\mathrm{Hom}(T,U_0)`$ has index set $`p\times I_T`$ and matrices
```math
k_D\otimes J_T^T,\qquad l_D\otimes 1,\qquad i_D\otimes 1.
```
Let $`Z_D^{\mathrm{src}}(T)`$ and $`Z_D^{\mathrm{tgt}}(T)`$ denote the [fixed continuous complex-linear zero-term operator](grh_splitting_zero_term.md) applied to the induced source and target splittings, respectively. For any splitting $`D`$ of $`U`$ over $`U_0`$, this operator sends $`f\in\mathcal S(U)`$ to the vector in $`\mathcal S(U_0)`$ whose value at an adelic vector $`y`$ is
```math
\int_{\mathbb A^p/E^p} f\bigl(\tilde\iota_D y+\tilde k_D r(q)\bigr)\,d\mu(q).
```
Here $`E^p`$ is embedded diagonally, $`r(q)`$ is the chosen representative of $`q`$, and $`\mu`$ is additive Haar probability measure on the quotient. The integral uses item 16 of the [total-function conventions](grh_formalization_conventions.md). Here $`\mathcal S(U)`$ is the complex Banach [vacuum model](grh_is_vacuum_model.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,\epsilon}`$ with the $`L^1`$ norm. The zero-term formula uses its point evaluation $`f(z)=\theta^{\mathrm{raw}}_U(\varrho_U(z)f)`$, where $`\theta^{\mathrm{raw}}_U`$ is the [raw theta functional](grh_raw_theta.md).

For every Boolean $`\beta`$ and every $`a\in\mathbb A`$, including $`a=0`$, we write $`L^\beta_{A,X}(a)\colon\mathcal S(\mathrm{Hom}(W',V'))\to\mathcal S(\mathrm{Hom}(W,V))`$ for the adelic line-term operator, the continuous complex-linear map
```math
L^\beta_{A,X}(a)=
\begin{cases}
Z_X^{\mathrm{tgt}}(W)\circ Z_A^{\mathrm{src}}(V')\circ\varrho_{\mathrm{Hom}(W',V')}\!\left(\mathrm{vec}\big((a \tilde k_X)C_A^k\big)\right),&\beta=\mathrm{true},\\[4pt]
Z_A^{\mathrm{src}}(V)\circ Z_X^{\mathrm{tgt}}(W')\circ\varrho_{\mathrm{Hom}(W',V')}\!\left(\mathrm{vec}\big((a \tilde\ell_X)C_A^l\big)\right),&\beta=\mathrm{false}.
\end{cases}
```
Here $`\mathrm{vec}(M)(i,j)=M_{ij}`$ is the [matrix as a function on index pairs](grh_mat_to_vec.md), scalar multiplication by $`a`$ is entrywise, and the products with $`C_A^k`$ and $`C_A^l`$ are matrix products. The operator $`\varrho_U(y)`$ is the [Heisenberg operator](grh_heis_rep.md) of $`U`$, acting in the integrable-function model by $`c(x)\mapsto B_U(y,x)c(x-y)`$, where $`B_U`$ is the bicharacter of $`\mathsf H_{\mathbb A,\epsilon}`$. Composition is applied from right to left.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L165-L167)

```lean
/-- For lines split off W' and V', the operator from data of Hom(W',V') to data of Hom(W,V):
translate by a rank-one map scaled by a, then take both zero terms; β selects one of two
models. -/
def lineTerm (β : Bool) (a : 𝔸 E) :=
  ite β ((X.homTarget _).zeroTerm ∘L A.sourceTerm _ (a • X.kAdelic)) ((A.homSource _).zeroTerm ∘L
  (X.homTarget _).zeroTerm ∘L ϱ _ (matToVec (a • X.lAdelic * A.lCoord)))
```
