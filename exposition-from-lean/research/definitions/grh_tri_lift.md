---
type: definition
title: "Theta lift between consecutive nodes of a triangle"
status: draft
depends_on: [grh_tri_form, grh_mod_lift, grh_grid_char, grh_grid_harmonic, grh_inclusion_datum, grh_triangle_modulus, grh_m_fold_twist, grh_g_prod, grh_grid_space, grh_grid_index, grh_grid_signs, grh_grid_param, grh_ds_kernel, grh_space_form, grh_data_mu_0, grh_joint_harmonic, grh_is_joint_harmonic, grh_form_lift, grh_pair_theta_ker, grh_mod_datum, grh_lift_bilin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.triLift"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "57-59"
  statement_hash: "dee0f9ddfd36"
  proof_hash: "304a7842bd60"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`E`$ be the CM field of $`D`$. Choose a Boolean $`z`$, an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta`$ for $`D`$, and natural numbers $`i,n`$. An $`m`$-fold twist is a tame weight-zero automorphic character of the norm-one ideles of $`E`$, together with its finite set of places $`Q`$ and tame parts $`\psi_w`$. The set $`Q`$ is disjoint from its conjugate, and $`\prod_{w\in Q}q_w`$, with $`q_w`$ the residue-field cardinality, is coprime to $`gN`$, where $`g`$ is the [product of the two level primes](grh_g_prod.md) and $`N`$ is the chosen prime level. The tame parts are trivial outside $`Q`$ and satisfy $`\psi_w^k\ne 1`$ for every $`1\le k\le m`$ and every $`w\in Q`$, where $`m`$ is the number of theta lifts of $`D`$.

For $`j=n,n+1`$, let $`S_j=V^{(i)}_z(0,j)`$ be the framed [Hermitian space at the grid node](grh_grid_space.md) $`(0,j)`$ of grid $`z`$ with offset $`i`$. Write $`A_j=I_z(0,j)`$ for its basis [index set](grh_grid_index.md), $`\varepsilon_j=\epsilon^{i}_{z,0,j}`$ for its [signs](grh_grid_signs.md), and $`L_j=l^{i}_{z,0,j}`$ for its [doubled Harish–Chandra parameter](grh_grid_param.md) at the infinite places of $`E`$. Put $`e_j(g)=\prod_{v\mid\infty}e_{L_j(v)/2}(g_v)`$ on the archimedean unitary group with signs $`\varepsilon_j`$, where $`e_\lambda`$ is the [discrete-series kernel](grh_ds_kernel.md). Here the local kernel is the formal degree times the complex conjugate of the designated discrete-series coefficient. Thus $`\mathcal F^{\triangle}_{z,i,j}=\mathcal A(S_j,e_j)`$ is the complex vector space of [forms of type](grh_space_form.md) $`e_j`$ on $`S_j`$ (see [forms at a triangle node](grh_tri_form.md)).

Write $`\delta=0`$ for $`z=\mathrm{false}`$ and $`\delta=1`$ for $`z=\mathrm{true}`$, and put $`\ell=n+i`$. For a finite index set $`A`$, define $`q(A)=\lfloor (|A|+\delta)/2\rfloor`$. The character family used in the lift, the [grid character](grh_grid_char.md) for this twist choice, is

```math
\chi(A)=\mu^0_{\ell+1}\,\eta\,\upsilon_{U(1)}^{q(A)},\qquad
\eta=\begin{cases}
\vartheta^{\ell+1} & z=\mathrm{false},\\
1 & z=\mathrm{true}.
\end{cases}
```

Here $`\mu^0_{\ell+1}`$ is the [indexed norm-one adelic character](grh_data_mu_0.md) of $`D`$, $`\vartheta^{\ell+1}`$ denotes the power of the underlying automorphic character, and $`\upsilon_{U(1)}`$ is the Weil splitting character restricted to the norm-one ideles. The characters of the pair kernel are $`\chi(A_n)`$ and $`\chi(A_{n+1})`$ in source-to-target order.

The archimedean polynomial $`H`$ is the [grid polynomial](grh_grid_harmonic.md) $`P^{\mathrm{grid}}_{i,\mathrm{false},\neg z,\ell}\bigl((z,0,n),(z,0,n+1)\bigr)`$. Explicitly, put $`\gamma_j(v)=q(A_j)-w_{\ell+1}(v)`$, with subtraction in $`\mathbb Z`$, where $`w`$ is the weight at an infinite place. For each infinite place $`v`$, take the polynomial chosen in the [joint harmonic product](grh_joint_harmonic.md): a polynomial that is [jointly harmonic](grh_is_joint_harmonic.md) for the standard data $`(\varepsilon_{n+1},\varepsilon_n,\gamma_n(v),-\gamma_{n+1}(v))`$ and the parameter vectors $`(L_{n+1}(v),-L_n(v))`$. This is a chosen polynomial satisfying the condition when one exists, with an arbitrary choice otherwise. Rename each local variable by adjoining its place $`v`$, and multiply these polynomials over the infinite places. This gives $`H`$ in the variables indexed by $`(v,a',a)`$ with $`a'\in A_{n+1}`$ and $`a\in A_n`$. The Fock vector is $`v_H(x)=H(\zeta(x))\exp(-\|x\|^2/2)`$, where $`\zeta(x)_{v,a',a}`$ is the complex conjugate of $`x_{v,a',a}`$ when $`\varepsilon_{n+1}(a')\varepsilon_n(a)=+1`$ and is $`x_{v,a',a}`$ when that product is $`-1`$.

The modulus is the [triangle modulus](grh_triangle_modulus.md) $`\mathfrak m=\mathfrak m^{\triangle}_{z,\vartheta}`$: for $`z=\mathrm{false}`$ it is built from the twist $`\vartheta`$ with exponent $`1`$, and for $`z=\mathrm{true}`$ from the trivial twist with exponent $`b_1`$, in each case including the tame-character factor. Set $`R=\mathcal O_E/\mathfrak m`$. By the recursive definition of the index sets, $`A_{n+1}=A_n\sqcup B`$ with $`B=\mathrm{Fin}(\max(t-\delta,0))`$, where $`t=5r`$ and $`r`$ is the row rank of $`D`$. On matrices over $`R`$ with rows indexed by $`A_{n+1}`$ and columns indexed by $`A_n`$, let $`\Psi=\mathbf 1_{\binom{1}{0}}`$ be the [indicator of the canonical inclusion matrix](grh_inclusion_datum.md): it is $`1`$ at the standard inclusion matrix $`\binom{I}{0}`$ and $`0`$ at every other matrix.

We write $`\theta^{\triangle}_{z,i,n}`$ for the complex-linear map

```math
\theta^{\triangle}_{z,i,n}
=\Theta^{\mathrm{form}}_K(\phi,\,\cdot\,),
\qquad
\mathcal F^{\triangle}_{z,i,n}\longrightarrow\mathcal F^{\triangle}_{z,i,n+1},
```

the [form lift](grh_form_lift.md) for the source and target types $`e_n`$ and $`e_{n+1}`$, where $`K=\mathcal K^{S_n,S_{n+1}}_{\chi(A_n),\chi(A_{n+1})}`$ is the [theta kernel of the pair](grh_pair_theta_ker.md) and $`\phi=v_H\otimes\Psi\otimes\varphi^\circ`$ is the [modulus datum](grh_mod_datum.md) for $`(S_n,S_{n+1},\mathfrak m)`$. The kernel $`K`$ uses the pair Weil representation and the theta functional of $`\mathrm{Hom}(S_n,S_{n+1})`$. The datum $`\phi`$ uses $`v_H`$ at infinity, the mixed-model vector specified by $`\Psi`$ at the places dividing $`\mathfrak m`$, and the vacuum elsewhere. The chosen form lift sends an input form $`f`$ to $`p_{n+1}\bigl(\Theta_K(\phi,p_{\mathrm{rapid}}(f))\bigr)`$, where $`\Theta_K`$ is the [bilinear theta lift](grh_lift_bilin.md), $`p_{\mathrm{rapid}}`$ and $`p_{n+1}`$ are the chosen linear left inverses of the source rapid-function inclusion and the target form inclusion, respectively, and $`f`$ is viewed in the ambient source function space. Whenever $`f`$ is rapid and its theta lift belongs to the target form space, this agrees with that theta lift.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleArrows.lean#L57-L59)

```lean
/-- The theta lift from forms at node (0, n) to node (0, n+1) of grid z, offset i, with
characters `Data.gridChar` of index n+i, harmonic `Data.gridHarmonic`, and indicator of the standard
inclusion modulo `Data.triangleModulus`. -/
def triLift : D.TriForm z i n →ₗ[ℂ] D.TriForm z i (n + 1) := modLift _ _ (gridChar ϑ (!z) (n + i))
  (D.gridHarmonic i false (!z) (n + i) z 0 n 0 (n + 1))
  (inclusionDatum (triangleModulus z ϑ).ResRing) ..
```
