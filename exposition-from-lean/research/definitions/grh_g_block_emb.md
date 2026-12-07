---
type: definition
title: "Block-diagonal homomorphism of adelic unitary groups"
status: draft
source:
  kind: note
  location: "Appendix A, item A.235 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "G.blockEmb"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "57-60"
---

## Statement

This homomorphism takes a pair of elements to their block-diagonal sum and then reindexes its coordinates by the specified bijection.

Let $`E`$ be a CM number field, let $`n,n_2,n_1`$ be finite types, and let $`s:n\to\mathbb Z^\times`$, $`s_2:n_2\to\mathbb Z^\times`$, and $`s_1:n_1\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$. Given a bijection $`e:n_1\sqcup n_2\to n`$ satisfying $`s\circ e=s_1\oplus s_2`$, write $`R_e`$ for the relabelling map and $`\mathrm{diag}_{G}`$ for the block sum of group elements, and define

```math
\mathord{\oplus}_e:G(E,s_1)\times G(E,s_2)\longrightarrow G(E,s),\qquad
(g_1,g_2)\longmapsto R_e\bigl(\mathrm{diag}_{G}(g_1,g_2)\bigr).
```

Here, for any finite index type $`I`$ and sign function $`t:I\to\mathbb Z^\times`$, the adelic unitary group $`G(E,t)`$ is the product group

```math
G(E,t)=G_{\infty}(E,t)\times G_f(E,I)=\left(\prod_{w\in V_E^\infty} U\bigl(\mathrm{diag}(t)\bigr)\right)\times U(I_I),
```

where $`V_E^\infty`$ is the set of infinite places of $`E`$, and for a square matrix $`J`$ indexed by $`I`$ over a commutative ring $`R`$ with involution $`x\mapsto\bar x`$, $`U(J)=\{g\in\mathrm{GL}_I(R):g^*Jg=J\}`$ denotes the subgroup of invertible $`I\times I`$ matrices preserving $`J`$ under the conjugate transpose $`(g^*)_{ij}=\overline{g_{ji}}`$. Explicitly:
- Each archimedean factor $`U(\mathrm{diag}(t))\subseteq\mathrm{GL}_I(\mathbb C)`$ consists of the invertible complex matrices $`g`$ satisfying $`g^*\mathrm{diag}(t)g=\mathrm{diag}(t)`$ under complex conjugation, where $`\mathrm{diag}(t)`$ is the complex diagonal matrix with diagonal entries $`t(i)\in\{1,-1\}`$.
- The finite-adelic factor $`G_f(E,I)=U(I_I)\subseteq\mathrm{GL}_I(\mathbb A_{E,f})`$ consists of the invertible matrices $`g`$ over the finite adele ring $`\mathbb A_{E,f}`$ satisfying $`g^*I_Ig=I_I`$ (that is, $`g^*g=I_I`$), preserving the $`I\times I`$ identity matrix $`I_I`$ under the conjugate transpose induced by the involution on $`\mathbb A_{E,f}`$ coming from complex conjugation (the CM involution) on $`E`$.

Multiplication in $`G(E,t)`$ is componentwise (and pointwise in $`w\in V_E^\infty`$). The sign function $`s_1\oplus s_2:n_1\sqcup n_2\to\mathbb Z^\times`$ equals $`s_1`$ on $`n_1`$ and $`s_2`$ on $`n_2`$.

The block-diagonal homomorphism

```math
\mathrm{diag}_{G}:G(E,s_1)\times G(E,s_2)\longrightarrow G(E,s_1\oplus s_2)
```

sends $`\bigl(((g_{1,w})_{w\in V_E^\infty},g_{1,f}),\,((g_{2,w})_{w\in V_E^\infty},g_{2,f})\bigr)`$ to

```math
\Bigl(\bigl(\mathrm{diag}(g_{1,w},g_{2,w})\bigr)_{w\in V_E^\infty},\,\mathrm{diag}(g_{1,f},g_{2,f})\Bigr),
```

where for matrices $`A`$ indexed by $`n_1`$ and $`B`$ indexed by $`n_2`$, $`\mathrm{diag}(A,B)`$ denotes the $`(n_1\sqcup n_2)\times(n_1\sqcup n_2)`$ block-diagonal matrix with $`A`$ in the $`n_1`$-indexed block, $`B`$ in the $`n_2`$-indexed block, and zero off-diagonal blocks. Because block-diagonal formation acts block by block on multiplication, inversion, and conjugate transpose, it assembles $`\mathrm{diag}(s_1)`$ and $`\mathrm{diag}(s_2)`$ into $`\mathrm{diag}(s_1\oplus s_2)`$ at every infinite place $`w\in V_E^\infty`$ and assembles $`I_{n_1}`$ and $`I_{n_2}`$ into $`I_{n_1\sqcup n_2}`$ at the finite component; hence $`\mathrm{diag}_{G}`$ is a well-defined group homomorphism into $`G(E,s_1\oplus s_2)`$.

The relabelling map $`R_e:G(E,s_1\oplus s_2)\xrightarrow{\sim}G(E,s)`$ is the reindexing isomorphism along the bijection $`e:n_1\sqcup n_2\to n`$. Its required sign identity is

```math
(s_1\oplus s_2)\circ e^{-1}=s,
```

which follows from the given identity $`s\circ e=s_1\oplus s_2`$ by precomposing with $`e^{-1}`$. On an element $`h=((h_w)_{w\in V_E^\infty},h_f)\in G(E,s_1\oplus s_2)`$, its image $`h'=((h'_w)_{w\in V_E^\infty},h'_f)=R_e(h)\in G(E,s)`$ is obtained by relabelling both matrix indices by $`e^{-1}`$ in every component:

```math
(h'_w)_{ab}=(h_w)_{e^{-1}(a),e^{-1}(b)}\quad(w\in V_E^\infty),\qquad
(h'_f)_{ab}=(h_f)_{e^{-1}(a),e^{-1}(b)}\qquad(a,b\in n).
```

Under this relabelling, $`\mathrm{diag}(s_1\oplus s_2)`$ is carried to $`\mathrm{diag}(s)`$ at every infinite place (since $`(s_1\oplus s_2)(e^{-1}(a))=s(a)`$) and $`I_{n_1\sqcup n_2}`$ is carried to $`I_n`$ at the finite component (since $`e^{-1}`$ is bijective), matching the unitary forms of $`G(E,s)`$.

This homomorphism is defined by taking the underlying group (monoid) homomorphism of $`R_e`$ and composing it with $`\mathrm{diag}_{G}`$; thus its data include preservation of the identity and multiplication. Empty finite index types are allowed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L57-L60)

```lean
def G.blockEmb {E : Type*} [Field E] [NumberField E] [NumberField.IsCMField E] {n : Type*}
    [Fintype n] {s : n → ℤˣ} {n₂ : Type*} [Fintype n₂] {s₂ : n₂ → ℤˣ} {n₁ : Type*} [Fintype n₁]
    {s₁ : n₁ → ℤˣ} {e : _ ⊕ _ ≃ n} (hs : s ∘ e = s₁ ⊕ᵥ s₂) :
    G E s₁ × G E s₂ →* G E s := (reindex e (hs ▸ by grind)).toMonoidHom.comp sum
```
