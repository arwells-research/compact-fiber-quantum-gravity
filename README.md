# Effective Quantum and Gravitational Structure from the Compact Fiber
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19434652.svg)](https://doi.org/10.5281/zenodo.19434652)

**Author:** A. R. Wells  
**Affiliation:** Dual-Frame Research Group  
**License:** CC BY 4.0  
**ORCID:** 0009-0003-1053-9421  
**Paper email:** arwells.research@proton.me  
**Contact:** No solicitation for correspondence or media contact

---

## Overview

This repository contains the LaTeX source for the paper:

**_Effective Quantum and Gravitational Structure from the Compact Fiber: Cross-Frame Projection, Hilbert Representation, Born Rule, and Coordinate-Time Metric_**

The paper develops two linked effective programs from the compact fiber established in Paper I. On the quantum side, it derives effective Hilbert-space structure, complex amplitudes, the Born rule, superposition, entanglement, Bell correlations, and a structured account of measurement from the compact fiber and its degree-2 covering behavior. On the gravitational side, it derives an effective coordinate-time metric, recovers the standard first-order PPN structure with \(\beta = \gamma = 1\), and reproduces the classical weak-field tests while also identifying second-order differentiating predictions.

The paper is explicit about derivation status. Imported mathematical structures, theorem-level derivations, and still-open formalization tasks are separated and audited in the manuscript itself.

---

## Main Claims of the Paper

The paper argues that the compact fiber

\[
\mathbb{Z}/4\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z} \times \mathbb{Z}/8\mathbb{Z}
\]

and its degree-2 covering map support both:

1. an **effective quantum-mechanical formalism** as a representational layer rather than primitive ontology, and
2. an **effective gravitational metric structure** derived through coordinate-time projection and reciprocal partition.

More specifically, the paper presents derivation chains for:

- complex amplitudes from the vibrational quarter-turn on the covering fiber,
- inner-product structure from bilinear integration, conservation, and continuity,
- the Born rule \(P = |c|^2\) from phase gauge invariance together with \(L^2\)-uniqueness,
- effective Hilbert-space structure from named coarse-grainings with stated domains of validity,
- Bell correlations for photon polarization and spin-\(\tfrac12\),
- a structured dissolution of the measurement problem through cross-frame projection and projective information loss,
- the effective coordinate-time metric and its first-order equivalence with the standard GR weak-field sector.

The manuscript also anchors the quantum program with a F\"orster-resonance comparison and lays out open tasks for continuous observables, kernel dynamics, quaternion extension, higher-order spatial metric structure, effective field equations, and gravitational-wave polarization/radiation.

---

## Repository Contents

- `paper/compact_fiber_quantum_gravity_cross_frame_hilbert_born_metric.tex` — master LaTeX source for the paper
- `paper/sections/` — section files imported by the master document

If a compiled PDF is added to the repository, it should normally live alongside the LaTeX source in `paper/`.

---

## Build Instructions

Requirements: `latexmk` with a standard LaTeX installation.

Build the paper:

    cd paper
    latexmk -pdf -interaction=nonstopmode -halt-on-error compact_fiber_quantum_gravity_cross_frame_hilbert_born_metric.tex

Clean build artifacts:

    cd paper
    latexmk -C

Expected output:

    paper/compact_fiber_quantum_gravity_cross_frame_hilbert_born_metric.pdf

---

## Relation to the Prior Compact-Fiber Work

This paper is a sequel to the earlier compact-fiber foundation paper. It assumes the compact fiber and its covering structure have already been established, and then asks what effective representational structures follow from that foundation.

In broad terms:

- the earlier paper establishes the compact fiber as the canonical admissibility structure for discrete scalar motion,
- this paper develops effective quantum and gravitational structure from that compact fiber.

---

## Scope and Status

The paper distinguishes between what is claimed as theorem-level or structurally derived, what is imported from standard mathematics, and what remains open.

At a high level, the manuscript presents:

- a quantum derivation program aimed at Hilbert representation, Born-rule emergence, entanglement, Bell structure, and a derived treatment of measurement,
- a gravitational derivation program aimed at the effective coordinate-time metric, the equivalence principle, PPN recovery, and the classical weak-field tests,
- explicit open tasks for the parts of the framework that are not yet fully formalized.

Readers should consult the paper’s derivation-status ledger and open-tasks section for the exact claim-by-claim status.

---

## Citation

If you use or reference this work, please cite the version-specific Zenodo record once assigned.

Recommended citation format:

A. R. Wells (2026).  
*Effective Quantum and Gravitational Structure from the Compact Fiber: Cross-Frame Projection, Hilbert Representation, Born Rule, and Coordinate-Time Metric* (v1).  
Zenodo. 10.5281/zenodo.19434652

This work is released under Creative Commons Attribution 4.0 (CC BY 4.0).