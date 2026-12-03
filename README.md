<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/profile-light.svg">
  <img alt="Ben Cassie: Rules decide, models explain. Nothing silently overwrites a conflict." src="assets/profile-light.svg" width="100%">
</picture>

<div align="center">

**Rules decide, models explain. Nothing silently overwrites a conflict.**

A home for my personal projects and research: deterministic systems, approval gates and Lean 4 proofs.

[![Seal](https://img.shields.io/badge/Seal-approval%20gate-1a1a1a?style=flat-square)](https://velvetmonkey.github.io/seal/)
[![SafeMesh](https://img.shields.io/badge/SafeMesh-CRDTs%20in%20Lean-b1420a?style=flat-square)](https://velvetmonkey.github.io/safemesh/)
[![Lean 4 proof corpus](https://img.shields.io/badge/Lean%204-proof%20corpus-2f6ea3?style=flat-square)](https://velvetmonkey.github.io/lean/)

</div>

**[Entity Desk](#entity-desk) · [Seal](#seal) · [Research foundation](#research-foundation) · [What checked means](#what-checked-means)**

## Entity Desk

Entity Desk is a current project, built around one rule: deterministic software finds conflicts, and a model only explains them.

- **Stack and sources:** C#/.NET over public open data (GLEIF, SEC EDGAR and Wikidata).
- **Method:** A deterministic reconciliation pass compares records and highlights disagreements between sources. A language model explains each disagreement in plain terms. Nothing silently overwrites a conflict.
- **First feature:** Deal Watch.
- **Status:** Private repository, not yet public. Repository link, architecture notes and a Deal Watch walkthrough will occupy this slot once the project is published.

## Seal

Seal is the first shipped instance of the same thesis: deterministic rules enforce the boundary, with signed decision receipts when the receipt directory is writable.

It is a local MCP approval gate for Claude Code. Protected tool calls pause for exact-call inspection, run at most once after approval, refuse calls that drift from what was approved and write signed decision receipts when the receipt directory is writable. Seal is a gate, not a sandbox. Checking a receipt does not establish that the recorded tool effect happened.

- **[Docs and install](https://velvetmonkey.github.io/seal/start/install/)** · [Source](https://github.com/velvetmonkey/seal) · [Receipt checker (browser)](https://velvetmonkey.github.io/seal-check/) · [Assurance kit (CLI)](https://github.com/velvetmonkey/seal-assurance-kit)
- **Related tools:** [collision-check](https://github.com/velvetmonkey/collision-check) tests whether an observed field set suffices to justify a claim within a declared finite or sampled space; [Roundtable](https://github.com/velvetmonkey/roundtable) coordinates AI coding CLIs behind a local MCP server.

## Research foundation

Lean 4 proofs state their model, axiom footprint and non-claims.
[SafeMesh](https://github.com/velvetmonkey/safemesh) connects Rust CRDTs to Lean convergence proofs through differential tests; bindings and wire encoding remain tested engineering.
I co-authored [*Observers Are All You Need*](https://github.com/FloatingPragma/observer-patch-holography/blob/main/paper/observers_are_all_you_need.pdf) and contributed Lean proofs of stated propositions, not OPH's wider claims.
My related paper is [*Barrier asymmetry in self-modelling gradient flow: a witness-corrected free energy*](https://doi.org/10.5281/zenodo.20179565).
[Witness Lab](https://github.com/velvetmonkey/witness-lab) and [Reasoning compiler](https://github.com/velvetmonkey/reasoning-compiler) test claims with explicit failure cases.

[Lean 4 proof corpus index](https://velvetmonkey.github.io/lean/)

## What checked means

**Claims need receipts.** Lean proofs apply only to their stated models and axiom footprints. Differential tests, finite conformance checks, numerical demos and deployed software each carry a different scope. Non-guarantees stay visible alongside the claims.

For the shipped tools, start with [Seal's guarantees and non-guarantees](https://github.com/velvetmonkey/seal#guarantees-and-non-guarantees) and [SafeMesh's proof boundary](https://velvetmonkey.github.io/safemesh/proof/).

[Website](https://velvetmonkey.github.io/) · [ORCID](https://orcid.org/0009-0004-1899-7627) · [Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.identifiers.identifier:%220009-0004-1899-7627%22)
