# Smooth gates v0.1 · A lower bound for elementary symmetric polynomials with arbitrary smooth gates

**13 December 2026 · Research draft for independent review**

For one elementary symmetric polynomial, the draft proposes a lower bound of order $n\log n/\log\log n$ on the number of bounded-fan-in gates with free fixed affine operations. It permits real gates with locally Hölder first derivatives of exponent above one third, or formal rational gates of unrestricted degree over any field. At logarithmic nonlinear depth the claimed lower bound reaches order $n\log n$.

The companion treats programmable permutations with rank error, singular-value error and a separate stable nonlinear model. The regularity argument and the depth result in the main paper extend the earlier draft and need close review. The results give no lower bound for unrestricted Boolean AND gates.

## Reading and checking the release

Read **Smooth-gates-summary.pdf** or the 7-page **Smooth-gates.pdf** first. **Robust-routing.pdf** is the 9-page companion. **Smooth-gates-source.zip** contains the LaTeX, bibliography and build script. **Smooth-gates-supplement.zip** includes 4 diagnostic programs, expected transcripts and a replay script. **SHA256SUMS** covers the repository files. Both archives have their own manifests.

The referee brief and internal review identify the main points to check. Proof objections, relevant literature and reproduction reports are welcome through GitHub Issues.

ChatGPT 6.3 Astra led the research and drafted the proofs. Further AI-assisted work prepared this release. The human coordinator has not independently verified the mathematics. This is an independent research draft. No formal verification, priority or OpenAI endorsement is claimed. Original material is offered under CC0 1.0 Universal.
