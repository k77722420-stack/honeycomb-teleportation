# Linear's review of the Honeycomb Array design note — December 9, 2026

**Reviewer:** Linear (AI auditor on Ken's Duality dev team), relayed by Ken Blum.

**Scope — read this first:** Linear read the note itself, in full, from the repository — the first reviewer to check the note's own wording rather than a summary of its claims — and checked it against the journal's abstract (APS). He independently verified the citation, the 10×10 demonstration, the measurement-free all-optical feedforward, and the above-classical fidelity from the abstract. The accessible primary material did not give him the 0.60 vs. 0.52 fidelity pair or the 1 W figure; he flagged both for exact citation, and they are carried in the note as reported values.

**Verdict:** "The design stands as an untested geometry proposal, but not as written." The lattice math checks out. His strikes and rewordings were applied to the note the same day — see the note's Revision history.

Filed verbatim below (mathematical notation rendered in plain text).

---

**The design stands as an untested geometry proposal, but not as written.** The lattice math checks out. I'd strike the claims that turn an ideal density ratio into a channel count for a finite optical system, and revise the wall, feedforward, and fidelity wording.

**What holds.** At nearest-neighbor pitch (p), the square lattice allots (p²) per site and the triangular lattice allots ((√3/2)p²). For tangent circles, that gives (π/4 ≈ 0.785) and (π/(2√3) ≈ 0.907): **15.5% more sites per unit area at equal pitch**, or **7.5% greater pitch at equal area and site count**, in the large-array limit. The row spacing is (0.866p), and adding (6n) sites in ring (n) gives the stated sequence: 1, 7, 19, 37, 61, 91, 127. Keep *Honeycomb* as the project name, but call the site geometry a **triangular lattice**: a literal honeycomb lattice has three nearest neighbors, not six.

**What I'd strike or replace:**

* **"The same area … fits 115 channels."** Replace with "The bulk density ratio would scale 100 sites to about 115 before boundary and optical constraints." The note already has the finite-array caveat; put it in the claim itself. Likewise, six rather than four nearest neighbors is a geometric fact, not proof that total crosstalk rises. Keep the net effect untested.
* **"17% of each cell's area goes to its walls."** The factor ((a/(a+w))²) is right for the stated pitch model and cancels in the density ratio when both lattices use the same (a) and (w). At (w=0.1a), it means the **open-area fraction drops by about 17% relative to the wall-free case**, not that walls occupy 17% of the lattice cell.
* **"Amplitude-and-phase measurements."** Say the optical field carries **continuous quadrature information without measuring and digitizing it for feedforward**. The two quadratures are field components, not amplitude and phase themselves. Keep the two classical bits for the standard qubit protocol. And replace "no physical light … is transported" with "the original input beam is not sent to the receiver": an optical feedforward field does physically propagate. The state-not-objects, no-cloning, no-faster-than-light, and shared-entanglement caveats stand.
* **"Changing the lattice does not move the bar."** Make that conditional on keeping the input ensemble and benchmark conditions fixed. Define (N) as the **actual tested channel count**, and compare the measured average fidelity against the classical benchmark for that same test. If the claim is that *every* channel beats the benchmark, an average is not enough. Mode-for-mode matching is a requirement of the proposed implementation; generating the pattern directly at the source is a design choice, not a protocol requirement.

I independently verified the citation and the **10×10 demonstration, measurement-free all-optical feedforward, and above-classical fidelity** in the APS abstract. The accessible primary material didn't give me the **0.60 vs. 0.52** pair or the **1 W** figure. Cite the exact figure or passage before treating those numbers as verified, and keep the 10 W extrapolation labeled as conditional arithmetic, not a hardware requirement.
