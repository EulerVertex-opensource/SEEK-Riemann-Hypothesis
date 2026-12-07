---
type: lemma
title: "Spherical Hecke eigenvalue transfer under the theta lift"
status: draft
source:
  kind: note
depends_on: [grh_hecke_transfer_of_pairing, grh_form_rep_form_lift]
uses_definitions: [grh_is_arrow, grh_pair_theta_ker, grh_is_spherical_with, grh_trivial_hecke, grh_frob_value, grh_form_lift, grh_weil_data, grh_space_2, grh_proj_on, grh_space_form, grh_rapid_functions, grh_hecke_poly_op, grh_pair_weil, grh_space_char, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isSphericalWith_formLift"
  module: "Lib.Weil.Unramified.HeckeTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeTransfer.lean"
  lines: "115-119"
  statement_hash: "1f2272fd5c36"
  proof_hash: "57e8a6259c37"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`I`$ and $`J`$ be finite index sets of cardinalities $`r`$ and $`d`$. Fix a finite place $`w`$ of $`E`$, automorphic characters $`a,b`$ of the norm-one ideles of $`E`$, and $`k\in\mathbb N`$. Assume $`d=r+k`$, the finite parts of the base changes of $`a`$ and $`b`$ are trivial on the local units at $`w`$, and $`w\ne\bar w`$. Here the automorphic characters are continuous and circle-valued and are trivial on rational points. The base change of $`a`$ sends an idele $`\xi`$ to $`a(\xi/\bar\xi)`$, and likewise for $`b`$.

Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, with splitting character $`\upsilon`$. Let $`s\colon I\to\mathbb Z^\times`$ and $`t\colon J\to\mathbb Z^\times`$ be sign vectors, and let $`S`$ and $`T`$ be the corresponding [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md). Fix $`f\in\mathcal S(\mathrm{Hom}(S,T))`$ in the Banach Weil model and a function $`p\colon\mathbb C\to\mathbb C`$. Assume that $`P^{\{w\}}_{\mathrm{Hom}(S,T)}f=f`$, where the [finite-place averaging operator](../definitions/grh_proj_on.md) $`P^{\{w\}}_{\mathrm{Hom}(S,T)}`$ averages the finite Heisenberg operators on the standard integral lattice using only the components at $`w`$ and $`\bar w`$.

Let $`e\colon G_\infty(E,s)\to\mathbb C`$ and $`e'\colon G_\infty(E,t)\to\mathbb C`$ be functions, and let $`y\in\mathcal A(S,e)`$, the space of [automorphic forms of type](../definitions/grh_space_form.md) $`e`$ on $`S`$. Here $`G_\infty(E,s)`$ is the product over the infinite places of the complex unitary groups of $`\mathrm{diag}(s)`$, and similarly for $`t`$. A form of type $`e`$ is a bounded automorphic function fixed by right convolution with $`e`$ whenever $`e`$ is integrable. Let $`\mathcal K=\mathcal K^{S,T}_{a,b}`$ be the [theta kernel for the pair](../definitions/grh_pair_theta_ker.md). Assume $`f`$ is an [arrow](../definitions/grh_is_arrow.md) from $`e`$ to $`e'`$ for $`\mathcal K`$. This means that every form in $`\mathcal A(S,e)`$ belongs to the space $`\mathcal A^{\mathrm{rd}}(S)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md) as a function and that its theta lift with datum $`f`$ is a form of type $`e'`$ on $`T`$. Write $`L_f y=\Theta^{\mathrm{form}}_{\mathcal K}(f,y)`$ for the [form lift](../definitions/grh_form_lift.md), which under this arrow condition is the theta lift viewed as a form on $`T`$.

For the finite-adelic right-translation representations $`\pi=R_{S,e}`$ and $`\rho=R_{T,e'}`$, write $`\mathcal H_{\pi,w}(X)`$ and $`\mathcal H_{\rho,w}(X)`$ for their [Hecke polynomial operators](../definitions/grh_hecke_poly_op.md) at the split place $`w`$. A vector is spherical at $`w`$ if it is fixed by the subgroup $`K_w`$ of $`K_0`$ whose components away from $`w`$ and $`\bar w`$ are the identity. Assume that $`y`$ is spherical at $`w`$ and that $`\mathcal H_{\pi,w}(X)y=p(X)y`$ for every $`X\in\mathbb C`$.

Let $`q=\#(\mathcal O_E/w)`$ and let $`\xi_w`$ be the idele given by the chosen uniformizer at $`w`$ and $`1`$ elsewhere. Set

```math
\alpha_w=(\sqrt q)^r a(\xi_w/\bar\xi_w)\upsilon(\xi_w)^{-r},\qquad
\beta_w=(\sqrt q)^d b(\xi_w/\bar\xi_w)\upsilon(\xi_w)^{-d}.
```

Then $`L_f y`$ is spherical at $`w`$ for $`\rho`$, and for every $`X\in\mathbb C`$,

```math
\mathcal H_{\rho,w}(X)L_f y=
\left[\prod_{0\le\ell< k}(1-q^\ell\alpha_w X)\;p\!\left(\frac{q^k\alpha_w}{\beta_w}X\right)\right]L_f y.
```

The product is $`1`$ when $`k=0`$. The denominator $`\beta_w`$ is nonzero because $`q>0`$ and the character values have modulus one. The fixed-vector and scalar-action conditions also apply to zero vectors. In other words, $`L_fy`$ is [spherical](../definitions/grh_is_spherical_with.md) at $`w`$ with Hecke eigenvalues given by the bracketed function of $`X`$.

## Proof

Put $`\mathcal V=\mathcal S(\mathrm{Hom}(S,T))`$, $`W=\mathcal A(S,e)`$, and $`Z=\mathcal A(T,e')`$. Take the whole space $`\mathcal V`$ as the datum submodule in [the Hecke polynomial transfer through a bilinear pairing](grh_hecke_transfer_of_pairing.md). The map $`B\colon\mathcal V\to\mathrm{Hom}_{\mathbb C}(W,Z)`$ given by $`B(\phi)u=\Theta^{\mathrm{form}}_{\mathcal K}(\phi,u)`$ is complex linear, with $`B(\phi)`$ complex linear for every $`\phi`$, since the form lift is complex bilinear. This datum submodule contains $`f`$ and every translate used below.

To verify the covariance required by the transfer theorem, fix $`g\in G_f(E,I)`$, $`h\in G_f(E,J)`$, and $`u\in W`$. Let $`\Psi=\omega_{\mathcal K}((1,g),(1,h))f`$, where $`g`$ and $`h`$ are embedded with identity archimedean components. The representation $`\omega_{\mathcal K}`$ of the kernel is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ of $`S`$ and $`T`$ by the definition of $`\mathcal K^{S,T}_{a,b}`$, so $`\Psi`$ is exactly the translated datum required by the transfer theorem. The arrow hypothesis gives, by [the equivariance of the theta lift under finite-adelic right translation](grh_form_rep_form_lift.md),

```math
\rho(h)B(f)u=B(\Psi)\pi(g)u.
```

Thus $`\Psi`$ witnesses both requirements of the covariance condition for every $`g,h,u`$. The rank, unramifiedness, split-place, and projection hypotheses are those of the transfer theorem. Applying it to $`B`$ and the spherical vector $`y`$ shows that $`B(f)y`$ is spherical for $`\rho`$ and gives, for every $`X\in\mathbb C`$,

```math
\mathcal H_{\rho,w}(X)B(f)y=\left(\prod_{\ell=0}^{k-1}(1-q^\ell\alpha_wX)\right)
 B(f)\!\left(\mathcal H_{\pi,w}\!\left(\frac{q^k\alpha_w}{\beta_w}X\right)y\right).
```

Here the [Frobenius values](../definitions/grh_frob_value.md) $`q^{r/2}\chi_{a,r}(\varpi_w)`$ and $`q^{d/2}\chi_{b,d}(\varpi_w)`$ are exactly $`\alpha_w`$ and $`\beta_w`$, using the [twisted base change](../definitions/grh_space_char.md) $`\chi_{a,r}`$, respectively $`\chi_{b,d}`$, for the twist by the inverse power of $`\upsilon`$. Apply the scalar-action hypothesis on $`y`$ at $`q^k\alpha_w X/\beta_w`$. Complex linearity of $`B(f)`$ pulls the resulting scalar $`p(q^k\alpha_w X/\beta_w)`$ out of the lift. Multiplying it by the scalar from the [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md) and expanding that finite product gives the stated identity, since $`B(f)y=L_f y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeTransfer.lean#L115-L119)

```lean
/-- Let w be split, ranks n of S, n + k of T, a, b unramified and f the vacuum at w, f an arrow
e → e' (`IsArrow`). If y is spherical at w with Hecke eigenvalue p(X), so is its lift, with
∏_{l<k}(1 − q^{l+n/2}χ_S(w)X)·p(q^{k/2}χ_Sχ_T⁻¹(w)X). -/
lemma isSphericalWith_formLift {e e' y} (A : IsArrow (pairThetaKer S T a b) e e' f) (h :
  IsSphericalWith (S.formRep e) hw p y) : IsSphericalWith (T.formRep e') hw (fun X ↦ trivialHecke
  w.q k (a.frobValue n w * X) * p (w.q ^ k * a.frobValue n w / b.frobValue m w * X)) (formLift
  (pairThetaKer S T a b) e _ f y) := (hecke_transfer_of_pairing hk ha hb hw hf (.domRestrict _ ⊤) ⟨⟩
  (by simp [← A.formRep_formLift]) h.1).imp_right (by simp [h.2, mul_smul])
```
