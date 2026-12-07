---
type: lemma
title: "Character values on norm-one adeles with trivial archimedean part retain absolute value one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.HasWeight.norm_map_eq_one"
  module: "Lib.ClassField.HeckeCharacter.CharacterConjugates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterConjugates.lean"
  lines: "140-143"
  statement_hash: "85b5ccedc1b3"
  proof_hash: "afdaea2a5f83"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v:E\to\mathbb C`$ inducing each infinite place $`v`$. Write $`\mathbb A_E=(\prod_{v\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Write $`U(1)(\mathbb A_E)`$ for the unitary elements of $`\mathbb A_E`$ and $`E^1`$ for the unitary elements of $`E`$, those satisfying $`a^*a=aa^*=1`$. On $`\mathbb A_E`$ the involution is complex conjugation on each infinite factor and the involution induced by CM conjugation on the finite adeles.

Let $`\mu:U(1)(\mathbb A_E)\to S^1`$ be a continuous multiplicative character that is trivial on the elements in the diagonal image of $`E`$. Let $`e`$ assign an integer to each infinite place $`v`$, and for each finite place $`w`$ let $`\psi_w`$ be a complex-valued multiplicative character of the residue field $`k_w`$ of $`E_w`$. Assume $`\mu`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$. Thus $`\psi_w`$ is trivial for all but finitely many $`w`$, and for every $`a\in U(1)(\mathbb A_E)`$ with integral finite part $`a_f`$ one has, after viewing $`\mu(a)`$ in $`\mathbb C`$,

```math
\mu(a)=\left(\prod_{v\mid\infty}a_v^{e(v)}\right)\prod^{\mathrm{fin}}_{w\text{ finite}}\psi_w(a_f\bmod w).
```

Here $`a_f\bmod w`$ is the residue of the $`w`$-component of $`a_f`$, and the finite product over all finite places multiplies the factors different from $`1`$ when there are finitely many and takes the value $`1`$ otherwise.

Let $`u\in U(1)(\mathbb A_E)`$ have archimedean component $`1`$, meaning $`u_v=1`$ at every infinite place. For every unital ring homomorphism $`\sigma:\mathbb C\to\mathbb C`$, one has $`|\sigma(\mu(u))|=1`$, with $`\mu(u)`$ viewed as a complex number.

## Proof

Let $`S=\{w:\psi_w\neq 1\}`$, which is finite by the weight hypothesis. Let $`U(1)(E)\subset U(1)(\mathbb A_E)`$ be the subgroup of elements in the diagonal image of $`E`$ (equivalently, of $`E^1`$, since the diagonal embedding is injective and commutes with conjugation), and let $`K_S\subset U(1)(\mathbb A_E)`$ be the subgroup of elements whose finite part lies in $`\widehat{\mathcal O}_E`$ and reduces to $`1`$ modulo every $`w\in S`$. Since $`\widehat{\mathcal O}_E`$ is open in $`\mathbb A_{E,f}`$ and the congruence conditions at the finitely many places in $`S`$ are open, $`K_S`$ is an open subgroup of $`U(1)(\mathbb A_E)`$.

We show that the subgroup $`U(1)(E)\cdot K_S`$ has finite index in $`U(1)(\mathbb A_E)`$. Consider the continuous homomorphism $`f:\mathbb A_{E,f}^\times\to U(1)(\mathbb A_E)`$ given by $`f(y)=(1,y/\bar y)`$. For any $`x\in U(1)(\mathbb A_E)`$, its finite part satisfies $`x_f\bar x_f=1`$, so by Hilbert's Theorem 90 for finite ideles (applied to CM conjugation) there exists $`y\in\mathbb A_{E,f}^\times`$ with $`x_f=y/\bar y`$. Then $`xf(y)^{-1}`$ has finite part $`1`$, hence lies in $`K_S\subset U(1)(E)\cdot K_S`$, so $`f`$ induces a surjection from $`\mathbb A_{E,f}^\times/H`$ onto $`U(1)(\mathbb A_E)/(U(1)(E)\cdot K_S)`$, where $`H=f^{-1}(U(1)(E)\cdot K_S)`$. Because $`K_S`$ is open and $`f`$ is continuous, $`H`$ is an open subgroup of $`\mathbb A_{E,f}^\times`$. Moreover, for every principal idele $`a\in E^\times`$, the diagonal image of $`a/\bar a\in E^1`$ lies in $`U(1)(E)`$ and has the same finite part as $`f(a)`$, so $`f(a)`$ differs from it by an element with finite part $`1`$ (hence in $`K_S`$), giving $`E^\times\subset H`$. Since $`H`$ is open, $`H\cap\widehat{\mathcal O}_E^\times`$ has finite index in the compact group $`\widehat{\mathcal O}_E^\times`$, and since the ideal class group $`\mathbb A_{E,f}^\times/(E^\times\cdot\widehat{\mathcal O}_E^\times)`$ is finite, $`H`$ has finite index in $`\mathbb A_{E,f}^\times`$. Therefore $`U(1)(E)\cdot K_S`$ has finite index $`n\ge 1`$ in $`U(1)(\mathbb A_E)`$.

Consequently $`u^n\in U(1)(E)\cdot K_S`$, so we may write $`u^n=ab`$ with $`a\in U(1)(E)`$ and $`b\in K_S`$. Write $`a^{-1}\in U(1)(E)`$ as the diagonal image of $`\gamma\in E^1`$. Then $`b=a^{-1}u^n\in K_S`$ has archimedean component $`b_v=\Phi_v(\gamma)u_v^n=\Phi_v(\gamma)`$ (since $`u_v=1`$ for every $`v\mid\infty`$) and integral finite part $`b_f`$ congruent to $`1`$ modulo every $`w\in S`$. Since $`\mu`$ is trivial on $`U(1)(E)`$, we have $`\mu(b)=\mu(a^{-1})\mu(u)^n=\mu(u)^n`$. We now apply the weight formula to $`b`$: for each $`w\in S`$, $`b_f\bmod w=1`$, so $`\psi_w(b_f\bmod w)=1`$; for each $`w\notin S`$, $`\psi_w=1`$ is the trivial multiplicative character, and since $`b\in U(1)(\mathbb A_E)`$ with $`b_f\in\widehat{\mathcal O}_E`$ has $`\bar b_f\in\widehat{\mathcal O}_E`$ and $`b_f\bar b_f=1`$, the residue $`b_f\bmod w`$ is a unit (nonzero) in $`k_w`$, so again $`\psi_w(b_f\bmod w)=1`$. Hence the finite product over $`w`$ equals $`1`$, and the weight formula yields

```math
\mu(u)^n=\mu(b)=\prod_{v\mid\infty}\Phi_v(\gamma)^{e(v)}.
```

Each $`\sigma\circ\Phi_v`$ is a complex embedding of the CM field $`E`$, so it commutes with complex conjugation, and since $`\gamma\bar\gamma=1`$ we obtain $`|\sigma(\Phi_v(\gamma))|^2=\sigma(\Phi_v(\gamma))\overline{\sigma(\Phi_v(\gamma))}=\sigma(\Phi_v(\gamma\bar\gamma))=1`$, whence $`|\sigma(\Phi_v(\gamma))|=1`$ for every $`v\mid\infty`$. Applying $`|\sigma(\cdot)|`$ to the power identity gives $`|\sigma(\mu(u))|^n=1`$, and since $`|\sigma(\mu(u))|\ge 0`$ and $`n>0`$, it follows that $`|\sigma(\mu(u))|=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/CharacterConjugates.lean#L140-L143)

```lean
/-- Let μ have weight e and tame part ψ. If u ∈ U(1)(𝔸) has archimedean component 1, then
|σ(μ(u))| = 1 for every ring homomorphism σ : ℂ → ℂ. -/
lemma AutChar.HasWeight.norm_map_eq_one [h : μ.HasWeight e ψ] u (hu : u.1.1 = 1) {F} [FunLike F ℂ ℂ]
  [RingHomClass F ℂ ℂ] (σ : F) : ‖σ (μ.1 u)‖ = 1 := (h.exists_pow_eq_prod u hu).elim fun _ ⟨n, _, _,
  H⟩ ↦ by simpa [pow_eq_one_iff_of_nonneg, n.ne', by simpa using
  (norm_map_unitary <| .comp σ <| @Φ E _ _ ·)] using congr(‖σ $H‖)
```
