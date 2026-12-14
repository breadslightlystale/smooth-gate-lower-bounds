# Smooth gates v0.1 · Internal review notes

**13 December 2026 · AI-assisted checks and outstanding questions**

[Paper](Smooth-gates.pdf) · [Companion](Robust-routing.pdf) · [Referee brief](Smooth-gates-referee.md) · [Programs and transcripts](Smooth-gates-supplement.zip)

This record describes the scope of the arguments and tests. The draft awaits independent specialist scrutiny. The human coordinator has not certified the proof.

## What changed since the earlier draft

An earlier AI review examined the minor method, a real regularity argument above one half, the formal model and the routing companion. A subsequent review by Claude Opus 5.5 also examined the cancellation in Section 3 for exponents strictly above one third and the depth bound in Theorem 5. These were AI reviews. Independent specialist review remains welcome.

## Specific checks and open risks

**Permutation separation.** Labelling rows by distinct binary strings gives a collection of index sets. Agreement on their images fixes every row. Products of the corresponding minors isolate a permutation with value $1$ or $-1$. Distinguishing signatures alone would not give the required linear independence. The diagonal evaluations are essential.

**Formal identities.** The Hessian is normalised by a fixed invertible matrix. An identity on a suitable open domain extends as a polynomial identity in the target variables. Passing to an infinite extension allows distinct labels in small characteristic. Replacing formal equality by pointwise agreement on a finite field would break this step.

**Rough derivatives.** The circuit has a smooth target but individual gates might have no classical Hessian. The argument uses divergence-free cofactor fields from the actual gate inputs. A continuous weight is approximated in gate input space. After reversing the two base points, the claimed error is of order $\eta^{3\alpha}+\eta^{1+2\alpha}$. Integration costs a factor $\eta^{-1}$. This estimate alone does not vanish at $\alpha=1/3$.

**Depth.** An individual first-derivative path in a gate input has length at most $d-1$. The weighted local second derivative is one independent parameter in the auxiliary family. Together the two paths give degree at most $2d-1$. This accounts for the degree bound without assigning polynomial degree to a smooth gate.

**Stability of routing.** Section 8 of the companion gives easy encodings when the uniform Lipschitz condition is dropped. For example a fixed linear combination can encode an entire sign vector, and one programmed univariate interpolant per output can read it. This rules out an unrestricted interpretation of the nonlinear result.

## Reproduction record

Each of the fields of sizes 16 and 17 gave 5,912 permutation cases and 500 dual-number checks. The larger permutation cases use symmetry of a previously tested factor. Three small networks were expanded over the integers. The largest individual exponent observed in a minor was two. The routing checks included 65,536 binary and 19,683 ternary matrices, 1,920 perturbed examples and 96 real or complex sampling tests.

These exercises cannot establish the analytic cancellation, the general dimension estimates or priority.
