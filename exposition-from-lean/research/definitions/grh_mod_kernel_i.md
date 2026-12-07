---
type: definition
title: "Theta kernel for the standard definite second space at the archimedean identity"
status: draft
depends_on: [grh_mod_kernel, grh_std_space_2, grh_cm_type_2, grh_integrated, grh_mod_datum, grh_modulus_lift_fn, grh_name, grh_pair_weil, grh_poly_vector, grh_space_2, grh_space_hom, grh_space_theta, grh_std_form_2, grh_to_adele_2, grh_vac_elem, grh_vec_to_mat, grh_weil_data]
uses_definitions: [grh_mod_kernel, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "modKernelI"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "40-40"
  statement_hash: "3f6278615374"
  proof_hash: "bf564122e929"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\Sigma_\infty(E)`$ for the set of infinite places, $`\mathbb A_{E,f}`$ for the finite adeles, and $`\mathbb A_E=\mathbb C^{\Sigma_\infty(E)}\times\mathbb A_{E,f}`$ for the adeles. The diagonal embedding $`E\to\mathbb A_E`$ uses $`\Phi_w`$ at each infinite place.

Equip $`E`$ with [Weil data](grh_weil_data.md). These require a primitive $`5040`$th root of unity in $`E`$ and a continuous circle-valued character $`\upsilon`$ of $`\mathbb A_E^\times`$ that is trivial on $`E^\times`$ and satisfies $`\upsilon(\bar y)=\upsilon(y)^{-1}`$. When the finite part of $`y`$ is an integral adelic unit, require $`\upsilon(y)=\prod_{w\in\Sigma_\infty(E)}y_w/|y_w|`$. The data include $`j\in E`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. They also include $`\alpha\in\mathbb A_{E,f}^\times`$ satisfying the self-duality condition. At every finite place $`w`$, the valuation of $`(j\alpha\bar\alpha)_w`$ must equal the multiplicative image of the multiplicity of the prime ideal $`w`$ in the different of $`E/\mathbb Q`$, with the image taken in the valuation’s value group. At each finite place fixed by conjugation, $`\upsilon`$ must take the value $`-1`$ on the local idele given by the chosen uniformizer there.

Let $`N,N'`$ be finite index sets, let $`s:N\to\{\pm1\}`$, and take a Hermitian space with adelic point $`S=(J,x)`$, where $`J\in\mathrm{Mat}_{N\times N}(E)`$ and $`x\in\mathrm{GL}_N(\mathbb A_E)`$. Its Gram condition requires $`x^*J_{\mathbb A}x`$ to have component $`\mathrm{diag}(s)`$ at every infinite place and identity component at the finite adeles. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and $`*`$ denotes conjugate transpose. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles that are trivial on the diagonally embedded rational points of that group. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that, for every nonzero prime ideal $`\mathfrak p`$, $`\mathfrak m\subseteq\mathfrak p`$ implies $`\mathfrak m\nsubseteq\overline{\mathfrak p}`$.

Take any function $`\Psi:\mathrm{Mat}_{N'\times N}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ and any polynomial $`P\in\mathbb C[X_{w,i,k}\mid (w,(i,k))\in\Sigma_\infty(E)\times(N'\times N)]`$. For a Hermitian matrix $`D`$ over a ring with involution $`R`$, write $`U(D;R)`$ for the group of invertible matrices $`u`$ satisfying $`u^*Du=D`$. Take $`g\in\bigl(\prod_{w\in\Sigma_\infty(E)}U(\mathrm{diag}(s);\mathbb C)\bigr)\times U(\mathbf 1_N;\mathbb A_{E,f})`$ and $`h\in U(\mathbf 1_{N'};\mathbb A_{E,f})`$.

The second space is the [standard definite space](grh_std_space_2.md) $`I_{N'}`$, the sum of the coordinate norms with its standard lattice. Its Gram matrix and adelic point are both the identity, so its signs are all $`+1`$. With $`1_\infty`$ the identity in its archimedean unitary group, the specialization of the [theta kernel for a residue-matrix function and a polynomial](grh_mod_kernel.md) is the complex value

```math
\mathrm{modular\,kernel}(S,a,b,\mathfrak m,\Psi,P,g,h)
=\theta^{\mathrm{mod}}\bigl(S,I_{N'},a,b,\mathfrak m,\Psi,P,g,(1_\infty,h)\bigr)
=\theta_{\mathrm{Hom}(S,I_{N'})}\!\left(\omega^{S,I_{N'}}_{a,b}\bigl(g,(1_\infty,h)\bigr)\,\mathrm{mod\,datum}(S,I_{N'},\mathfrak m,\Psi,v_P)\right).
```

Write $`V=\mathrm{Hom}(S,I_{N'})`$ for the [Hermitian Hom space](grh_space_hom.md), and let $`D=\{w:w\mid\mathfrak m\}`$ be the set of finite places of $`E`$ dividing $`\mathfrak m`$, with conjugate set $`\overline D=\{\overline w:w\in D\}`$. Here $`\omega^{S,I_{N'}}_{a,b}`$ is the [twisted Weil representation of the dual pair](grh_pair_weil.md), and $`\theta_{\mathrm{Hom}(S,I_{N'})}=\theta_V`$ is the [theta functional](grh_space_theta.md) of $`V`$. The [Fock vector](grh_poly_vector.md) is $`v_P(z)=P(\zeta(z))\exp(-\sum_{w,i,k}|z_{w,i,k}|^2/2)`$, where $`\zeta(z)_{w,i,k}`$ is $`\overline{z_{w,i,k}}`$ if $`s(k)=+1`$ and $`z_{w,i,k}`$ if $`s(k)=-1`$. To form the [Schwartz datum](grh_mod_datum.md), take the [lift](grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$, where $`\mathrm{vec}^{-1}`$ [reads a vector indexed](grh_vec_to_mat.md) by $`N'\times N`$ as an $`N'\times N`$ matrix and the lift uses the places in $`D`$. Apply the [naming operator](grh_name.md) $`\mathcal N_D\bigl(\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})\bigr)`$ to the full adelic [vacuum](grh_vac_elem.md) $`\varphi^\circ_V`$ of $`V`$, and then apply the [integrated archimedean Heisenberg action](grh_integrated.md) of $`v_P`$ on $`V`$ to the resulting vector $`\mathcal N_D\bigl(\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})\bigr)\varphi^\circ_V`$. The naming operator $`\mathcal N_D`$ translates and averages on $`D\cup\overline D`$; thus the vacuum is left unchanged at finite places outside $`D\cup\overline D`$, whereas components at places in $`\overline D`$ can be shifted even though those places do not divide $`\mathfrak m`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L40-L40)

```lean
/-- The theta kernel θ^{S,T}_{a,b}[Ψ, P](g, (1, h)) for T = I_{n′} the sum of n′ norms and h a
finite adelic point of its unitary group. -/
abbrev modKernelI Ψ P g h := modKernel S (stdSpace E n') a b 𝔪 Ψ P g (1, h)
```
