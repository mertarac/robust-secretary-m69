# Strict monotonicity in the robust secretary problem with uncertain offer acceptance

Mert Utku Araç · Research draft v2 · Independent review requested

[Read the proof](Arac_I_v2.pdf) · [Lean 4 and Typst sources](Arac_I_sources_v2.zip)

## Claim

For every fixed horizon n ≥ 2, the optimal robust ratio in the secretary problem with uncertain offer acceptance is strictly decreasing in the common acceptance probability. The draft also argues that the pointwise limit as n tends to infinity is strictly decreasing. The limit proof requires a separate argument in Sections 5–6.

This addresses the monotonicity questions in [Open Problems in OR, entry 69](https://ai-in-math-or.github.io/open-problems-in-or/problem.html?id=W3216294154_p0&n=69). The draft does not claim to resolve convexity or establish priority. The original problem appears in [Perez-Salazar, Singh and Toriello, Section 9](https://arxiv.org/abs/2112.00842v2).

## Verification scope

The Lean statements SecretaryLP.weak and SecretaryLP.strict concern the finite linear program. They do not formalize the connection to hiring policies or the limiting result. To inspect the statements, extract the source archive and open M69/Statement.lean. Build instructions are in the archive README. The proof modules were checked in the research workspace. The standalone archive has not been rebuilt after packaging.

Particularly useful checks include whether the finite LP matches the source model, whether the gap in Section 6 is uniform in large horizons, and whether an equivalent result has appeared elsewhere.

I used AI to develop the proofs, write the draft and formalize the finite LP in Lean.

## License

The Lean code in the source archive is under the [MIT license](LICENSE). The text of the draft (`Arac_I_v2.pdf` and `note.typ` in the archive) is not covered by it.
