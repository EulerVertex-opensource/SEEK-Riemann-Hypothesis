---
type: lemma
title: "Hecke polynomial transfer through a bilinear pairing at a split place"
status: draft
source:
  kind: note
depends_on: [grh_hecke_transfer_of_equivariant, grh_hecke_poly_op_adjoint]
uses_definitions: [grh_pair_weil, grh_hecke_poly_op, grh_trivial_hecke, grh_frob_value, grh_weil_data, grh_proj_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hecke_transfer_of_pairing"
  module: "Lib.Weil.Unramified.HeckeTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeTransfer.lean"
  lines: "101-110"
  statement_hash: "6cb39bbdb2db"
  proof_hash: "396e64dab131"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ and $`m`$ be finite index sets, $`W`$ and $`Z`$ complex vector spaces, and $`\pi`$ a representation of $`G_f(E,n)`$ on $`W`$. Here $`G_f(E,I)`$ is the unitary group of the identity form on the finite adelic space indexed by $`I`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group that are trivial on rational points. Fix a finite place $`w`$ and $`k\in\mathbb N`$ with $`|m|=|n|+k`$. Assume that the finite parts of the base-change characters $`x\mapsto a(x/\bar x)`$ and $`x\mapsto b(x/\bar x)`$ are trivial on the local units at $`w`$, and that $`\bar w\ne w`$.

Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`s:n\to\{\pm1\}`$ and $`t:m\to\{\pm1\}`$, and let $`S`$ and $`T`$ be framed Hermitian spaces of these signs and index sets. Their adelic frames identify their Gram forms with the indicated diagonal sign forms at infinity and the identity forms at finite places. Put $`V=\mathcal S(\mathrm{Hom}(S,T))`$, the Weil model for the Hermitian Hom space, and take $`f\in V`$ with $`P^{\{w\}}_{\mathrm{Hom}(S,T)}f=f`$. This is the [finite-place averaging operator](../definitions/grh_proj_on.md) defined by the standard-lattice average of the finite Heisenberg operators supported at $`w`$ and $`\bar w`$. Write $`\Omega(g,h)=\omega_{a,b}((1,g),(1,h))`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of $`S`$ and $`T`$ evaluated at $`((1,g),(1,h))`$, with identity archimedean components.

Let $`\rho`$ be a representation of $`G_f(E,m)`$ on $`Z`$, let $`M\subseteq V`$ be a complex subspace, and let $`B:M\times W\to Z`$ be complex bilinear, with $`f\in M`$. Suppose that for every $`g\in G_f(E,n)`$, $`h\in G_f(E,m)`$ and $`u\in W`$, there exists $`\Psi\in M`$ whose image in $`V`$ is $`\Omega(g,h)f`$ and such that

```math
\rho(h)B(f,u)=B(\Psi,\pi(g)u).
```

For a representation $`\tau`$ of $`G_f(E,I)`$, write $`K_{I,w}`$ for the subgroup of the standard integral compact subgroup whose components away from $`w,\bar w`$ are the identity. Write $`\mathcal H_{\tau,w}(X)`$ for the [Hecke polynomial as an operator](../definitions/grh_hecke_poly_op.md), $`\sum_{i=0}^{|I|}(-X)^i q^{\binom{i}{2}}T_{w,i}^\tau`$, where $`q`$ is the residue-field cardinality at $`w`$ and $`T_{w,i}^\tau`$ is the split-place Hecke operator for the double coset of the diagonal matrix with $`i`$ uniformizer entries and all other entries $`1`$. Let $`A=q^{|n|/2}\chi_{a,|n|}(\varpi_w)`$ and $`D=q^{|m|/2}\chi_{b,|m|}(\varpi_w)`$ be the [Frobenius values](../definitions/grh_frob_value.md) of $`a`$ and $`b`$. These are the values at the chosen local uniformizer idele of the characters $`a(x/\bar x)\upsilon(x)^{-|n|}`$ and $`b(x/\bar x)\upsilon(x)^{-|m|}`$, multiplied respectively by $`(\sqrt q)^{|n|}`$ and $`(\sqrt q)^{|m|}`$, where $`\upsilon`$ is the splitting character in the Weil datum. In particular $`D\ne0`$, since its character value is a unit and $`q>0`$.

If $`v\in W`$ is fixed by $`K_{n,w}`$ under $`\pi`$, then $`B(f,v)`$ is fixed by $`K_{m,w}`$ under $`\rho`$ and, for every $`X\in\mathbb C`$,

```math
\mathcal H_{\rho,w}(X)B(f,v)
=\left(\prod_{\ell=0}^{k-1}(1-q^\ell A X)\right)
  B\left(f,\mathcal H_{\pi,w}\left(\frac{q^k A}{D}X\right)v\right).
```

The product is $`1`$ when $`k=0`$.

## Proof

Extend the linear map $`M\to\mathrm{Hom}_{\mathbb C}(W,Z)`$ given by $`B`$ to a linear map $`\Lambda:V\to H`$, where $`H=\mathrm{Hom}_{\mathbb C}(W,Z)`$. A basis of $`M`$ can be extended to one of $`V`$, and the extension can be defined to vanish on the additional basis vectors. Put $`L=\Lambda(f)`$, so $`L(u)=B(f,u)`$ for all $`u\in W`$.

The induced representations on $`H`$ used in [the spherical Hecke transfer under finite adelic equivariance](grh_hecke_transfer_of_equivariant.md) are $`\pi_H(g)F=F\circ\pi(g^{-1})`$ and $`\rho_H(h)F=\rho(h)\circ F`$. For every $`g,h,u`$, the witness $`\Psi`$ in the pairing hypothesis has image $`\Omega(g,h)f`$. Since $`\Lambda`$ extends $`B`$, the hypothesis gives $`\Lambda(\Omega(g,h)f)(\pi(g)u)=\rho(h)L(u)`$. Substituting $`u=\pi(g^{-1})x`$ for an arbitrary $`x\in W`$ and using equality on every $`x`$ gives

```math
\Lambda(\Omega(g,h)f)=\pi_H(g)\rho_H(h)L.
```

Thus the rank, unramifiedness, split-place and projection hypotheses permit the equivariant transfer to be applied to $`\Lambda`$, $`\pi_H`$ and $`\rho_H`$. It makes $`L`$ spherical at $`w`$ for both induced representations. With $`Y=q^kAX/D`$ and $`c(X)=\prod_{\ell=0}^{k-1}(1-q^\ell AX)`$, it also gives

```math
\mathcal H_{\rho_H,w}(X)L=c(X)\mathcal H_{\pi_H,\bar w}(Y)L.
```

For $`h\in K_{m,w}`$, evaluating $`\rho_H(h)L=L`$ at $`v`$ gives $`\rho(h)B(f,v)=B(f,v)`$. For the polynomial identity, evaluation $`\mathrm{ev}_v:H\to Z`$ is complex linear and satisfies $`\mathrm{ev}_v(\rho_H(h)F)=\rho(h)\mathrm{ev}_v(F)`$ for every $`h`$ and $`F`$. In particular it intertwines the actions on the subgroup supported on $`\{w,\bar w\}`$ required by the intertwining of the Hecke polynomial operator by semilinear maps. Applying that lemma and evaluating the transfer identity yields

```math
\mathcal H_{\rho,w}(X)L(v)=c(X)\bigl(\mathcal H_{\pi_H,\bar w}(Y)L\bigr)(v).
```

The complex bilinear evaluation pairing $`(x,F)\mapsto F(x)`$ on $`W\times H`$ is invariant under the simultaneous actions of $`\pi`$ and $`\pi_H`$, since $`(\pi_H(g)F)(\pi(g)x)=F(x)`$. The vector $`v`$ is spherical for $`\pi`$ at $`w`$ by hypothesis, and $`L`$ is spherical for $`\pi_H`$ there by equivariant transfer. Apply [the adjoint identity for the Hecke polynomial at a split place](grh_hecke_poly_op_adjoint.md) with this evaluation pairing and the identity scalar homomorphism. The lemma pairs the Hecke operator at $`w`$ on $`W`$ with the operator at $`\bar w`$ on $`H`$, at the same parameter $`Y`$. It gives

```math
\bigl(\mathcal H_{\pi_H,\bar w}(Y)L\bigr)(v)=L\bigl(\mathcal H_{\pi,w}(Y)v\bigr).
```

Substitute this equality into the evaluated transfer identity and use $`L(u)=B(f,u)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeTransfer.lean#L101-L110)

```lean
/-- Let w be split, ranks n of S, n + k of T, a, b unramified and f the vacuum at w, B bilinear,
ρ(h)B(f,v) = B(ω(g,h)f, π(g)v) for finite g, h, and v K_w-fixed. Then B(f,v) is K_w-fixed
and P_w^ρ(X)B(f,v) = ∏_{l<k}(1 − q^{l+n/2}χ_S(w)X)·B(f, P_w^π(q^{k/2}χ_Sχ_T⁻¹(w)X)v). -/
lemma hecke_transfer_of_pairing {ρ} {M : Submodule ℂ _} (B : M →ₗ[ℂ] W →ₗ[ℂ] Z) o (hB : ∀ g h v,
  ∃ Ψ, Ψ.1 = pairWeil S T a b ((1, g), 1, h) f ∧ ρ h (B ⟨f, o⟩ v) = B Ψ (π g v)) {v} (hv :
  v ∈ sphericalAt π w) : B ⟨f, o⟩ v ∈ sphericalAt ρ w ∧ ∀ X, heckePolyOp ρ hw X (B ⟨f, o⟩ v) =
  trivialHecke w.q k (a.frobValue n w * X) • B ⟨f, o⟩ (heckePolyOp π hw
  (w.q ^ k * a.frobValue n w / b.frobValue m w * X) v) := by
  obtain ⟨B, ⟨⟩⟩ := B.exists_extend
  have ⟨h, K, H⟩ := hecke_transfer_of_equivariant hk ha hb hw hf B (π.linHom 1) (.linHom 1 ρ)
    (by simp [DFunLike.ext_iff, by simpa using hB ·])
  use (congr($(K ·) v)), (by erw [← map_heckePolyOp (.applyₗ v) _ ?_, H ·,
    heckePolyOp_adjoint _ .applyₗ hv h] <;> simp)
```
