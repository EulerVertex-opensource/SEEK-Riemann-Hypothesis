---
type: lemma
title: "Equivariance of Heisenberg integration for the right archimedean factor"
status: draft
source:
  kind: note
depends_on: [grh_det_snd, grh_omega_integrated]
uses_definitions: [grh_has_weight, grh_pair_weil, grh_integrated, grh_real_pair_weil, grh_weil_data, grh_space_2, grh_space_hom, grh_space_omega, grh_real_weil]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_integrated_right"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "106-107"
  statement_hash: "009b0f994a62"
  proof_hash: "f5247bad4280"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Write $`V_E^\infty`$ for its set of infinite places. Let $`n,n'`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$ be sign vectors, and let $`\gamma:V_E^\infty\to\mathbb Z`$. Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) with signs $`s`$ and $`s'`$ respectively. In each frame the Gram matrix is the diagonal matrix of the given signs at every infinite place and the identity at the finite places. Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), with signs $`s'_i s_j`$ on $`n'\times n`$.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the diagonally embedded norm-one elements of $`E`$. For each finite place $`w`$, let $`\psi_w:k_w\to\mathbb C`$ be a multiplicative character of the residue field $`k_w`$. Fix $`f\in\mathcal S(V)`$, the adelic vacuum model of $`V`$. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame residue characters $`\psi`$. This means that $`\psi_w`$ is trivial for all but finitely many $`w`$ and that, on any norm-one adele $`u`$ with integral finite part $`u_f`$, the value of $`a`$ is
```math
a(u)=\left(\prod_{\tau\in V_E^\infty}u_\tau^{\gamma(\tau)}\right)\prod_w^{\mathrm f}\psi_w(u_f\bmod w),
```
where $`\prod^{\mathrm f}`$ is the finite product of factors different from $`1`$.

Let $`\varepsilon`$ be the signs $`s'_i s_j`$ repeated at each infinite place. For every $`h\in\prod_{\tau\in V_E^\infty}U(\mathrm{diag}s')`$ and every $`v`$ in the Fock space for the signs $`\varepsilon`$, one has
```math
\omega_{a,b}\bigl(1,(h,1)\bigr)\,I_V(v)f
=I_V\bigl(\omega^\infty_{\gamma,0}(1,h)v\bigr)f.
```
Here $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$, $`\omega^\infty_{\gamma,0}`$ is the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md) with weights $`(\gamma,0)`$, and $`I_V(v)f`$ is the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), the integral of $`v(y)`$ times the archimedean Heisenberg translate of $`f`$ in Fock coordinates. The argument $`(1,(h,1))`$ is the identity in the $`S`$-group paired with the element of the $`T`$-group having archimedean component $`h`$ and finite component $`1`$.

## Proof

Put $`p=(1,(h,1))`$, $`q=\rho_{\mathrm{Hom}}(p)`$, where $`\rho_{\mathrm{Hom}}`$ is the action on the Hom space, and $`u=\det(h,1)`$. By the definition of $`\omega_{a,b}`$, the operator $`\omega_{a,b}(p)`$ is $`a(u)b(\det 1)^{-1}\omega_V(q)`$, where $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md) of $`V`$. The determinant and $`b`$ are homomorphisms, so $`b(\det 1)=1`$. Computing components, $`u_\tau=\det h_\tau`$, and the [finite component of the adelic unitary determinant](grh_det_snd.md) gives $`u_f=1`$. Thus $`u_f`$ is integral and reduces to $`1`$ at every finite place. Each $`\psi_w`$ sends $`1`$ to $`1`$, so the weight condition gives
```math
a(u)=c_h,\qquad c_h=\prod_{\tau\in V_E^\infty}(\det h_\tau)^{\gamma(\tau)}.
```

The map $`\rho_{\mathrm{Hom}}`$ is given in the adelic frames by the Kronecker product homomorphism, which sends $`(g,k)`$ to $`k\otimes(g^{-1})^{\mathsf T}`$. At the finite adeles both matrices in this Kronecker product are identities, so $`q_f=1`$. At the infinite place $`\tau`$ the product is $`h_\tau\otimes I_n`$, acting on an $`n'\times n`$ matrix $`z`$ by $`z\mapsto h_\tau z`$. By the definitions of the Kronecker pair homomorphism $`\rho^{\mathbb C}_{\mathrm{Hom}}`$ and the archimedean pair homomorphism $`\rho_{\mathrm{Hom},\infty}`$, the block-diagonal sum $`A=\bigoplus_\tau(q_\infty)_\tau`$ is therefore exactly $`\rho_{\mathrm{Hom},\infty}(1,h)`$.

Now the [equivariance of the integrated Fock action under the adelic Weil representation](grh_omega_integrated.md) gives
```math
\omega_V(q)I_V(v)f
=I_V\bigl(\omega^\infty_\varepsilon(A)v\bigr)\bigl(\omega_V((1,q_f))f\bigr)
=I_V\bigl(\omega^\infty_\varepsilon(A)v\bigr)f,
```
since $`q_f=1`$ and $`\omega_V`$ sends the group identity to the identity operator; here $`\omega^\infty_\varepsilon`$ is the [Fock-model Weil representation](../definitions/grh_real_weil.md). In the definition of $`\omega^\infty_{\gamma,0}`$, the determinant factor at $`(1,h)`$ with weights $`(\gamma,0)`$ is $`c_h`$, and its Fock operator is $`\omega^\infty_\varepsilon(A)`$. Consequently, complex linearity of $`I_V`$ in its first argument gives
```math
\omega_{a,b}(p)I_V(v)f
=c_h I_V\bigl(\omega^\infty_\varepsilon(A)v\bigr)f
=I_V\bigl(\omega^\infty_{\gamma,0}(1,h)v\bigr)f.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L106-L107)

```lean
lemma pairWeil_integrated_right {f} [ha : HasWeight a γ ψ] h v : pairWeil S T a b (1, h, 1)
  (integrated _ v f) = integrated _ (realPairWeil γ 0 (1, h) v) f := by simp [← Submonoid.one_def]
```
