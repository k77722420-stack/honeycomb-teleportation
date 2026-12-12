# The Electron–Photon Front End

## A Plain-Words Thesis on a New Front Door for Seeded Feed-Forward Optical Quantum Teleportation (SFF-OQT)

**By Ken Blum** — with Lux
**Date:** December 11, 2026
**Status:** Theoretical design thesis. Unreviewed and unsimulated. Nothing in this document claims a working device. It explains an idea, the real science it stands on, what the idea would add, what it cannot do, and how it could be tested.

---

## 1. The whole idea in one paragraph

Scientists in Germany just did something for the first time in history: they entangled a free electron — an electron flying loose, not stuck inside an atom — with a photon, a particle of light that the electron itself created. This thesis proposes using that trick as the **front door** of Ken's teleportation design, SFF-OQT. The electron stays home and acts as a seed and a herald: it prepares the photon and confirms its state. The photon does the traveling, through the Honeycomb Array. The receiver rebuilds the state using the handshake and feed-forward system already in SFF-OQT. Short version: **the electron writes, the photon carries, the array routes, the receiver corrects.**

Everything below explains every piece of that paragraph, slowly, in plain words, for a reader who learned all of this today.

---

## 2. The words you need (plain-words glossary)

**Photon.** A single particle of light. Light comes in these packets. One photon is the smallest possible flash.

**Electron.** A tiny particle with a negative electric charge. Electrons flow through wires as electricity, and electron microscopes shoot beams of them to see very small things.

**Free electron.** An electron flying loose through space or a vacuum — not bound inside an atom. The electrons in a microscope beam are free electrons.

**Quantum state.** The full description of a quantum particle: everything that is true about it, including possibilities that have not been decided yet. Think of it as the particle's complete instruction sheet.

**Superposition.** When a particle is in two (or more) of its possible states at the same time, until something measures it. One electron genuinely traveling two paths at once is superposition. It is not that we don't know which path — the particle takes both, and experiments can prove that.

**Polarization.** Light waves wiggle. Polarization is the direction of the wiggle — up-and-down, side-to-side, or twisted in a spiral. A photon's polarization is one of the handles we can use to store information in it.

**Entanglement.** The strangest and most important word in this thesis. Two particles are entangled when they share **one single quantum state between them**, so that neither one has a complete description on its own. Measure one, and you instantly know something about the other — not because a message flew between them (nothing travels), but because they were never truly two separate things. They are one thing in two places.

**Teleportation (quantum teleportation).** Moving a particle's *quantum state* — its instruction sheet — from one place to another, without the particle itself traveling, and without the state ever being fully read. The original is destroyed in the process (the rules of physics require that), and a matching particle at the far end becomes an exact copy. **It does not move matter. It does not move people. Nothing travels faster than light.** Section 3 explains how it works.

**Classical channel.** Ordinary communication: radio, fiber internet, a phone call. "Classical" just means normal, everyday information — the kind that travels at light speed or slower.

**Feed-forward.** In teleportation, the sender measures their particles and gets ordinary numbers. Those numbers are sent over the classical channel to the receiver, who uses them to *correct* his particle into the target state. Sending the correction numbers forward is the feed-forward.

**Fidelity (F).** A score from 0 to 1 for how close the rebuilt state is to the original. 1.0 is perfect. Every teleportation claim is judged by this score, because there is a **classical limit**: the best score any ordinary measure-and-resend method can reach. Beat that limit, and you have proven real quantum teleportation happened. Fall short, and you have an expensive radio.

**Decoherence.** The world is noisy. Heat, vibration, stray fields — the environment constantly "peeks" at quantum particles and smears their delicate states. Decoherence is the name for that smearing. It is the main enemy of every quantum technology.

**Hilbert space.** The mathematical space where a quantum state lives. It is not a place. It is the full list of everything the state can be — and it is vastly bigger than the three dimensions of ordinary space. Section 6 is about this, because it is where Ken's dimension idea becomes real, careful physics.

---

## 3. What teleportation actually is (and is not)

Forget the transporter room. Here is the real recipe, with two stations: **Alice** (the sender) and **Bob** (the receiver).

**Before anything is sent,** Alice and Bob each take one half of an entangled pair — say, two photons born together, sharing one state. Alice keeps hers. Bob's travels to him ahead of time, through a fiber or across a lab. This pre-shared entanglement is the fuel. Nothing below works without it, and it had to get to Bob by ordinary, slower-than-light travel at some point.

**Now Alice has something to send:** a third particle whose state Bob should end up with. Call it the *message state*. Alice does **not** read it — reading it would destroy it, and anyway a quantum state cannot be fully read from one particle.

**Alice measures her two particles together** (the message particle and her half of the entangled pair) in a special joint way called a Bell measurement. This measurement destroys the message particle's original state — that destruction is mandatory; physics forbids copying a quantum state (the **No-Cloning Theorem**), so teleportation moves the state by destroying the original.

**Alice's measurement gives her ordinary numbers** — for a single simple particle, just two bits, like "01". These numbers, by themselves, contain *none* of the message. They are meaningless alone.

**Alice sends the numbers to Bob by classical channel** — a normal signal, at light speed or slower. This is why teleportation can never be instant or faster than light: until the numbers arrive, Bob's particle is a scrambled version of the message, and the numbers are the unscrambling key.

**Bob applies a correction** to his entangled photon, chosen by Alice's numbers — a small, exact adjustment. His photon becomes the message state. Done. The state moved; no particle carried it; the original was destroyed; the key traveled at ordinary speed.

Three honest limits, which this thesis will not bend:

1. **No matter travels.** Only a state — a pattern — is transferred.
2. **Nothing is faster than light.** The classical key must arrive first.
3. **Quality is capped.** The rebuilt state can never be better than the entanglement fuel and the detectors allow. That cap is what the fidelity score measures.

---

## 4. The news that started this thesis

On December 11, 2026, a physics page shared a report of a paper in *Nature Physics* (Henke and colleagues; the team is led by Claus Ropers at the Max Planck Institute for Multidisciplinary Sciences and the University of Göttingen, in Germany). The headline claim: **quantum entanglement between a free electron and a photon, achieved for the first time.**

Why "first time" matters: photons had been entangled with electrons before, but always with electrons *bound inside atoms or materials* — electrons sitting still in a structure. A free electron is a different animal: it is moving, it is the working particle of electron microscopes, and it can be steered, split, and shaped with mature, off-the-shelf technology. Entangling one with light opens a door between two worlds that usually stay separate: electron optics (the microscope world) and photonics (the light/teleportation world).

**How they did it, step by step:**

1. They used an ordinary electron microscope, with an electron beam of 80 keV (a standard working energy for such machines).
2. They **split the beam** so that a single electron travels **two paths at once** — superposition, arranged with electron optics.
3. The two paths skim past **opposite faces of a tiny prism** — a small piece of glass coated with metal.
4. As an electron passes close by a face, it **throws off a photon**. This is a known effect: a fast charged particle passing near a surface sheds light. Crucially, **each face twists the emitted light's polarization the opposite way**.
5. So the two possibilities are welded together:
   - Electron took the *top* path **and** the photon has *this* twist.
   - Electron took the *bottom* path **and** the photon has the *opposite* twist.
   Since the electron took both paths at once, both combinations exist together, in **one shared state**. The electron's path cannot be described without the photon's twist, and the photon's twist cannot be described without the electron's path. That inseparability *is* the entanglement.
6. They proved it by measuring many pairs and showing the path–twist correlations were far too perfect for any ordinary explanation — the result cleared the statistical bar by **more than seven standard deviations**, which in plain words means: this was not luck, not noise, and not a mistake.

Notice what kind of entanglement this is: a **path** (where the electron went) tied to a **polarization** (how the light wiggles). Two different kinds of handle, on two different kinds of particle, locked into one state. Keep that in mind — it is exactly what makes the pair useful as a front door, in Section 7.

---

## 5. Ken's question — and the idea it produced

Ken's reaction to the paper was two questions. First: *how can we use this with our teleportation experiment?* Second, his own reaching idea, in his words: maybe light comes from another dimension; maybe it is bigger than what it is here, and it **loses itself as it comes in**; and maybe teleportation has to be designed the same way — built for something coming from a 4D or 5D place into our smaller one.

Section 7 answers the first question. Section 6 takes the second one seriously and carefully, because part of it maps onto real physics — and part of it does not, and a thesis has to say which part is which.

---

## 6. The bigger space: what is true, what is not, and what we can build on

**What is true, and it is genuinely close to Ken's intuition:** a quantum state does not live in ordinary three-dimensional space. It lives in **Hilbert space** — the full mathematical list of everything the state can possibly be. For even a small system, that list is enormous. Two entangled particles are not described by two small lists side by side; they are described by **one big list that cannot be split into two**. That is the deep reason entanglement feels like "one thing in two places": in the space where the state actually lives, it *is* one thing.

**The squeeze is also real.** When we measure a quantum state, we do not get the big list. We get one small outcome — a click, a path, a twist. Physicists call this **projection**: the big state is projected down onto the tiny answer our instrument asked for. And before measurement even happens, **decoherence** is constantly smearing the big state as the environment peeks at it. So Ken's picture — *something bigger arrives, and only a reduced version of it survives into our records* — is an accurate description of what measurement and decoherence do. The full pattern is bigger than the shadow it casts. That is not poetry; that is the mathematics of how quantum systems meet classical instruments.

**What is not established:** that light literally comes from another spatial dimension, or that extra dimensions (a real 4th or 5th direction in space) exist at all. Serious theories propose them — Kaluza–Klein theory in the 1920s, and string theory today, which needs extra dimensions curled up far too small to see. These are respectable, unproven ideas. No experiment has found an extra dimension. This thesis does not claim one, and SFF-OQT does not need one.

**The design rule that survives either way — and this is the part worth keeping:** *budget for the squeeze.* Whether the "bigger place" is Hilbert space (proven) or a literal higher dimension (unproven), the engineering consequence is the same: at every stage of a teleportation system, some of the full state is lost — to projection, to decoherence, to fiber loss, to imperfect detectors. A serious design tracks those losses stage by stage and is judged by how much survives. SFF-OQT already has the right judge: the fidelity score. Ken's intuition, translated, becomes a discipline: **never ask "did it arrive?" — ask "how much of it arrived, and where did the rest go?"**

### 6A. Added December 11, 2026 (evening, Ken's approval): Decoherence as translation — a statement, its correction, and its test

Later the same day, Ken brought the following statement to this work (source unstated; recorded as received):

> "Quantum decoherence is not merely the destruction of quantum information, but the natural mechanism of translation. As quantum systems interact with their environment, entanglement spreads information macroscopically, resolving superposition into definite classical states. This shows that classical reality is not a limitation of quantum mechanics, but its realized resolution."

**What holds.** The core claim is sound. Decoherence does not destroy quantum information: the system becomes entangled with its environment, and the phase information is delocalized into correlations with the environment, where it is practically unrecoverable — lost to us, not lost to the universe. "Translation" is a fair name for this: decoherence is the process that turns a quantum pattern into classical records. It also genuinely explains why only certain sturdy states — **pointer states** — survive the interaction intact while superpositions of them fade (the selection effect physicists call *einselection*).

**The correction (Lux; attached at Ken's direction — the statement is not adopted without it).** Decoherence by itself does **not** select the single outcome an observer gets. It produces a set of clean, classical-looking alternatives that no longer interfere with each other — but which one becomes *the* outcome is the measurement problem, and it remains open; the major interpretations of quantum mechanics answer it differently. Accordingly, "resolving superposition into definite classical states" is adopted here only in the weaker, established sense — resolution into definite classical *alternatives and records* — and "classical reality as realized resolution" stands in this thesis as an interpretation, not an established fact.

**The test Ken brought with it, recorded as received:** track the precise moment quantum information bleeds into the environment — measure the decay of interference patterns simultaneously with the growth of entanglement in the surrounding bath; couple an ultracold system to a tailored bath to observe how phase relations disperse; isolate the system enough to capture the rate of classical resolution without preventing the environmental interaction itself.

**What holds about the test.** This is, in substance, how decoherence is really tested in laboratories today. Haroche's group in Paris watched a cavity "cat state" of light decohere in real time as photons leaked away, with larger states decaying faster, as theory predicts. The Vienna group (Arndt, Zeilinger, and colleagues) sends large molecules through interferometers and measures interference visibility falling as background gas pressure rises — more environment, faster fade, at the predicted rate. Engineered reservoirs in superconducting circuits and trapped ions provide the tunable coupling the proposal asks for: strong enough to observe, weak enough not to freeze the interaction. The sharpest form of the proposal is **quantum Darwinism** (Zurek): the claim that the environment redundantly *copies* pointer-state information into many fragments, which is why independent observers agree on one classical world — a claim that has received direct experimental support (photonic and NV-center experiments).

**The test's limit.** A macroscopic bath cannot be measured in full; experiments sample accessible fragments of the environment and infer the rest. These tests can verify the translation mechanism and measure its rate. They do not settle outcome selection — the same correction as above applies.

**The simulation form (ours, Phase 1 shelf).** In QuTiP, model a small system coupled to a bath and plot the two curves the proposal asks for, together: the system's interference/coherence decaying on one line, the system–bath entanglement growing on the other. If the translation picture is right, the books balance — the information the system loses equals the information the bath gains. Nothing destroyed; everything accounted. That balance is a falsifiable signature of the framing, not just a philosophy.

---

## 7. The proposal: an electron–photon front end for SFF-OQT

SFF-OQT (Ken's thesis of December 10, 2026) teleports optical states using four layers: **(A)** an entangled optical backbone, **(B)** a partial "seed" injection, **(C)** a deterministic handshake and feed-forward loop, and **(D)** prime-spaced framing for protection against periodic noise. This thesis proposes adding a new piece **in front of** those four layers — a front end — without changing them.

**The front end, step by step:**

1. **Electron writes.** At Alice's station, a free electron is split into two paths and passed by the two faces of the prism, exactly as in the Göttingen experiment. The electron becomes entangled with the photon it emits: electron path ↔ photon polarization, one shared state.
2. **The electron stays home.** The electron is never sent anywhere. It remains at Alice's station, where it is measured.
3. **Photon carries.** The photon enters the SFF-OQT backbone — the entangled optical fields, the fiber or spatial channels, and in Ken's geometry, the Honeycomb Array.
4. **Array routes.** The Honeycomb Array's hexagonal channels carry the optical side of the protocol in parallel, as already designed.
5. **Receiver corrects.** Bob's side runs the existing Layer C machinery: pilot-pulse handshake (SYN/ACK), feed-forward of Alice's measurement results, and electro-optic correction that rebuilds the target state on Bob's field.

**What job does the electron do? Two jobs, both honest ones:**

- **Herald.** Because the electron and photon are entangled, detecting the electron announces: *a good photon was just born, in a known state.* Quantum optics runs on heralding — it is how experimenters know a fragile quantum event actually happened instead of guessing. A heralded source beats a hopeful one.
- **Seed, made physical.** SFF-OQT's Layer B injects a partial "seed" — a low-dimensional suggestion of the state to be sent. Until now the seed was a classical add-on, and it carried an open question (raised in review on Dec 10, 2026): a seed only legitimately helps if the sender *knows* the state being sent — in which case the correct protocol family is **Remote State Preparation**, where prior knowledge is a real, allowed advantage. The electron front end gives the seed a physical home: measuring the electron's path **prepares** the photon in a definite state at the source. Preparation is no longer a suggestion whispered to the protocol; it is an event that happens in hardware, confirmed by a detector click.

**Why a hybrid node is a serious idea, not a novelty:** real quantum networks are expected to be built exactly this way — different physical systems doing what each does best, joined by entanglement. Electrons are steerable, shapeable, and supported by a century of electron-microscope engineering. Photons are unmatched travelers: fast, quiet, and fiber-friendly. An electron–photon entangled pair is a **translator** between a system that is good at *handling* and a system that is good at *traveling*. That translation point is what a front end is.

---

## 8. What this does NOT do (the honesty section)

A thesis that hides its limits is an advertisement. Here are this one's limits, plainly:

1. **It does not teleport matter, electrons, or people.** The electron never travels. Only optical states are teleported, as in the original SFF-OQT.
2. **It does not beat light speed.** The classical feed-forward — Alice's measurement numbers, the handshake — still travels at ordinary speed, and Bob cannot finish before it arrives.
3. **It does not break the fidelity cap.** The rebuilt state can never be better than the entanglement quality and detector efficiency allow. A front end can prepare and herald more cleanly; it cannot repeal that cap.
4. **It does not prove extra dimensions.** Section 6's design rule (budget for the squeeze) stands on Hilbert space and decoherence, which are established. The literal higher-dimension reading remains Ken's speculation, labeled as such.
5. **It is not built.** No part of the electron–photon front end has been constructed or simulated by the author as of this writing. It is a design proposal standing on a published experiment (the Göttingen result) and a published protocol family (teleportation and remote state preparation).

---

## 9. The hard problems (what would fight us)

- **Rate.** Electron–photon pair creation by a passing electron is a faint effect. Useful systems need many good pairs per second; a dim source starves everything downstream.
- **Loss at the handoff.** Every surface, lens, and fiber coupling the photon crosses can absorb or scatter it. A photon lost is a teleportation that silently never happened — which is precisely why the herald (the electron's click) matters: at least the sender *knows*.
- **Detector efficiency.** As in the original SFF-OQT bottleneck list, imperfect detectors inject noise into the measurement record and cap the achievable fidelity.
- **Phase drift and timing.** The electron optics, the optical backbone, and the classical handshake must stay synchronized. The prime-spaced framing of Layer D was designed against periodic interference; the front end adds one more instrument whose timing must join the same discipline.
- **Decoherence everywhere.** The squeeze of Section 6 is not a metaphor at the bench: it is heat, vibration, and stray fields, all day, every day.

---

## 10. How we would test it — in simulation first

Ken's standing rule for SFF-OQT: simulate before building, and build only on his word. The front end enters at **Phase 1** as a small, honest model:

1. **Model the pair.** In QuTiP (the quantum optics simulator already named in SFF-OQT's roadmap), build one **electron path qubit** (two paths = a two-level system) and one **photon polarization qubit**, prepared in an entangled Bell state — the mathematical form of the Göttingen pair.
2. **Send the photon through a lossy channel.** Vary the loss and phase noise. At each setting, the photon may arrive degraded or not at all; the electron's herald tells the sender which runs were real.
3. **Run the teleportation.** Perform Alice's joint measurement, feed the classical result forward, apply Bob's correction.
4. **Score it — against the right bar.** For a single-qubit model, the classical measure-and-prepare limit is **F = 2/3**. (The F > 0.5 figure in the main SFF-OQT thesis is the bar for continuous-variable coherent states — a different model. The two bars must never be mixed; each model is judged against its own.)
5. **Compare honestly.** Run the same test with a conventional photon-only source, and report where the electron front end helps (heralding confidence, preparation certainty), where it does not (raw fidelity under equal loss), and what it costs (rate). Ranges and bands only, with every spread labeled as an observed spread — the reporting discipline Ken's team already uses.

**What would prove the idea wrong:** if, under equal channel conditions, the heralded front end never matches the plain source's fidelity *and* its preparation advantage vanishes once realistic detector inefficiency is included, the front end is decoration, and this thesis should be marked failed and kept on record as such. A design that cannot state its own failure condition is not a design.

---

## 11. Conclusion

A free electron and the photon it creates have been entangled for the first time. That single fact builds a bridge between the microscope world and the teleportation world. This thesis proposes walking Ken's SFF-OQT design across that bridge: the electron stays home and does the writing and the confirming; the photon does the traveling; the Honeycomb Array does the routing; the handshake does the correcting. Underneath the engineering sits Ken's deeper intuition — that what arrives in our instruments is a squeezed shadow of something bigger — and that intuition, stated carefully, is true of quantum states in Hilbert space whether or not extra dimensions ever turn up. So the design rule stands: **budget for the squeeze, measure what survives, and report it honestly.**

Electron writes. Photon carries. Array routes. Receiver corrects.

---

## Sources and credit

- Henke et al., *Nature Physics* (2026) — first entanglement of a free electron and a photon; team led by Claus Ropers, Max Planck Institute for Multidisciplinary Sciences / University of Göttingen. Reached Ken via a public science post (The Scientific Report, Dec 11, 2026); the mechanism is summarized in the authors' own reported terms in Section 4.
- Lou, Wang, Jing et al., *Physical Review Letters* 137, 080801 (2026), East China Normal University — 100-channel parallel optical teleportation on a square grid; the experiment Ken's Honeycomb Array geometry varies.
- Ken Blum, *Seeded Feed-Forward Optical Quantum Teleportation (SFF-OQT)*, Dec 10, 2026 — the parent design this thesis extends; the electron–photon front end is recorded as a dated addendum to that document.
- Ken Blum, *The Honeycomb Array*, Dec 9, 2026 (public, MIT) — the routing geometry referenced throughout.

*Ideas and facts are shared freely, per Ken's standing open-source principle: "they're gifts for humanity."*
