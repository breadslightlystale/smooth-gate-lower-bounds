# Smooth gates v0.1 · Referee brief

[Main paper](Smooth-gates.pdf) · [Companion](Robust-routing.pdf) · [Checks](Smooth-gates-supplement.zip) · [References](CITATIONS.md)

**First check Lemma 3 in Sections 3–3.1 and Theorem 5 in Section 4.** These are the extensions for which review of the earlier version gives the least assurance.

1. **Real regularity.** On a patch of constant ranks, reconstruct the annihilator and a frame for each kernel. Check local dependence on the attained derivative coefficients. Can each cofactor be mollified while retaining the distributional identity in the limit? Derive the weighted identity by approximation on the gate input space.
2. **Order of vanishing.** Recompute the Taylor polynomial before swapping the two base points. Identify the terms that vanish by divergence and the quadratic term removed by antisymmetry. Bound the test function difference separately. Look for an uncancelled term at any exponent between $1/3$ and $1/2$.
3. **Formal and real Hessians.** Check the inverse used in normalisation, the extension of the ground field, the role of mixed derivatives in characteristic two and the use of polynomial identities away from the initial domain. The proof should require no gate evaluation at a pole.
4. **Degree count.** Give each occurrence of a coefficient its own symbol before identification. Verify the determinant representation, the two uses per parameter and the reason arbitrary fan-out costs no extra uses. For Theorem 5 check the total degree after treating the weighted second derivatives as independent coordinates.
5. **Depth and limits.** Check the product-tree interpolation cost. Distinguish convergence of finitely many Hessian values from mere convergence of functions. Examine whether the Baire argument applies when a gate can select among countably many open domains.
6. **Companion.** Test the pivot argument on singular corrections over small fields. Verify the squared-minor sampling law, the list count and the singular-value normalisation. In the nonlinear extension check the input distribution, derivative selection and exactly where the uniform output Lipschitz bound enters.

For priority, please compare with results allowing unrestricted bivariate degree and free dense linear maps, as well as smooth superpositions. Bounds for ordinary multiplication and division address a smaller gate class.

## Reporting a finding

Please identify the file, section and earliest invalid inference. Give a counterexample or the missing hypothesis where possible. For an earlier result, a theorem number and a short comparison of models would help. Reports on individual lemmas are welcome.
