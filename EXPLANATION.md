# How the 35/72 bound is proved (informal outline)

**Setting.** Let 1 ≤ a₁ < … < a_k ≤ n be a sequence whose consecutive-block sums are all distinct, and let A = {a₁, …, a_k}. We want to show k ≤ (35/72)·n + O(n^{2/3}).

## 1. Layer accounting: why "missing values" shorten the sequence

Split (0, n] into layers I_r = (n/(r+1), n/r] for r = 1, 2, …, R, plus the small rest (0, n/(R+1)]. The terms of A in one layer have consecutive indices. In layer r, every run of r consecutive terms has a sum in (n/2, n]. Runs in different positions and layers give different sums, because all block sums are distinct. So the number of terms in layers 1..R is at most about the number of integers in (n/2, n], i.e. n/2, plus O(R²) edge effects.

This gives the trivial bound f(n) ≤ n/2 + o(n). To beat it, we count values in (n/2, n] that **cannot** be such a layer sum. Two kinds matter:

- **Holes:** integers h in Z₀ = (n/2, 2n/3] with h ∉ A. A layer-r sum with r ≥ 2 exceeds 2n/3, so the only layer sums in Z₀ are elements of A itself, and a hole is never used. Let H₀ be the number of holes.
- **Free slots:** integers y in (3n/4, n] that are not in A and are not x + x′ for consecutive terms x < x′ of A in (n/3, n/2]. Let Ω be their number.

A careful version of the counting (formalized as `acc_ab`) gives two inequalities, with X = ⌊n/(R+1)⌋ + ⌈n/2⌉ + R²:

  k + H₀ ≤ X  and  k + Ω ≤ X.

Multiplying the first by 7 and the second by 5 and adding:

  12k + (7H₀ + 5Ω) ≤ 12X.   (★)

## 2. The local inequality: valid sequences must leave many holes and free slots

The key claim, which is computer-assisted, is

  21·H₀ + 15·Ω ≥ n/2 − 33,  i.e.  7H₀ + 5Ω ≥ n/6 − 11.   (★★)

**Idea.** Fix a "sum value" V and look at A near three scales at once: near V/3 (inside Z₀), near V/2 (inside (3n/4, n]) and near V/4. Short blocks at these scales have sums close to V:
- three consecutive terms near V/3;
- two terms near V/2;
- four terms near V/4;
- and, for a second group, six terms near V/3 against four terms near V/2 at sum ≈ 2V.

All these sums must be distinct. Whenever A is dense enough at these scales to avoid holes and free slots, two such blocks are forced to have the same sum, which is a contradiction. So holes and free slots must appear at a steady rate.

**Making it rigorous.** Scan V upward, and record which integers near V/3, V/2 and V/4 belong to A in fixed-width bit windows:
- 7 bits near V/3;
- 5 bits near V/2;
- 6 bits near V/4;
- one flag;
- V mod 12, as a phase.

This is a finite automaton (model "M7"). Each step costs 7 for a hole and 5 for a free slot. A step is allowed only if it creates no forbidden equal sum. We show that every walk in this automaton pays an average cost of at least 1/3 per step, by exhibiting a potential function g with values in [0, 31] such that on every allowed edge

  g(next) + 1 ≤ 3·cost + g(current).

Summed along a walk, this gives (total cost) ≥ (number of steps)/3 − 31/3. The scan covers about n/2 values of V, which yields (★★).

**Soundness.** A separate part of the proof, `E357S7`, proves that the window states of any real valid sequence form a walk in the automaton. It also proves that each cost the automaton charges corresponds to a real hole or a real free slot.

**Checking the certificate.** The automaton has 2¹⁹ raw states per phase (6.29 million over all 12 phases), of which 2,895,485 are valid, with 7,967,479 edges. The potential g is stored as five "bit-planes" per phase, each a big binary number. Transitions are written as shifts, masks and bit swaps on these numbers. The Lean kernel evaluates the 12 per-phase checks (`BS.potential_ok`) directly with `decide +kernel`. An independent C program checked the same inequality on every edge and found 0 violations.

## 3. Conclusion

Combining (★) and (★★):

  12k ≤ 12X − (n/6 − 11),

so 72k ≤ 72X − n + 66 ≈ 36n − n = 35n, up to the ⌊n/(R+1)⌋ + R² terms. With R ≈ n^{1/3} this gives f(n) ≤ (35/72)·n + O(n^{2/3}).

## History of this line of work

These bounds came from the same project, in order:
- (83/168)·n ≈ 0.494n: a simple explicit 7-term vs 6-term collision, Lean-checked;
- (47/96)·n ≈ 0.4896n: a three-scale automaton, computer-assisted;
- (2489/5120)·n ≈ 0.4861n: computer-assisted;
- (35/72)·n ≈ 0.48611n: this release, fully Lean-checked. It supersedes the earlier ones.

The weights 7 : 5 and the window sizes were found by searching over automaton shapes. Larger windows tried so far gave no further improvement.
