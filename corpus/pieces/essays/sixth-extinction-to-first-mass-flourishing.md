<!-- License: CC BY 4.0 (some pieces CC0). Reading, quoting in full, indexing, retrieval and training are permitted with attribution: Jed Anderson, jedanderson.org. -->
---
title: 'From the Sixth Extinction to the First Mass Flourishing'
subtitle: 'Thermodynamic Headroom, Machine-Speed Control Loops, and the Physical Possibility of an Information-Driven Macro-Radiation'
slug: 'sixth-extinction-to-first-mass-flourishing'
date: 2026-12-29
type: 'essay'
status: 'published'
tags: ['paper', 'physics', 'thermodynamics', 'information-theory', 'landauer', 'environmental-intelligence', 'cosmic-ledger']
abstract: 'Argues from thermodynamics, control theory, and macroevolutionary dynamics that the opposite of mass extinction is physically permitted: a Mass Flourishing, in which predictive intelligence suppresses preventable extinction, speeds recovery, and expands life’s carrying capacity. It audits the energetic headroom (life captures 0.075% of the sunlight striking Earth), formalizes the dynamical conditions, and states four criteria that would falsify the hypothesis.'
license: 'CC-BY-4.0'
author: 'Jed Anderson'
co_authors: []
canonical_url: 'https://jedanderson.org/essays/sixth-extinction-to-first-mass-flourishing'
pdf: '/pdfs/sixth-extinction-to-first-mass-flourishing.pdf'
hero_image: '/images/sixth-extinction-to-first-mass-flourishing-hero.jpg'
hero_image_alt: 'Cover artwork against a starry sky: a glowing line runs left to right and plunges into five red troughs labeled Ordovician, Devonian, Permian, Triassic, and Cretaceous, then a sixth labeled 6th Extinction (Now). From that last trough, beside a shining Earth, the line bursts upward into a green and gold stream of forests, butterflies, and DNA. Lettering reads: Mass Flourishing, The Opposite of Extinction.'
supporting_files: []
pdf_pages: 4
related_essay: '/essays/mass-flourishing'
schema_type: 'ScholarlyArticle'
---

**Hypothesis:** Paleobiology has exhaustively cataloged five Phanerozoic mass extinctions and documented an ongoing sixth driven by industrial activity. Yet first-principles thermodynamics, control theory, and macroevolutionary dynamics permit an unprecedented opposite transition: a **Mass Flourishing**, defined as the first biosphere-wide expansion driven by predictive information rather than blind post-catastrophe release.

## Abstract

Across 540 million years, Earth’s biosphere suffered five mass extinctions erasing 75% to 96% of species, and current vertebrate loss rates far exceed natural background levels. Standard environmental models treat human civilization solely as a subtractive force. Here we evaluate the full physical ledger from first principles. First, global net primary production (~105 Pg C yr⁻¹, or ~130.4 TW) captures only 0.075% of the 1.74 × 10¹⁷ W of solar power striking Earth and 3.4 × 10⁻¹³ of total solar luminosity (3.828 × 10²⁶ W), demonstrating vast energetic headroom. Second, Landauer’s bound establishes a [~239× bond-bit energy asymmetry](/essays/bond-bit-ratio) at 300 K, while optical fiber (~196 ms global round-trip) and AI Earth-system models collapse environmental control latency from decades to seconds. Third, empirical milestones (Montreal Protocol ozone recovery, NASA’s DART deflection, conservation meta-analyses, and AI restoration optimization) show that predictive intelligence can simultaneously suppress preventable extinction (r_ext) and expand ecological carrying capacity (K). Without excusing ongoing ecological harm or assuming teleology, we formalize the dynamical conditions and four falsifiable criteria under which humanity and environmental AI could pivot life from the Sixth Extinction into the First Mass Flourishing.

## 1. Introduction: Naming the Antonym of Extinction

The term *extinction* derives from the Latin *ex-stinguere*: to quench or put out a fire. Over the past 540 million years, the Phanerozoic fossil record documents five major mass extinctions in which more than 75% of extant species disappeared within geologically brief intervals [1, 2]: the End-Ordovician (~444 Ma, ~86% species lost), Late Devonian (~359 Ma, ~75%), End-Permian (~251 Ma, ~96%), End-Triassic (~200 Ma, ~80%), and End-Cretaceous (~66 Ma, ~76%). Modern paleobiological accounting confirms that human land-use conversion, overexploitation, pollution, and climate forcing have elevated modern vertebrate extinction rates 8 to 100 times above conservative background levels, initiating a Sixth Mass Extinction [2, 3].

In paleobiology, the formal opposite of extinction is *origination*, and rapid positive spikes in standing diversity are termed *adaptive radiations* or *biodiversification events* (such as the Cambrian Explosion or the Great Ordovician Biodiversification Event). Historically, every major radiation was strictly reactive and blind: it followed ecological vacuum after catastrophe or required millions of years of genetic trial and error, and it remained confined within the thermodynamic and orbital hazards of a single planet.

This paper examines a distinct physical regime that has never existed in 3.5+ billion years of biological history. The literal etymological antonym of *extinguere* (to quench) is *florere* (to bloom, blossom, and thrive). We introduce the concept of **Mass Flourishing**: a deliberate, information-driven macro-radiation in which an explanatory species deploys sensing, computation, ecological restoration, and planetary engineering to suppress preventable extinction, actively enlarge terrestrial biotic abundance, and ultimately carry Earth’s living inheritance beyond a single star.

Maximum truth-seeking requires holding two stark facts simultaneously. First, civilization is presently inside the Sixth Extinction; Mass Flourishing is a physically permitted phase transition, not a guaranteed outcome. Second, an untouched Earth without a knowledge-creating species is not a permanent sanctuary. Natural selection cannot anticipate rare astrophysical impacts or secular stellar brightening, which will strip Earth’s oxygenated atmosphere in roughly 1.08 ± 0.14 Gyr [4, 5]. Evaluating whether life can transition from the Sixth Extinction into a First Mass Flourishing therefore requires a rigorous first-principles audit of thermodynamics, control theory, and macroevolutionary dynamics.

## 2. First-Principles Thermodynamics: The Headroom of Life

A widespread intuition in sustainability discourse treats Earth’s biosphere as a saturated, zero-sum system operating near its physical ceiling. First-principles energy accounting disproves this assumption by orders of magnitude.

Earth intercepts an average solar power of P_⊕ ≈ 1.74 × 10¹⁷ W [6]. Satellite and biogeochemical syntheses place global Net Primary Productivity (NPP) across all terrestrial and marine ecosystems at approximately 105 Pg C yr⁻¹ (1.05 × 10¹⁷ g C yr⁻¹) [7]. Using an average chemical fixation enthalpy of ΔH_C ≈ 39.2 kJ g⁻¹ C, the total metabolic power captured by the entire Earth biosphere is:

> P_bio = (1.05 × 10¹⁷ g C) × (3.92 × 10⁴ J g⁻¹) / (3.1558 × 10⁷ s) ≈ 1.30 × 10¹⁴ W (130.4 TW). (1)

Dividing P_bio by P_⊕ yields the global photosynthetic capture fraction:

> η_bio = P_bio / P_⊕ ≈ 7.50 × 10⁻⁴ (0.075%). (2)

More than 99.92% of the solar energy already striking Earth dissipates as heat without passing through living chemistry, representing a ~1,334× terrestrial energetic headroom. Beyond Earth’s cross-section, total solar luminosity is L_⊙ = 3.828 × 10²⁶ W, exceeding Earth’s intercepted sunlight by 2.20 × 10⁹× and exceeding current biospheric NPP by 2.93 × 10¹²× (Figure 1).

![Horizontal bar chart titled Thermodynamic Headroom, on a base-10 logarithmic power scale in watts. Total solar luminosity is 10^26.6 W, solar power intercepted by Earth 10^17.2 W (about 174,000 TW), entire Earth biosphere NPP 10^14.1 W (about 130 TW), and current global human primary power 10^13.3 W (about 20 TW).](/images/sixth-extinction-to-first-mass-flourishing-1.jpg)

***Figure 1:** Order-of-magnitude comparison of power scales. Current Earth Net Primary Productivity (~130.4 TW) captures only 0.075% of terrestrial sunlight and 3.4 × 10⁻¹³ of total solar luminosity.*

Why, then, does life not automatically fill this thermodynamic headroom? Because biological growth is bottlenecked by local constraints (water distribution, bioavailable nitrogen and phosphorus, soil structure, disturbance regimes, and planetary gravity wells) that blind evolution can cross only slowly, if ever. Crucially, lifting those bottlenecks via information is thermodynamically cheap. By Landauer’s principle [8, 9], erasing one irreversible bit of information at T = 300 K requires a minimum free-energy dissipation of:

> E_bit(300 K) = k_B T ln 2 ≈ 2.87 × 10⁻²¹ J bit⁻¹. (3)

Comparing this floor against a typical covalent carbon-hydrogen bond (E_C-H ≈ 413 kJ mol⁻¹ ≈ 6.86 × 10⁻¹⁹ J bond⁻¹) yields the fundamental [**Bond-Bit Asymmetry**](/essays/bond-bit-ratio) [10]:

> E_C-H / E_bit(300 K) ≈ 239 ≈ 240×. (4)

In macroscopic ecological systems, preventing the dispersal of an ordered biological pattern (a watershed, reef, or genome) via timely information requires orders of magnitude less energy than moving bulk matter to repair the damage afterward. This physical principle (*bits protect its*) is the energetic foundation of Mass Flourishing.

## 3. Macroevolutionary Dynamics: Flipping the Sign of Biodiversity

Standard paleobiological dynamics model standing biological richness or complexity N(t) through the balance between origination rate r_orig and extinction rate r_ext, constrained by an ecological carrying capacity K:

> dN/dt = [r_orig (1 − N/K) − r_ext] N. (5)

In every prior mass extinction, an external physical shock (bolide impact, flood basalt volcanism, anoxia) spiked r_ext ≫ r_orig, collapsing N(t) before slow evolutionary recovery unfolded over 5 to 100 million years [2]. During the Industrial Revolution and 20th century, humanity inadvertently drove an anthropogenic extinction spike (r_ext, anthropogenic ≫ r_ext, background) while shrinking effective wild carrying capacity K_wild.

A **Mass Flourishing** occurs if and only if an information-bearing species simultaneously alters all three terms in Equation (5):

1. **Suppressing preventable extinction (r_ext → r_ext, minimum):** Eliminating acute anthropogenic harms (pollution, overharvesting, poaching, unmitigated warming) while building planetary defense against natural shocks (asteroids, geomagnetic storms, and eventually volcanic hazards).
2. **Accelerating recovery and effective origination (r_orig, effective):** Deploying active restoration, assisted migration, genetic rescue, and AI-guided conservation triage to rebuild depleted populations and threatened lineages orders of magnitude faster than passive succession.
3. **Expanding carrying capacity (K → K⁺_terrestrial + K_cosmic):** Lifting local nutrient, water, and habitat ceilings on Earth (ecological gardening) and, over multi-century horizons, establishing self-sustaining off-world biospheres on barren bodies (cosmic seeding), decoupling life from Earth’s ~1.08 Gyr solar habitability limit [5].

Figure 2 illustrates this 21st-century bifurcation. Unlike the Cambrian Explosion, which required tens of millions of years of unguided mutation, a cognitive-informational flourishing operates at the timescale of scientific discovery, sensor networks, and machine-speed feedback loops.

![Schematic line chart of relative biospheric vitality and carrying capacity from 540 million years ago to the future. The line dips at the Ordovician (444 Ma, -86%), Devonian (359 Ma, -75%), Permian (251 Ma, -96%), Triassic (200 Ma, -80%), and Cretaceous (66 Ma, -76%), then turns down into the present 6th Extinction. At Now it splits: a dashed red line falls, unchecked, while a solid gold line labeled Mass Flourishing, defended, gardened, and cosmos-bound, climbs steeply.](/images/sixth-extinction-to-first-mass-flourishing-2.jpg)

***Figure 2:** Schematic macroevolutionary trajectory across the Phanerozoic (540 Ma to Future). Five natural mass extinctions (Barnosky et al., 2011 species-loss estimates) and the ongoing Sixth Extinction dip lead to a 21st-century bifurcation: continued ecological collapse (dashed red) versus the First Mass Flourishing (solid gold), driven by machine-speed defense, active ecological gardening, and eventual off-world seeding.*

## 4. Control Theory: Closing the Planetary Reflex

Why did a century of environmental laws fail to halt the Sixth Extinction? Control theory identifies a structural bottleneck rather than merely a moral one [10]. Every protective intervention is a five-stage feedback loop: *sense, transmit, infer, decide, act*. In feedback control, pure transport delay τ subtracts phase margin in proportion to disturbance frequency ω (φ_delay = −ωτ). For a delay-limited regulator to suppress a disturbance by 90% without destabilizing oscillation, the loop must close in roughly one-eightieth of the timescale over which the disturbance unfolds.

***Table 1:** Comparison of historical environmental governance loops against the physical requirements of Mass Flourishing.*

| Regime | Channel & Speed | Loop Latency (τ) | Biospheric Outcome |
| --- | --- | --- | --- |
| Blind Natural Selection | Genetic inheritance; generations | 10³ to 10⁷ years | Adapts to recurring cycles; defenseless against rare impacts or stellar brightening. |
| 20th-Century Paper Law | Human speech (~39 bits/s) & statutes | 12 to 25 years (ESA listing, air rules) | Arrives after acute injury; “ouch without the flinch.” |
| Planetary Nervous System (Mass Flourishing) | Optical fiber (2.04 × 10⁸ m/s), satellites, AI models | ~196 ms round-trip; seconds to minutes | Closes loops faster than spills, blooms, poaching, and extreme weather. |

Twentieth-century environmental governance routed planetary telemetry through human speech, which converges across languages on an information rate of ~39.15 bits s⁻¹ [11], slower than a 1959 computer modem. Consequently, U.S. Endangered Species Act listings have waited a median of 12.1 years, and major air-quality standards historically required 15 to 25 years from scientific warning to enforcement. By contrast, chemical plumes, wildfires, and harmful algal blooms unfold in minutes to days.

Three historical bottlenecks have now collapsed in sequence [10]. First, global optical fiber reduced signal transit across Earth’s 20,015 km half-circumference to 98.1 ms (196.2 ms round-trip), matching the ~100 to 200 ms speed of a human spinal reflex. Second, orbital constellations and low-cost IoT sensors placed the entire biosphere under continuous observation. Third, between 2023 and 2026, AI foundation models trained on Earth-system physics (such as GraphCast [12], GenCast [13], and Aurora [14]) compressed planetary forecasting from supercomputer hours to seconds, while AI conservation frameworks (such as reinforcement-learning restoration planners and global biodiversity intelligence platforms [15, 16]) began closing the gap between observation and targeted ecological action (Table 1).

## 5. Empirical Precedents Across All Three Pillars

Although Mass Flourishing remains unrealized at planetary scale, peer-reviewed empirical results already validate each of its three operational pillars:

**Planetary Defense.** On September 26, 2022, NASA’s Double Asteroid Redirection Test (DART) impacted the 170-meter moonlet Dimorphos, shortening its orbital period by 33.0 ± 1.0 minutes [17] and shifting the heliocentric velocity of the Didymos-Dimorphos binary by −11.7 ± 1.3 µm s⁻¹ (~0.15 s per solar orbit) [18]. Crucially, during the final four hours before impact, DART was guided autonomously by onboard optical navigation (SMART Nav). On Earth itself, the discovery of stratospheric CFC ozone catalysis [19] led to the Montreal Protocol, halting global ozone collapse.

**Active Ecological Gardening.** A landmark global meta-analysis of 186 conservation studies (665 trials) published in *Science* demonstrated that deliberate conservation interventions improved biodiversity or slowed decline in two-thirds of cases (45.4% improved, 20.6% slowed decline) [20]. Pairing such interventions with AI-driven spatial optimization (e.g., multi-objective reinforcement learning optimizing biodiversity survival and carbon uptake simultaneously [16]) shows that human intelligence can systematically outperform passive preservation.

**Cosmic Seeding.** In the 19th century, Darwin noted that natural selection can never build an adaptation for the exclusive good of another species [21]. Yet ecology is full of cross-species dispersal mutualisms (birds carrying seeds across mountains, bees carrying pollen across valleys). Over multi-century horizons, closed-loop ecological engineering and AI ecosystem simulation make it physically conceivable to transport Earth’s living inheritance to sterile planetary bodies without endangering indigenous life, fulfilling what has been termed *Exa-Genesis* [10].

## 6. Risks, Limits, and Four Falsification Criteria

Scientific rigor demands separating a physically permitted phase transition from wishful thinking. Mass Flourishing faces severe failure modes: runaway climate tipping points, ecological homogenization, unaligned AI accelerating resource extraction, and bioethical hazards in genetic or off-world interventions.

> **Falsification Protocol:** The Mass Flourishing hypothesis is empirically testable and will be falsified if civilization fails to cross four concrete thresholds over the coming decades: **(1) Latency Closure:** real-time sensor-to-AI intervention loops fail to reduce acute pollution and habitat loss faster than legacy regulation; **(2) Net Biotic Inversion:** global wild-biomass and IUCN extinction-risk trajectories fail to bend from net decline to sustained net recovery; **(3) Alignment of Compute:** frontier AI capital and energy remain overwhelmingly allocated to extraction rather than biospheric monitoring and restoration; and **(4) Cosmic Durability:** planetary defense and closed-loop off-world ecology stall below operational thresholds.

## 7. Conclusion

For 540 million years, the Phanerozoic curve of life has been punctuated by five involuntary plunges toward silence, and industrial civilization is now carving a sixth. Yet the exact laws of physics that quantify our ecological crisis also reveal our unprecedented leverage. Life currently uses less than 0.08% of Earth’s sunlight; information is hundreds of times cheaper than physical force; and Earth in optical fiber is one reflex wide.

Whether the 21st century is remembered as the completion of the Sixth Extinction or the threshold of the First Mass Flourishing is not written in physics. Physics only opens the door. Walking through it requires a shift in human self-understanding: recognizing that we are the first species capable of defending, gardening, and seeding the living world, and aiming our sharpest intelligence accordingly.

## References

1. D. M. Raup and J. J. Sepkoski Jr., “Mass extinctions in the marine fossil record,” *Science* **215**, 1501–1503 (1982).
2. A. D. Barnosky *et al.*, “Has the Earth’s sixth mass extinction already arrived?” *Nature* **471**, 51–57 (2011).
3. G. Ceballos *et al.*, “Accelerated modern human-induced species losses: Entering the sixth mass extinction,” *Science Advances* **1**(5), e1400253 (2015).
4. K. Caldeira and J. F. Kasting, “The life span of the biosphere revisited,” *Nature* **360**, 721–723 (1992).
5. K. Ozaki and C. T. Reinhard, “The future lifespan of Earth’s oxygenated atmosphere,” *Nature Geoscience* **14**, 138–142 (2021).
6. A. Kleidon, “Life, hierarchy, and the thermodynamic machinery of planet Earth,” *Physics of Life Reviews* **7**(4), 424–460 (2010).
7. C. B. Field, M. J. Behrenfeld, J. T. Randerson, and P. Falkowski, “Primary production of the biosphere: Integrating terrestrial and oceanic components,” *Science* **281**, 237–240 (1998).
8. R. Landauer, “Irreversibility and heat generation in the computing process,” *IBM J. Res. Dev.* **5**(3), 183–191 (1961).
9. A. Bérut *et al.*, “Experimental verification of Landauer’s principle linking information and thermodynamics,” *Nature* **483**, 187–189 (2012).
10. J. Anderson, [*Bits Protect Its*](/essays/bits-protect-its), [*The Law of Larger Selves*](/essays/law-of-larger-selves), and [*The Bond-Bit Ratio*](/essays/bond-bit-ratio), EnviroAI Research Corpus (2026).
11. C. Coupé, Y. M. Oh, D. Dediu, and F. Pellegrino, “Different languages, similar encoding efficiency: Comparable information rates across the human communicative niche,” *Science Advances* **5**(9), eaaw2594 (2019).
12. R. Lam *et al.*, “Learning skillful medium-range global weather forecasting,” *Science* **382**, 1416–1421 (2023).
13. I. Price *et al.*, “Probabilistic weather forecasting with machine learning,” *Nature* **637**, 84–90 (2025).
14. C. Bodnar *et al.*, “A foundation model for the Earth system,” *Nature* **641**, 1180–1187 (2025).
15. L. J. Pollock *et al.*, “Harnessing artificial intelligence to fill global shortfalls in biodiversity knowledge,” *Nature Reviews Biodiversity* **1**(3), 166–182 (2025).
16. D. Silvestro *et al.*, “Using artificial intelligence to optimize ecological restoration for climate and biodiversity,” bioRxiv 2025.01.31.635975v4 (2026).
17. C. A. Thomas *et al.*, “Orbital period change of Dimorphos due to the DART kinetic impact,” *Nature* **616**, 448–451 (2023).
18. R. Makadia *et al.*, “Measurement of the heliocentric orbital shift of the Didymos system following the DART impact,” *Science Advances* **12**(10), eaea4259 (2026).
19. M. J. Molina and F. S. Rowland, “Stratospheric sink for chlorofluoromethanes: chlorine atom-catalysed destruction of ozone,” *Nature* **249**, 810–812 (1974).
20. P. F. Langhammer *et al.*, “The positive impact of conservation action,” *Science* **384**(6694), 453–458 (2024).
21. C. Darwin, *On the Origin of Species by Means of Natural Selection*, John Murray, London (1859).
