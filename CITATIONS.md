# Smooth gates v0.1 · References and proof dependencies

[Main paper](Smooth-gates.pdf) · [Companion](Robust-routing.pdf) · [Sources with references.bib](Smooth-gates-source.zip)

## Differentiation and smooth functions

- W. Baur and V. Strassen, [The complexity of partial derivatives](https://web.vu.lt/mif/s.jukna/tropical/Baur-Strassen.pdf). This is a classical point of comparison in ordinary arithmetic complexity. The draft allows unrestricted degrees at individual gates.
- K. Filom, R. Farhoodi and K. P. Kording, [On PDE Characterization of Smooth Hierarchical Functions Computed by Neural Networks](https://doi.org/10.1162/neco_a_01441). Related differential constraints on smooth superpositions.
- C. Bardos and coauthors, [Onsager's conjecture in bounded domains for the conservation of entropy and other companion laws](https://doi.org/10.1098/rspa.2019.0289). A precedent for the one-third regularity threshold in a different setting. Section 3 gives the cancellation argument directly.

## Routing and sampling

- A. Waksman, [A Permutation Network](https://doi.org/10.1145/321439.321449). Switch network benchmark for exact routing.
- V. Kolesnikov and T. Schneider, [A Practical Universal Circuit Construction and Secure Evaluation of Private Functions](https://encrypto.de/papers/KS08UC.pdf#page=8), Section 4.1. Description of the recurrence.
- A. Kulesza and B. Taskar, [Determinantal Point Processes for Machine Learning](https://www.alexkulesza.com/pubs/dpps_fnt12.pdf), Section 2. Sampling background for the companion. The paper derives the needed probability identities.

Only the exact minor method is shared with the main paper. The robust routing arguments are independent of the smooth cancellation.

The literature search is incomplete. Please flag missing precedents through GitHub Issues with the relevant theorem or section.
