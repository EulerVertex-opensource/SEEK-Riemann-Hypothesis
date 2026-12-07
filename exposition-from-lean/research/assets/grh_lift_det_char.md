---
type: lemma
title: "Common Shintani lifts for determinant characters"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_char_semidirect]
uses_definitions: [grh_char_name, grh_lift_2, grh_theta_char_2, grh_descends_on_coset]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lift_detChar"
  module: "Lib.LocalGL.Shintani.ShintaniLifting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/ShintaniLifting.lean"
  lines: "141-150"
  statement_hash: "e65c188f5099"
  proof_hash: "de4bf78684fb"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields with a $`k`$-algebra structure on $`k'`$. Let $`K`$ be an algebraically closed field with compatible algebra maps from $`k`$ and $`k'`$, so the map from $`k`$ to $`K`$ is the composite through $`k'`$. Let $`T:K\to\mathbb C`$ be an injective multiplicative character. Multiplicative characters of fields are extended by zero at zero.

For $`F=k`$ or $`k'`$, write $`i_F:F\to K`$ for its algebra map. If $`Q=|F|`$ and $`x^{Q-1}=1`$, let $`\theta_{Q,x}`$ denote the [character from a chosen exponent](../definitions/grh_theta_char_2.md) for $`T`$, the character $`T^a`$ for a chosen $`a\in\mathbb N`$ satisfying $`T(x)=\exp(2\pi i/(Q-1))^a`$. The [name](../definitions/grh_char_name.md) $`x_\psi=\mathrm{name}_T(\psi)\in F^\times`$ of a character $`\psi`$ of $`F`$ is the unique unit for which $`\theta_{Q,i_F(x_\psi)}\circ i_F=\psi`$. Let $`\chi`$ and $`\chi'`$ be multiplicative characters of $`k`$ and $`k'`$, respectively, and suppose the image of $`x_\chi`$ under $`k\to k'`$ is $`x_{\chi'}`$.

For every $`n\in\mathbb N`$, including $`n=0`$, set $`E_n=\mathrm{GL}_n(k')\rtimes\mathrm{Gal}(k'/k)`$, with the Galois group acting entrywise. There exists one finite $`\mathbb N`$-linear combination $`\Phi:E_n\to\mathbb C`$ of characters of finite-dimensional complex representations that satisfies the following condition for both $`(F,\psi)=(k,\chi)`$ and $`(F,\psi)=(k',\chi')`$. For every $`\sigma\in\mathrm{Gal}(k'/k)`$ whose fixed field is the image of $`F`$ in $`k'`$, every $`s\in E_n`$ projecting to $`\sigma`$, and every $`g\in\mathrm{GL}_n(F)`$ with $`s^{\mathrm{ord}(\sigma)}=(g_{k'},1)`$, one has $`\Phi(s)=\psi(\det g)`$. Here $`g_{k'}`$ is obtained by applying $`F\to k'`$ to the entries of $`g`$. Thus the determinant character $`\chi\circ\det`$ [lifts](../definitions/grh_lift_2.md) to $`\chi'\circ\det`$ over $`\mathbb N`$.

## Proof

Take $`\Phi(A,\sigma)=\chi'(\det A)`$. Put $`q=|k|`$, $`q'=|k'|`$, $`r=[k':k]`$ and $`x=i_k(x_\chi)=i_{k'}(x_{\chi'})`$. Since $`T`$ is injective and $`\exp(2\pi i/(q'-1))^{(q'-1)/(q-1)}=\exp(2\pi i/(q-1))`$, the exponent chosen for $`\chi'`$ is congruent modulo $`q'-1`$ to $`(q'-1)/(q-1)`$ times the one chosen for $`\chi`$, so $`\chi'(y)=\chi(y^{(q'-1)/(q-1)})=\chi(N_{k'/k}(y))`$. In particular $`\chi'\circ\det`$ is Galois invariant, so $`\Phi`$ is a one-dimensional character of $`E_n`$. If $`F=k'`$, then $`\sigma=1`$, $`s=(g,1)`$ and $`\Phi(s)=\chi'(\det g)`$. If $`F=k`$, then $`\sigma`$ generates $`\mathrm{Gal}(k'/k)`$, and for $`s=(A,\sigma)`$ the first component of $`s^r`$ is a product of $`A,\sigma(A),\ldots,\sigma^{r-1}(A)`$, so $`\det g=N_{k'/k}(\det A)`$ and $`\Phi(s)=\chi(\det g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/ShintaniLifting.lean#L141-L150)

```lean
/-- Let T be injective and χ, χ' multiplicative characters of k, k' with x_{χ'} = x_χ
(`charName`). Then χ∘det and χ'∘det form a lift by true characters, in every rank.

Known result: Shintani descent for GL_n(F_q), with the lift named. -/
lemma lift_detChar {χ χ'} (h : (charName T χ').1 = algebraMap k k' (charName T χ).1) : Lift ℕ
  (detChar χ) (detChar χ') := fun _ ↦ have ⟨_, a, e, f⟩ := exists_norm_char_semidirect _ ((thetaChar
    T (.card k) (algebraMap k K (charName T χ))).comp (.comp (algebraMap k' K) Matrix.detMonoidHom))
  ⟨_, a.mem_virtualChars, fun σ s ↦ by simp +contextual [DescendsOnCoset, f σ s _, RingHom.map_det,
    ← thetaChar_charName T, IsScalarTower.algebraMap_apply k k' K], .iff_comp_inl_eq_evalGL.2 (by
    ext g; simpa [← thetaChar_charName T, ↓← map_pow, AlgEquiv.map_det, norm_eq_prod_automorphisms,
      ← IsScalarTower.algebraMap_apply, ↓← algebraMap_norm_eq_pow_sum, *] using!
      (thetaChar_eq_apply_norm_pow T Finite.one_lt_card
      (algebraMap_pow_card_pred_eq_one (charName T χ)) Finite.one_lt_card
      natCard_eq_pow_finrank (pow_one _) (algebraMap_pow_card_pred_eq_one g.det)).symm)⟩
```
