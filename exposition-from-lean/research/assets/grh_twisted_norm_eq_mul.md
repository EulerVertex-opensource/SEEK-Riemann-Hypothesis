---
type: lemma
title: "Twisted norm factorization from root quotient identities"
status: draft
source:
  kind: note
depends_on: [grh_exists_unique_is_root_quotient, grh_is_root_quotient_map, grh_is_root_quotient_conj]
uses_definitions: [grh_is_root_quotient, grh_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRootQuotient.twistedNorm_eq_mul"
  module: "Lib.GaloisRep.BaseChange.UnitaryRoots"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/UnitaryRoots.lean"
  lines: "155-162"
  statement_hash: "fa850444b622"
  proof_hash: "e86ba27c1e9f"
---

## Statement

Let $`R`$ be a commutative ring with involution and $`n`$ a finite index set. Write $`X^*`$ for conjugate transpose on $`M_n(R)`$ and let $`U(I)=\{g\in\mathrm{GL}_n(R):g^*g=I\}`$. Let $`\gamma,a,c\in U(I)`$, let $`\sigma:R\to R`$ be a unital ring endomorphism, let $`z\in R[X]`$, and let $`p\in\mathbb N`$. Assume that $`\sigma`$ commutes with the involution. Write $`\sigma_U`$ for its entrywise action on $`U(I)`$ and $`S`$ for its coefficientwise action on $`R[X]`$. For a monoid endomorphism $`F`$, write $`\mathrm{N}_{F,k}(b)=bF(b)\cdots F^{k-1}(b)`$ for the [twisted norm](../definitions/grh_twisted_norm.md), with the factors in increasing iterate order and with $`\mathrm{N}_{F,0}(b)=1`$. For a polynomial $`q`$, write $`q(\gamma)`$ for its matrix evaluation at $`\gamma`$. Assume, in order, that

```math
\gamma\,\bigl(\mathrm{N}_{S,p}(z)(\gamma)\bigr)^*=\mathrm{N}_{S,p}(z)(\gamma),\qquad
\gamma c=c\,\sigma_U(\gamma),\qquad
a\,z(\gamma)^*=z(\gamma),
```

and that $`z(\gamma)`$ is invertible in $`M_n(R)`$. Then the following equality holds in $`U(I)`$.

```math
\mathrm{N}_{\sigma_U,p}(c)=\gamma\,\mathrm{N}_{\sigma_U,p}(a^{-1}c).
```

## Proof

For each $`k\ge 0`$, set $`Z_k=\mathrm{N}_{S,k}(z)`$, $`B_k=\mathrm{N}_{\sigma_U,k}(c)`$, $`D_k=\mathrm{N}_{\sigma_U,k}(a^{-1}c)`$, and $`Q_k=B_kD_k^{-1}`$. We prove by induction that $`Z_k(\gamma)`$ is invertible and that $`Q_k`$ is a [root quotient](../definitions/grh_is_root_quotient.md) of $`Z_k`$ at $`\gamma`$. The latter means $`Q_k Z_k(\gamma)^*=Z_k(\gamma)`$. At $`k=0`$, the polynomial is $`1`$ and all three group elements are the identity, so both assertions hold.

For the induction step, the successor formula for the twisted norm gives $`Z_{k+1}=zS(Z_k)`$, $`B_{k+1}=c\,\sigma_U(B_k)`$, and $`D_{k+1}=a^{-1}c\,\sigma_U(D_k)`$. Write $`\sigma_M`$ for entrywise application of $`\sigma`$ on all matrices. Since polynomial evaluation at a matrix commutes with a change of coefficients, $`S(Z_k)(\sigma_U(\gamma))=\sigma_M(Z_k(\gamma))`$. The entrywise map is a unital ring homomorphism and takes the inverse of $`Z_k(\gamma)`$ to an inverse of its image. The equality $`c\,\sigma_U(\gamma)=\gamma c`$ and the fact that polynomial evaluation preserves matrix intertwining give $`cS(Z_k)(\sigma_U(\gamma))=S(Z_k)(\gamma)c`$. Thus $`S(Z_k)(\gamma)`$ is conjugate by $`c`$ to an invertible matrix. Since matrix evaluation at $`\gamma`$ is multiplicative, $`Z_{k+1}(\gamma)=z(\gamma)S(Z_k)(\gamma)`$ is invertible as well.

By [preservation of root quotients under star-preserving homomorphisms](grh_is_root_quotient_map.md), $`\sigma_U(Q_k)`$ is a root quotient of $`S(Z_k)`$ at $`\sigma_U(\gamma)`$. By [preservation of root quotients under unitary conjugation](grh_is_root_quotient_conj.md) and $`\gamma c=c\,\sigma_U(\gamma)`$, the element $`c\,\sigma_U(Q_k)c^{-1}`$ is a root quotient of $`S(Z_k)`$ at $`\gamma`$. Write $`b=c\,\sigma_U(Q_k)c^{-1}`$, $`W=S(Z_k)(\gamma)`$, and $`Z=z(\gamma)`$, so that $`bW^*=W`$ and $`aZ^*=Z`$. Since $`\gamma\in U(I)`$ satisfies $`\gamma^*=\gamma^{-1}`$, the matrices $`\gamma`$ and $`\gamma^*`$ commute. Because scalar matrices are central in $`M_n(R)`$ and conjugate transpose is additive, anti-multiplicative, and maps scalar matrices to scalar matrices, $`W^*`$ is a polynomial in $`\gamma^*`$ with scalar coefficients and therefore commutes with the polynomial $`Z`$ in $`\gamma`$, giving $`ZW^*=W^*Z`$. Since $`Z_{k+1}=zS(Z_k)=S(Z_k)z`$ in $`R[X]`$, matrix evaluation at $`\gamma`$ gives $`Z_{k+1}(\gamma)=WZ`$, and hence $`(ba)Z_{k+1}(\gamma)^*=ba(WZ)^*=baZ^*W^*=bZW^*=bW^*Z=WZ=Z_{k+1}(\gamma)`$. Thus $`c\,\sigma_U(Q_k)c^{-1}a`$ is a root quotient of $`Z_{k+1}`$ at $`\gamma`$. The group recurrences give

```math
Q_{k+1}=c\,\sigma_U(B_k)\sigma_U(D_k)^{-1}c^{-1}a
       =c\,\sigma_U(B_kD_k^{-1})c^{-1}a
       =c\,\sigma_U(Q_k)c^{-1}a.
```

This proves the induction. At $`k=p`$, both $`Q_p`$ and $`\gamma`$ are unitary root quotients of $`Z_p`$ at $`\gamma`$, the first by induction and the second by hypothesis. Since $`Z_p(\gamma)`$ is invertible, the [uniqueness of the unitary root quotient](grh_exists_unique_is_root_quotient.md) gives $`Q_p=\gamma`$. Multiplying $`B_pD_p^{-1}=\gamma`$ on the right by $`D_p`$ yields the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/UnitaryRoots.lean#L155-L162)

```lean
lemma IsRootQuotient.twistedNorm_eq_mul (h : IsRootQuotient γ (twistedNorm (.map σ) p z) γ) (hc :
  γ * c = c * mapEnd hσ γ) (ha : IsRootQuotient γ z a) (hu : IsUnit (aeval γ.1.1 z)) : twistedNorm
  (mapEnd hσ) p c = γ * twistedNorm (mapEnd hσ) p (a⁻¹ * c) := eq_mul_of_mul_inv_eq (And.elim
  (existsUnique_isRootQuotient · |>.unique · h) (p.rec (by simp [twistedNorm]) fun _ ih ↦ by
  erw [twistedNorm_succ' (mapRingHom σ).1, mul_comm]
  simpa [*, aeval_semiconj (x := γ.1.1.map σ) congr($hc.1.1).symm, twistedNorm_succ']
  using! ih.imp (c.1.isUnit.mul ∘ .map σ.mapMatrix)
    (isRootQuotient_map hσ · |> isRootQuotient_conj hc |>.mul ha)))
```
