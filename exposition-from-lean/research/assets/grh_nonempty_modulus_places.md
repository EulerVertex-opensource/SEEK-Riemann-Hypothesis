---
type: lemma
title: "Existence of a finite prime divisor of the level modulus"
status: draft
source:
  kind: note
depends_on: [grh_exists_nat_cast_mem, grh_prod_places_le_iff]
uses_definitions: [grh_data_u1d52a, grh_chosen_equiv, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_modulus_places, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nonempty_modulus_places"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "48-50"
  statement_hash: "5e38d60ff39c"
  proof_hash: "a8cfe86a8234"
---

## Statement

Let $`P`$ be a parameter record, $`D`$ an admissible datum for $`P`$, $`\vartheta`$ a tame character datum of $`D`$ with finite set of places $`Q`$, $`c\in\mathbb N`$, and $`b\in\{\mathrm{false},\mathrm{true}\}`$. Assume $`c\ne 0`$. Write $`E=E_D`$ and let $`\mathfrak p_w\subseteq\mathcal O_E`$ be the nonzero prime ideal corresponding to a finite place $`w`$ of $`E`$.

For $`i\in\{0,1\}`$, let $`C_i`$ be the finite set of places $`w`$ for which $`\mathfrak p_w`$ contains both the image of $`g_i`$ and the complex conjugate of the image of $`\pi_G`$. Set $`M=\prod_{i\in\{0,1\}}\prod_{w\in C_i}\mathfrak p_w`$. Let $`T_b`$ be the product of $`\mathfrak p_w`$ over $`w\in Q`$ if $`b=\mathrm{true}`$ and the unit ideal if $`b=\mathrm{false}`$, with the empty product also taken to be the unit ideal. The modulus $`\mathfrak m(D,\vartheta,c,b)`$ has underlying ideal $`M^cT_b`$. There exists a finite place $`w`$ of $`E`$ such that $`M^cT_b\subseteq\mathfrak p_w`$.

## Proof

Let $`K=\mathbb Q(i\sqrt d)`$, let $`j\colon K\hookrightarrow E`$ be the structural embedding, and let $`\iota\colon\mathcal O_K\to\mathcal O_E`$ be its restriction. Write $`c_K`$ and $`c_E`$ for complex conjugation on $`K`$ and $`E`$, respectively ([Definition A.302](../definitions/grh_pi_g_bar.md)). Choose a complex embedding $`\sigma\colon E\hookrightarrow\mathbb C`$. Then $`\sigma(c_E(x))=\overline{\sigma(x)}`$. Indeed, $`\sigma`$ is real on the totally real subfield of $`E`$, and the two extensions of this real embedding to $`E`$ are $`\sigma`$ and its complex conjugate. They are distinct because $`E`$ is totally imaginary, so the nontrivial involution $`c_E`$ interchanges them.

Set $`\alpha=i\sqrt d`$. Since $`\sigma(j(\alpha))^2=-d`$ and $`d>0`$, the number $`\sigma(j(\alpha))`$ is purely imaginary. Thus $`c_E(j(\alpha))=-j(\alpha)=j(c_K(\alpha))`$. Both $`c_E\circ j`$ and $`j\circ c_K`$ fix $`\mathbb Q`$, so they agree on $`K=\mathbb Q(\alpha)`$. Restricting to $`\mathcal O_K`$ gives $`c_E\circ\iota=\iota\circ c_K`$. Apply $`\iota`$ to the admissibility identity $`\pi_G c_K(\pi_G)=g_0g_1`$ from [Definition A.373](../definitions/grh_data_2.md). With $`a=\iota(\pi_G)`$, this gives

```math
a\,c_E(a)=(g_0\cdot1_{\mathcal O_E})(g_1\cdot1_{\mathcal O_E}).
```

By [Definition A.373](../definitions/grh_data_2.md), $`g_0`$ is a rational prime. By lying-over, as in the proof of [Lemma A.22](grh_exists_nat_cast_mem.md), choose a prime ideal $`\mathfrak q`$ of $`\mathcal O_E`$ with $`\mathfrak q\cap\mathbb Z=(g_0)`$. It is nonzero since it contains $`g_0\cdot1_{\mathcal O_E}`$. The displayed identity and primality give $`a\in\mathfrak q`$ or $`c_E(a)\in\mathfrak q`$. If $`c_E(a)\in\mathfrak q`$, use $`\mathfrak q`$. Otherwise use $`c_E^{-1}(\mathfrak q)`$, which contains $`c_E(a)`$ because $`c_E^2=\mathrm{id}`$ and $`a\in\mathfrak q`$. This inverse image is a nonzero prime over $`(g_0)`$ because $`c_E`$ is an automorphism fixing $`\mathbb Z`$. In either case the resulting ideal $`\mathfrak p_{w_0}`$ defines a finite place $`w_0\in C_0`$, so it is a factor of $`M`$.

For ideals $`A,B\subseteq\mathcal O_E`$, every product of an element of $`A`$ and an element of $`B`$ lies in $`A`$, as does every finite sum of such products. Thus $`AB\subseteq A`$. Since $`c\ne0`$, write $`c=k+1`$ with $`k\in\mathbb N`$. Applying this containment to the factor $`\mathfrak p_{w_0}`$ of $`M`$, to $`M^c=M M^k`$, and to $`M^cT_b`$ gives

```math
M^cT_b\subseteq M^c\subseteq M\subseteq\mathfrak p_{w_0}.
```

By [Definition A.425](../definitions/grh_data_u1d52a.md), the level modulus has underlying ideal $`M^cT_b`$. Thus $`w_0`$ is a finite place dividing it by [Definition A.264](../definitions/grh_modulus_places.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L48-L50)

```lean
lemma nonempty_modulus_places {D ϑ c b} [NeZero c] : Nonempty (@𝔪 P D ϑ c b).places :=
    ⟨_, mul_le_left.trans
  ((pow_le_self NeZero.out).trans (prod_places_le_iff.2 ⟨⟨0, chosenEquiv _ 1⟩, rfl⟩))⟩
```
