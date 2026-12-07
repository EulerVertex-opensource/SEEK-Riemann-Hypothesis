---
type: definition
title: "Determinant-twisted real Weil representation of the unitary pair"
status: draft
depends_on: [grh_real_weil, grh_pair_fock]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realPairWeil"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "35-37"
  statement_hash: "0d6695765684"
  proof_hash: "f97a87c6faef"
---

## Statement

Let $`E`$ be a number field with set of infinite places $`V_E^\infty`$. Let $`n,n'`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions, and then take two integer-valued weights $`\gamma,\gamma'\colon V_E^\infty\to\mathbb Z`$. Write $`U(J)=\{g\in\mathrm{GL}(\mathbb C)\mid g^*Jg=J\}`$ on the index set of $`J`$, where $`g^*`$ is the conjugate transpose. The two groups are $`G_\infty(E,s)=\prod_{w\in V_E^\infty}U(\mathrm{diag}(s))`$ and $`G_\infty(E,s')=\prod_{w\in V_E^\infty}U(\mathrm{diag}(s'))`$.

Put $`I=V_E^\infty\times(n'\times n)`$ and $`\varepsilon_{(w,(i,j))}=s'(i)s(j)`$. The [Fock space of the pair](grh_pair_fock.md) $`\mathcal F_{s,s'}`$ is the Fock model on $`\mathbb C^I`$ with sign matrix $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, measure $`\mu=\pi^{-|I|}`$ times Lebesgue measure, Gaussian $`e(u)=\exp(-\tfrac12\sum_{k\in I}|u_k|^2)`$, and bicharacter $`\beta(v,u)=\exp((u^*J_\varepsilon v-v^*J_\varepsilon u)/2)`$. Its elements are $`\mu`$-integrable functions $`c\colon\mathbb C^I\to\mathbb C`$ satisfying
```math
c(u)=\int_{\mathbb C^I}c(v)\,\beta(v,u)\,e(u-v)\,d\mu(v)\qquad\text{for every }u\in\mathbb C^I.
```
It carries the $`L^1(\mu)`$ norm.

For $`x=(x_w)_w\in G_\infty(E,s)`$ and $`y=(y_w)_w\in G_\infty(E,s')`$, let $`A_{x,y}=\rho_{\mathrm{Hom},\infty}(x,y)\in U(J_\varepsilon)`$ be the block diagonal matrix whose block at $`w`$ acts on $`n'\times n`$ matrices by $`z_w\mapsto y_wz_wx_w^{-1}`$. We write $`\omega^\infty_{\gamma,\gamma'}`$ for the determinant-twisted real Weil representation attached to $`(\gamma,\gamma')`$: the monoid homomorphism from $`G_\infty(E,s)\times G_\infty(E,s')`$ to the continuous complex-linear endomorphisms of $`\mathcal F_{s,s'}`$, with defining value
```math
\omega^\infty_{\gamma,\gamma'}(x,y)=\left(\prod_{w\in V_E^\infty}(\det y_w)^{\gamma(w)}(\det x_w)^{-\gamma'(w)}\right)\omega^\infty_\varepsilon(A_{x,y}).
```
The product is a complex scalar multiplying the operator. The determinants are nonzero, so negative integer powers are reciprocal powers. The untwisted operator $`\omega^\infty_\varepsilon(A)`$ of the [Fock-model Weil representation](grh_real_weil.md) sends $`c`$ to the integral of $`c(v)`$ times the Heisenberg translate $`\rho(Av)e`$ of the Gaussian against $`\mu`$, multiplied by $`\overline{\det D(A)}`$, where $`D(A)`$ is the principal block on the coordinates of sign $`-1`$. Empty products and determinants of empty blocks equal $`1`$.

The homomorphism laws are $`\omega^\infty_{\gamma,\gamma'}(1,1)=\mathrm{id}_{\mathcal F_{s,s'}}`$ and $`\omega^\infty_{\gamma,\gamma'}(pq)=\omega^\infty_{\gamma,\gamma'}(p)\circ\omega^\infty_{\gamma,\gamma'}(q)`$ for all pairs $`p,q`$ in the domain, with componentwise multiplication in the domain and composition in the codomain.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L35-L37)

```lean
/-- The real Weil representation of the pair with weights γ, γ′: (x, y) acts by ∏_w (det
y_w)^{γ_w} (det x_w)^{−γ′_w} times the Fock operator of z ↦ y z x⁻¹. -/
@[simps! -isSimp apply_apply] def realPairWeil := (⟨⟨fun p ↦ (∏ w, (p.2 w).1.1.det ^ γ w *
  (p.1 w).1.1.det ^ (-γ' w)) • realWeil (pairHomInf p), by simp⟩, by
  simp_intro .. [mul_zpow]; module⟩ : _ →* PairFock E s s' →L[ℂ] PairFock ..)
```
