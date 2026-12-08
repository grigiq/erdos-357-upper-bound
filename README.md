# Erdős Problem #357: f(n) ≤ (35/72 + o(1))·n, formally verified in Lean

**Result.** Let f(n) be the largest k for which there are integers 1 ≤ a₁ < a₂ < … < a_k ≤ n such that all sums of consecutive terms, a_u + a_{u+1} + … + a_v, are distinct ([Erdős Problem #357](https://www.erdosproblems.com/357)). Then

> 72·f(n) ≤ 35·n + 72·⌊n/(R+1)⌋ + 72·R² + 200   for all n ≥ 0 and R ≥ 1,

and taking R ≈ n^{1/3}, **f(n) ≤ (35/72 + o(1))·n ≈ 0.48611·n**.

The best previously published upper bound we are aware of is f(n) ≤ (44273/90000)·n + O(√n) ≈ 0.49192·n (Snively, [github.com/dreadpiratechan/erdos-357](https://github.com/dreadpiratechan/erdos-357), October 2026, also Lean-checked). Erdős asked whether f(n) = o(n), which remains open. This result only improves the constant.

## What is verified

`UB35_72.lean` is a single Lean 4 file. It proves these statements in namespace `E357Main`:

```lean
theorem f_le (n R : ℕ) (hR : 1 ≤ R) :
    72 * Erdos357.f n ≤ 35 * n + 72 * (n / (R + 1)) + 72 * (R * R) + 200

theorem f_le_real (n R : ℕ) (hR : 1 ≤ R) :
    (Erdos357.f n : ℝ) ≤ 35 / 72 * n + n / (R + 1) + R ^ 2 + 3

theorem f_eventually_le (ε : ℝ) (hε : 0 < ε) :
    ∀ᶠ n : ℕ in Filter.atTop, (Erdos357.f n : ℝ) ≤ (35 / 72 + ε) * n
```

- `Erdos357.f` is the official definition from Google DeepMind's [formal-conjectures](https://github.com/google-deepmind/formal-conjectures) repository (`FormalConjectures/ErdosProblems/357.lean`). The file imports it and does not redefine it.
- The proof contains no `sorry`, no `native_decide` and no `implemented_by`. `#print axioms` reports only `propext`, `Classical.choice` and `Quot.sound`.
- The file is 8 MB because it embeds a computer-generated certificate: a finite automaton with about 2.9 million valid states and a potential function on it. The Lean kernel checks the certificate itself, with `decide +kernel`.

SHA-256 of `UB35_72.lean`: `6232ce4ffa5d2540d5a47965efebb9eaab974b4c63fd5d130579f194649e7975`

## How to check it

You need about 6 GB of free RAM and about 15 minutes.

```sh
git clone https://github.com/google-deepmind/formal-conjectures
cd formal-conjectures
git checkout 9097e2f90e66d2f6244209cb1c07f7120d17ec53   # version used (2026-11-24); Lean v4.33.1
lake exe cache get
lake build FormalConjectures.ErdosProblems.«357»
lake env lean /path/to/UB35_72.lean
```

The last command should finish with no errors and print the two `#print axioms` lines above. Our run: 830 s, peak memory 5.4 GB.

## How the proof works

See [EXPLANATION.md](EXPLANATION.md). In short, a counting argument shows that every "hole" and every "free slot" in two specific ranges of [1, n] shortens the sequence. A finite-automaton argument then shows that a valid sequence cannot avoid creating many of them: at least n/72 in a weighted sense. The automaton part is checked by the Lean kernel.

## Credits

The proof and the Lean formalization were produced by an autonomous AI agent (Anthropic's Claude, running in Claude Code), set up and directed by grigiq, who takes responsibility for this release. The result was cross-checked as follows:
- The Lean kernel checked the whole proof.
- An independent C program re-checked the automaton certificate: 2,895,485 states, 7,967,479 edges, 0 violations.
- Earlier versions of the argument (bounds 47/96 and 2489/5120) were also cross-checked.

Corrections and comments are welcome via GitHub issues.
