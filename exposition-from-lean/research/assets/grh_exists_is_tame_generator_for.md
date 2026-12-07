---
type: lemma
title: "Existence of a tame generator at a place above a finite prime"
status: draft
source:
  kind: note
depends_on: [lib_decomposition_inertia_algebraic_closure, lib_infinite_galois_theory]
uses_definitions: [grh_is_tame_generator_for, grh_of_base, grh_root_pow_hom, grh_is_pro_galois, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isTameGeneratorFor"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "26-30"
  statement_hash: "a35a2624204e"
  proof_hash: "8f17c2483901"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a specified embedding $`\iota:K\hookrightarrow\Omega`$. Let $`G`$ be a compact, totally disconnected topological group acting by field automorphisms on the Galois extension $`\Omega/K`$ as its Galois group, with open stabilizers for all elements of $`\Omega`$; that is, $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Let $`m`$ be a positive integer, and let $`\zeta_m\in\Omega^\times`$ be the fixed primitive $`m`$-th root of unity given by $`\zeta_m=\zeta_m^{1}`$, the image of $`1\in\mathbb Z/m\mathbb Z`$ under the [chosen embedding](../definitions/grh_root_pow_hom.md) $`k\mapsto\zeta_m^{k}`$, written multiplicatively.

Let $`v`$ be a nonzero prime ideal of $`\mathcal O_K`$, and let $`B`$ be a valuation subring of $`\Omega`$ with multiplicative valuation $`w_B`$. Suppose that for every $`a\in\mathcal O_K`$, one has $`w_B(\iota(a))<1`$ if and only if $`a\in v`$. Then there exists $`\gamma\in G`$ in the inertia group of $`B`$, and there exist $`\pi\in K^\times`$ and $`y\in\Omega^\times`$ such that $`\pi`$ is a uniformizer of $`K`$ for the valuation induced by $`B`$ and
```math
y^m=\iota(\pi),\qquad \frac{\gamma(y)}{y}=\zeta_m.
```
Here the uniformizer condition means that for every $`x\in K`$, $`w_B(\iota(x))<1`$ if and only if $`w_B(\iota(x))\le w_B(\iota(\pi))`$. Inertia consists of the elements of $`G`$ that stabilize $`B`$ and act trivially on its residue field.

## Proof

Identify $`K`$ with $`\iota(K)\subseteq\Omega`$. The action of $`G`$ gives a continuous injective homomorphism $`G\to\mathrm{Gal}(\Omega/K)`$ into the Galois group with the Krull topology, since point stabilizers in $`G`$ are open and $`\mathrm{Gal}(\Omega/M)`$ for a finite subextension $`M/K`$ is a finite intersection of point stabilizers. Because $`G`$ is compact and $`\mathrm{Gal}(\Omega/K)`$ is Hausdorff by the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), the image is closed with fixed field $`\Omega^G=K`$, so by the same theorem the map is surjective and hence a topological isomorphism $`G\cong\mathrm{Gal}(\Omega/K)`$.

Since $`B`$ is a valuation subring of $`\Omega`$, it contains $`\mathbb Z`$ and is integrally closed in $`\Omega`$, so $`\iota(\mathcal O_K)\subseteq B`$. Thus $`\iota^{-1}(B)`$ is a valuation ring of $`K`$ containing $`\mathcal O_K`$ whose maximal ideal meets $`\mathcal O_K`$ in $`v`$, which forces $`\iota^{-1}(B)=\mathcal O_{K,v}`$, a discrete valuation ring. Choose a uniformizer $`\pi\in K^\times`$ of $`\mathcal O_{K,v}`$ (so for $`x\in K`$, $`w_B(\iota(x))<1`$ if and only if $`x\in\pi\mathcal O_{K,v}`$, equivalently $`w_B(\iota(x))\le w_B(\iota(\pi))`$). Since $`\Omega`$ is algebraically closed and $`\iota(\pi)\ne 0`$, choose $`y\in\Omega^\times`$ with $`y^m=\iota(\pi)`$.

Applying [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$ to $`\overline K=\Omega`$ and $`\mathcal O_w=B`$ lying over $`\mathfrak p=v`$, the inertia group $`I\le G`$ of $`B`$ is closed in $`G`$. Let $`F=\Omega^I`$ be its fixed field. For every finite subextension $`K\subseteq L\subseteq F`$, set $`U=\mathrm{Gal}(\Omega/L)`$ and $`\mathfrak P_L=\mathfrak m_B\cap\mathcal O_L`$, where $`\mathfrak m_B`$ is the maximal ideal of $`B`$. Since $`I`$ fixes $`L`$ pointwise, we have $`I\subseteq U`$, so part 4 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$ gives

```math
e(\mathfrak P_L\mid v)=[I:I\cap U]=1.
```

As above, $`B\cap L=\mathcal O_{L,\mathfrak P_L}`$. Because $`e(\mathfrak P_L\mid v)=1`$, the normalized additive valuation on $`L`$ at $`\mathfrak P_L`$ restricts to the normalized additive valuation on $`K`$ at $`v`$, so it has value group $`\mathbb Z`$ on $`L`$ with $`\iota(\pi)`$ of valuation $`1`$; equivalently, $`\mathfrak m_B\cap L=\iota(\pi)(B\cap L)`$. Since $`F`$ is the directed union of its finite subextensions $`L/K`$, we have $`B\cap F=\bigcup_L(B\cap L)`$ with maximal ideal $`\mathfrak m_B\cap F=\bigcup_L(\mathfrak m_B\cap L)=\iota(\pi)(B\cap F)`$, and every nonzero element of $`F`$ equals $`\iota(\pi)^n u`$ for a unique $`n\in\mathbb Z`$ and $`u\in(B\cap F)^\times`$. Thus $`B\cap F`$ is a discrete valuation ring with uniformizer $`\iota(\pi)`$.

Consequently, $`X^m-\iota(\pi)\in(B\cap F)[X]`$ is monic and Eisenstein at the prime ideal $`(\iota(\pi))=\mathfrak m_B\cap F`$ of the discrete valuation ring $`B\cap F`$ (every non-leading coefficient lies in $`(\iota(\pi))`$, and $`-\iota(\pi)\notin(\iota(\pi))^2`$), so it is irreducible over $`F`$ by Eisenstein's criterion and Gauss's lemma. Because $`I`$ is closed in $`G\cong\mathrm{Gal}(\Omega/K)`$, the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) gives $`I=\mathrm{Gal}(\Omega/F)`$. Since $`\Omega`$ is algebraically closed of characteristic $`0`$, the extension $`\Omega/F`$ is Galois, so $`I=\mathrm{Gal}(\Omega/F)`$ acts transitively on the roots of $`X^m-\iota(\pi)`$ in $`\Omega`$. Because $`\zeta_m^m=1`$, both $`y`$ and $`\zeta_m y`$ are roots of $`X^m-\iota(\pi)`$ in $`\Omega`$, so there exists $`\gamma\in I`$ with $`\gamma(y)=\zeta_m y`$, giving $`\gamma(y)/y=\zeta_m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L26-L30)

```lean
/-- For B above a prime v of K, some γ in the inertia group of B multiplies an m-th root of some
uniformiser of K by the fixed primitive m-th root of unity given by `rootPowHom`. -/
lemma exists_isTameGeneratorFor (h : IsPlaceOver B v) : ∃ γ : G, IsTameGeneratorFor m B γ :=
  (h.exists_uniformiser G).rec fun π ⟨a, u⟩ ↦ ((DiscreteUnits.ofBase G Ω π).1.exists_nsmul out).rec
  fun y hy ↦ ((h.decompGroup_spec G).1.exists_inertia_smul_eq_of_pow_eq u (pos m) congr($hy.1) (y :=
  ((rootPowHom Ω m).1 1 + y).toMul) (mod_cast by simp [mul_pow,
  (isPrimitiveRoot_rootPowHom_one ..).1])).rec (⟨·, ·.1, π, y, h.isUniformiser_iff.2 a, by aesop⟩)
```
