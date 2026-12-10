# The Honeycomb Array — A Lattice Geometry for Parallel Quantum Teleportation

**Design note by Ken Blum — December 9, 2026**

**Status: CONCEPT / DESIGN NOTE — not built, not tested.**

**Revised December 9, 2026, after external reviews by Claude, Perplexity, and Linear — see the Revision history at the end.**

---

## The idea in plain terms

Build two matching mainframes.

The first mainframe — the **sender** — holds light in a honeycomb array: a beehive-style lattice of many small, independent channels, each cell carrying its own beam of light. In the demonstrated kind of system, those cells are a *pattern of beams*, laid out by a programmable hologram — not physical boxes. The second mainframe — the **receiver** — is the same honeycomb array, built identically, on the other side.

Nothing physical travels between them. What moves is the **information in the wave** — the quantum state of the light in each cell. The state held in a cell on the sender's side is re-created in the matching cell on the receiver's side, cell for cell, across the whole honeycomb at once. One cell carries one piece of the picture. A hundred cells carry a hundred pieces — a whole image — in parallel.

The honeycomb is not decoration. The geometry is the design: the shape of the lattice sets how many channels fit, and how much room each one gets.

## The geometry — why a honeycomb instead of a square grid

The demonstrated experiment this note builds on (see "Relation to prior art") arranged its 100 channels in a **10×10 square grid**. This design replaces the square grid with a **honeycomb tiling — hexagonal cells whose centers sit on a triangular lattice**. That one change buys the following:

**A word on names, stated precisely:** the channel *centers* form a **triangular lattice** — each site has six nearest neighbors. The cells those centers generate tile the plane as hexagons: the honeycomb. (A literal *honeycomb lattice* — graphene's arrangement — has three nearest neighbors per site; that is not this geometry.) "Honeycomb" names the tiling and this design; the lattice of sites is triangular.

1. **More channels in the same space.** Circles packed in a hexagonal arrangement fill about **0.907** of the plane; circles packed in a square arrangement fill about **0.785**. Hexagonal close packing is the densest way to pack equal circles in a plane — roughly **15.5% more channels per unit area** than a square grid. That figure is a pure ratio of the two densities; what it buys in a real system is stated both ways in the math section (§1).

2. **Or: wider spacing at the same channel count.** Read the other way, a honeycomb holding the *same* number of channels gives each channel about **7.5% more room** — wider spacing pushes crosstalk down. But a hexagonal cell has **six** nearest neighbors where a square cell has four — six coupling paths instead of four, though each coupling is weaker across the wider spacing. Six neighbors is a geometric fact, not proof that total crosstalk rises; the net effect stays untested — an experimental question, not an arithmetic one.

3. **Walls and rigidity — guided builds only.** In the demonstrated free-space system the "cells" are beams of light patterned by a hologram; there is nothing to build walls from, and a physical wall placed in a beam's path would clip the beam and add loss — and for a quantum state, loss is damage. *If* a future version guides each channel physically — a fiber-core or waveguide array — then hexagonal cells would give each channel a boundary of its own, and the lattice would add stiffness to the frame. That is a hypothesis for the guided variant, not a claim about this one — and even there, rigidity is a side benefit: alignment in a real array lives or dies on thermal drift and vibration, not lattice stiffness.

## The map — how the architecture fits together

- **Cell = channel = pixel.** Each hexagonal cell in the array is one independent light channel. In the demonstrated experiment, each channel carried one pixel of the image. The same mapping holds here: one cell, one channel, one pixel.
- **The two arrays mirror each other.** Sender and receiver are the same honeycomb, cell for cell. Cell *n* on the sender's side corresponds to cell *n* on the receiver's side.
- **Entanglement is shared beforehand.** The two mainframes must hold a shared entanglement array — an entangled partner for every channel — generated from **one source** and distributed to both sides before any teleportation happens. This is a physical step, done in advance, at or below light speed. No entanglement in place, no teleportation.
- **The entangled array must wear the same pattern.** The entangled light feeding the system has to be generated in the hexagonal pattern too, matched mode for mode to the input array. That is a bigger change than re-patterning the input beams: it is a change to the source itself, and this design does not hide that. Stated precisely: mode-for-mode **matching** between the entangled modes and the input array is a requirement of the implementation; **where** the hexagonal pattern is generated — directly at the source, as this design proposes — is a design choice, not a protocol requirement. It is also a requirement of *this design*, not a feature of the demonstrated system — the paper's entangled sources come from its own holographic and nonlinear-optics setup.
- **Correction is applied to the whole array at once.** Following the demonstrated experiment, the correction that completes the teleportation is applied optically, in parallel, across all channels simultaneously — not computed channel by channel. The lattice is processed as one sheet, the way the array is built.
- **Classical side information is still required.** Teleportation is completed by ordinary side information carrying the sender's measurement results to the receiver. In the demonstrated continuous-variable system, those results are continuous values, applied by the measurement-free all-optical feedforward — an analog optical signal, traveling at light speed or slower. The honeycomb does not change this and does not claim to.

**How one cell pair works:** each channel has its own entangled pair of light fields — one half at the sender, one half at the receiver, shared in advance. The sender combines the incoming light with their half; that joint measurement scrambles the input, and the input's original state is destroyed in the process. It has to be: quantum states cannot be copied (the **no-cloning theorem**), so the state can *move* but never *duplicate*. The results travel to the receiver — in the discrete protocol as 2 classical bits per channel; in the demonstrated continuous-variable system as an optical feedforward field carrying the continuous quadrature values, unmeasured and undigitized — and the receiver applies the matching correction to their half. The state now exists at the receiver, and no longer exists at the sender. The input beam itself never made the trip.

## Relation to prior art

This design is a geometry variation on a published, peer-reviewed experiment:

> Yanbo Lou, Jiabin Wang, Yuyan Zou, Lingyue Hou, Shengshuai Liu, and Jietai Jing (East China Normal University), "Hundred-Channel Reconfigurable Quantum Teleportation," *Physical Review Letters* **137**, 080801 (August 20, 2026), selected as an Editors' Suggestion. DOI: 10.1103/rfz9-3prw.

What that team demonstrated: quantum teleportation across **100 parallel optical channels at once**, arranged as a **10×10 array of spatial modes** generated by programmable holographic encoding (the weighted Gerchberg–Saxton algorithm) on a spatial light modulator. The paper's own words for the channels are **"naturally spatially separable"** — they are modes of light in one shared optical setup, *not* physical cells. The team teleported the full 100-mode array and a 100-pixel image (the letter "Q") with fidelities beating the corresponding classical limits — an average fidelity of **0.60** against a classical limit of **0.52** for the array, the margin that proves the transfer was genuinely quantum. The sender mixes the information-carrying light with one half of a pair of entangled light fields shared between sender and receiver in advance; the correction is applied by measurement-free, all-optical feedforward, in parallel across the array.

**How the honeycomb would be realized in this architecture:** the array is a *pattern*, not a structure. The 10×10 grid exists because a hologram tells the light to form it; a hexagonal array is the same kind of instruction with different geometry — a change to the holographic encoding. The harder change is upstream, at the source: the entangled array must be generated hexagonally as well (see "The map"). In a *guided* variant — fiber cores or waveguides instead of free-space beams — the honeycomb would additionally be a physical structure, and only there do the wall and rigidity questions of §3 of the geometry section arise.

**Ken's change is the lattice geometry only:** square grid → honeycomb tiling. The teleportation protocol, the entanglement source, the parallel all-optical correction, and the classical side channel are all as demonstrated in the paper. The claim of this note is narrow and is stated as such: the honeycomb packing is denser, and at equal count it spaces channels wider — and those properties are worth testing in this architecture. No other novelty is claimed.

## The math behind it

### 1. The packing math — why the honeycomb fits more channels

Each channel is a circle of radius *r* on the array. The **packing density** is how much of the plane the circles actually cover.

**Square grid:** each circle sits in a square cell of side 2*r*.

- Cell area = (2*r*)² = 4*r*²
- Circle area = π*r*²
- Density = π*r*² / 4*r*² = **π/4 ≈ 0.785**

**Hexagonal packing (the honeycomb tiling):** each circle sits in a rhombus cell of side 2*r* with a 60° angle.

- Cell area = (2*r*)² × sin(60°) = 4*r*² × (√3/2) = 2√3 *r*²
- Density = π*r*² / (2√3 *r*²) = **π/(2√3) ≈ 0.907**

(Hexagonal packing is the proven densest possible packing of equal circles in a plane — this is a theorem, not an estimate.)

**The gain:** 0.907 / 0.785 ≈ **1.155 — about 15.5% more channels in the same area**, from geometry alone.

**Worked example:** the demonstrated array fit 100 channels on a square grid. The bulk density ratio would scale 100 sites to 100 × 1.155 ≈ **115** at the same channel size — **before boundary and optical constraints** — or, read the other way, the same 100 channels in about 13% less area. These are large-array density figures, not a channel count promised for any finite build: on a small, finite array the real count also depends on the boundary — how the lattice is clipped at the edges. The ring counts below are exact for a hexagon-shaped array.

**The equal-count view:** read the same math the other way. At the *same* channel count, hexagonal spacing is wider than square spacing by the factor **√(2/√3) ≈ 1.075** — about **7.5% more room** between neighboring channels. Wider spacing pushes crosstalk down; six nearest neighbors instead of four means more coupling paths, each weaker across the wider spacing. The net effect is a test result this note does not have.

**Row geometry:** in the honeycomb, neighboring rows sit closer than the channel pitch *p*: row spacing = *p* × √3/2 ≈ 0.866*p*, with alternate rows offset by *p*/2. That closeness is exactly where the density gain comes from.

**Ring counts:** a honeycomb built in rings around one center cell holds H(*n*) = 1 + 3*n*(*n*+1) cells after *n* rings: **1, 7, 19, 37, 61, 91, 127…** A 5-ring honeycomb holds 91 cells; a 6-ring holds 127. (Useful if the array is built as a hexagon rather than a rectangle.)

**A consequence worth stating plainly:** no ring count ever equals 100, so a hexagon-shaped honeycomb cannot match the demonstrated array channel-for-channel — it holds 91 or 127. A 100-channel honeycomb would be a rectangular offset-row patch (the shape drawn in this note's diagram) or a truncated hexagon, and its exact count comes from the patch, not from the rings.

### 2. The wall trade-off — what the walls cost (guided builds only)

In a guided build, a real cell has walls. If a channel's open radius is *a* and the wall adds *w* on each side, the pitch grows from 2*a* to 2(*a* + *w*), and the useful fraction of each cell scales as:

**(a / (a + w))²**

Example: walls at 10% of the radius (*w* = 0.1*a*) give (1/1.1)² ≈ 0.83 — the open-area fraction drops by about 17% **relative to the wall-free case**. That is a relative drop, not walls occupying 17% of each cell. And the same (a/(a+w))² factor applies to a square lattice with the same walls, so **the honeycomb's 15.5% density advantage survives as a ratio** — walls shrink both arrays alike. One fence around this claim: it is the *same-pitch* comparison — it holds when the same *a* and *w* set the pitch in both lattices. In the equal-count view of §1 the pitches differ by design (≈1.075×), and there the point is the spacing, not the density ratio. The two cases must not be mixed. Walls buy isolation; they cost area. The design question is the smallest *w* that keeps crosstalk low enough — and "low enough" is set by the fidelity bar in §4. In the free-space system there are no walls to pay for — or to hide behind.

### 3. The state math — what "the print" is, in numbers

A single qubit's state is:

**|ψ⟩ = α|0⟩ + β|1⟩, with |α|² + |β|² = 1**

α and β are the print: continuous numbers that completely describe the state. One particle yields one measurement outcome, so the print cannot be read off a single copy — and it cannot be copied either: the **no-cloning theorem** forbids copying an unknown quantum state. That is why teleportation *moves* the state instead of reading it or duplicating it.

What the sender's joint measurement hands to the receiver depends on the version. In the **discrete (qubit) protocol**, it is **2 classical bits** per qubit. In the **continuous-variable version — the one demonstrated here** — the results are **continuous quadrature values** (the field's two quadrature components), and in the demonstrated system they are carried by the measurement-free all-optical feedforward itself: the optical field carries the continuous quadrature information **without measuring and digitizing it** for the feedforward — an analog optical signal, not digital bits.

With those results and the pre-shared entanglement, the receiver rebuilds the state — **exactly, in the ideal limit**. The real system is noisy: finite squeezing and loss held the demonstrated fidelity to **≈ 0.60**, well below a perfect 1.

For light, each channel's state is carried in the wave's two **quadratures** — the field's two components (in-phase and quadrature), not amplitude and phase themselves — the continuous version of the same print.

### 4. The fidelity bar — the number this design has to beat

Teleportation only counts as quantum if the rebuilt state matches the original better than any classical measure-and-send could. That bar is the **classical fidelity limit**. The demonstrated experiment reported an average fidelity of **F ≈ 0.60** against a classical limit of **≈ 0.52** for its setup — above the bar, so genuinely quantum. One framing point: the classical limit is set by the states being sent and the setup's gain — **not by the lattice geometry**. Changing the lattice does not by itself move the bar: with the input ensemble and the benchmark conditions held fixed, F_honeycomb is judged against the same threshold the original experiment faced. Change the states being sent, and the bar is recomputed for the new test — not carried over.

The honeycomb's open question, written as math:

**F_honeycomb(N) > F_classical** must still hold at the honeycomb's higher density — where **N is the actual tested channel count** and F is the **measured average fidelity** for that test, compared against the classical benchmark **for that same test**. The condition is stated on the average: an average above the bar does not by itself prove that every individual channel cleared it.

If crosstalk drags F down to the classical limit or below, the denser array gains channels and loses the very thing that makes it teleportation. That inequality is the first test any build of this design has to pass.

### 5. The power scaling — no free lunch

The demonstrated system's scaling limit, by its own team's account, is laser power. Coverage of the work puts the demonstrated laser at about **1 W across 100 channels** — roughly 10 mW per channel. That figure is **reported, not verified here against the paper itself**, and the arithmetic that follows is conditional on it. Holding per-channel power constant, total power scales linearly with channel count:

**P_total ≈ N × P_channel**

A 1,000-channel honeycomb on the same basis would need ≈ **10 W** — **conditional arithmetic, not a measured hardware requirement**. The density ratio from geometry costs nothing on paper; the power is not free. The source has to scale too: the entangled array must be generated in the same hexagonal pattern, at the same channel count — re-patterning the source is a bigger change than re-patterning the input.

## Honest limits — stated at full strength

- **This moves quantum STATES, not objects.** What arrives at the receiver is the state of the light — the complete pattern of its condition. **The original input beam is not sent to the receiver**, and no matter and no object of any kind is transported. Light does physically travel in this system — the entangled fields are distributed in advance, and the feedforward field propagates — but the input beam itself never makes the trip.
- **The original state is consumed.** Quantum states cannot be copied (the no-cloning rule). Teleportation is a move, not a copy: when the state appears on the receiver's side, it no longer exists on the sender's side.
- **Nothing travels faster than light.** The classical correction signals are the bottleneck, and they move at light speed or slower. This architecture offers no faster-than-light communication of any kind.
- **Entanglement must be pre-shared.** The entangled array has to be generated from one source and physically distributed to both mainframes before teleportation can occur. That distribution is ordinary physical transport, with ordinary physical limits.
- **The entangled source must match the pattern.** The entangled modes must correspond to the input array mode for mode — that matching is a requirement. This design generates them in the hexagonal pattern at the source, a change to the source itself; that choice of where the pattern is made is the design's, not the protocol's.
- **Crosstalk is the key engineering fight, and the honeycomb cuts both ways.** At the same channel count, hexagonal spacing is ~7.5% wider — but each channel has six nearest neighbors instead of four. Whether the net effect helps or hurts fidelity at this density is an open, experimental question — it is the first thing a real test would have to answer. In a guided build there is a further question: a wall that clips a beam's edges adds loss, and loss degrades a quantum state.
- **Nothing has been built or tested by the author.** This is a design note: a geometry proposal recorded on paper, standing on a published experiment by others. No device exists, no measurement has been taken, and no performance is claimed beyond the arithmetic of circle packing.

---

*Designed by Ken Blum. Design note recorded December 9, 2026.*

## Revision history

- **December 9, 2026 — revision after Linear's review** (filed in this repository as `linear-review-honeycomb-2026-12-09.md`). Linear read this note in full — the first reviewer to do so — and returned: *the design stands as an untested geometry proposal, but not as written.* His changes, applied: (1) terminology — the channel centers form a **triangular lattice**; "honeycomb" names the tiling and the design, and the note now says so; (2) the "115 channels" worked example is now stated as a bulk density ratio, before boundary and optical constraints; (3) the wall figure is stated as a relative drop in open-area fraction, not a share of each cell; (4) quadratures are described as the field's two components, and the feedforward as carrying continuous quadrature information without measuring or digitizing it; (5) "no physical light is transported" is replaced — the original input beam is not sent to the receiver; (6) the fidelity condition now defines N as the actual tested channel count, compares the measured average against the same test's benchmark, and holds the bar fixed only while the input ensemble and benchmark conditions are held fixed; (7) mode-for-mode matching is stated as the implementation requirement, with generation at the source as this design's choice; (8) the 1 W figure is labeled reported-but-unverified here, and the 10 W extrapolation is labeled conditional arithmetic. He independently verified the citation, the 10×10 demonstration, the measurement-free feedforward, and the above-classical fidelity against the journal's abstract; the 0.60/0.52 pair and the 1 W figure were not in the primary material accessible to him and are carried as reported values.
- **December 9, 2026 — first version** published to this repository.
- **December 9, 2026 — addendum after Perplexity's review** (filed in this repository as `perplexity-review-honeycomb-2026-12-09.md`). Perplexity checked the note's seven headline claims as Ken stated them — her fetch of this repository failed, so she did not read the note's own wording — and confirmed the math in claims 1–4, with three sharpenings, now folded in: the ring-count consequence (no hexagon-shaped patch holds exactly 100 cells); the wall-ratio claim fenced to the same-pitch case; and the classical-limit framing (the threshold does not depend on the lattice). She also noted that the hexagonal source array is this design's assumption, which is now stated as such.
- **December 9, 2026 — revised the same day**, after a four-round external review by Claude. What changed: (1) the walls and rigidity claims were reworked — in the demonstrated free-space architecture the channels are spatial modes, not physical cells, so those claims now apply only to a guided-channel variant, and as a hypothesis to test rather than a benefit; (2) the packing benefit is now stated both ways — more channels at the same spacing, or ~7.5% wider spacing at the same count — with the six-nearest-neighbor caveat and the finite-array edge note; (3) the side-information description was corrected for the continuous-variable system (continuous quadrature values carried by the all-optical feedforward, not 2 classical bits — the 2-bit figure belongs to the discrete qubit protocol); (4) "rebuilds the state exactly" is now marked as the ideal limit, against the demonstrated fidelity of ≈ 0.60; (5) the entangled source array is now explicitly required to be hexagonal, matched mode for mode; (6) a per-channel protocol paragraph was added, naming the no-cloning theorem; (7) the wall trade-off now states that the (a/(a+w))² factor applies equally to both lattices, so the density advantage survives as a ratio; (8) the citation now carries the full author list as printed by the journal, and the entanglement description follows the paper's abstract. The design's core claim is unchanged.
