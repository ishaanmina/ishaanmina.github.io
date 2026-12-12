---
layout: post
title: A faster way to model CFET parasitics than running TCAD
seo_title: "Modelling CFET Parasitic Capacitance Without Waiting on TCAD | Ishaan Jain"
date: 2026-12-12
description: What my imec master's thesis taught me about middle-of-line parasitics in stacked CFETs, and why I built a physics-based model and my own TCAD viewer.
tags: CFET TCAD DTCO parasitics
categories: devices
related_posts: false
---

My master's thesis at imec asked a simple question: can we predict the parasitic capacitance of a CFET standard cell without running a full 3D TCAD simulation every time a dimension changes? This post explains why that question matters, what I built to answer it, and where the answer stands today.

Device performance figures from the project are under NDA, so everything below is about the problem, the method and the tooling.

## Why parasitics matter more at every node

For decades, shrinking transistors made chips faster and more efficient. That scaling now powers AI accelerators and high-performance computing. But as devices reach the ultra-scaled nanometre regime, the wires and contacts around the transistor stop being a detail. Their parasitic capacitance can rival the capacitance of the transistor itself. Every extra femtofarad has to be charged and discharged on every switch, so energy efficiency and speed both suffer.

The complementary FET (CFET) makes this sharper. It stacks the nFET directly on top of the pFET to save area. That stacking packs the middle-of-line (MOL), the contacts and local interconnect that wire the transistors into a cell, into a much tighter space. Conductors sit closer together, and the coupling between them grows.

## Why TCAD alone is not enough

The standard way to see these effects is TCAD. A 3D TCAD simulation in a tool like Synopsys Sentaurus meshes the full structure and solves the physics on it. It is accurate, but every run needs a new mesh and a lot of compute. That is fine for studying one structure. It is far too slow if you want to sweep dozens of dimensions, or feed parasitics into circuit simulations of many cells.

Design-technology co-optimisation (DTCO) needs exactly that kind of fast iteration. Process engineers want to know how a change in spacing or height affects the circuit. Designers want a model they can drop into SPICE.

## What I built

I worked on a CFET at the A7 node on imec's logic roadmap. The work had three parts.

**A fully parametrised structure.** I described the CFET with 43 geometric and design parameters, so any version of the cell could be generated from a list of numbers. A sweep script then varied 15 or more of those parameters, alone and in combination, and ran the TCAD baseline for each case.

**A physics-based capacitance model.** For each important capacitance, I evaluated several closed-form physical models and fitted them against the TCAD baseline. The goal was an analytical expression in terms of the device dimensions, with no meshing and no solver.

A real cell has many internal nodes, but a circuit simulator only cares about a few terminals. To get there I used Kron reduction. If the capacitance matrix is split into boundary nodes $$b$$ that we keep and internal nodes $$i$$ that we remove, the reduced matrix is

$$
C_{\text{red}} = C_{bb} - C_{bi}\, C_{ii}^{-1}\, C_{ib}
$$

This folds every internal path into an equivalent capacitance between the terminals that matter. The final model writes out a SPICE netlist laid out for use in a process design kit (PDK).

**My own TCAD viewer.** Inspecting 3D TCAD results in the vendor viewer was slow and heavy on CPU and GPU. So I wrote a Python environment that reads TCAD log files directly, renders the device surfaces in 3D quickly, and computes the capacitance between any surfaces I select. It added the features I kept wishing for: opacity control, slicing through the structure, hiding layers and highlighting surfaces. For my daily work it was much faster than Synopsys sVisual. You can rotate two figures made with it on the [project page](/projects/imec-cfet-mol-parasitics/).

## Where the model stands

The physics-based model lands within 10% of the TCAD baseline. That is a solid start, but it is not good enough for industry, which expects agreement within about 1%. I see the result as a framework rather than a finished product. The structure, the fitting pipeline and the tooling are in place, and better physical terms for the hardest couplings should close most of the gap.

Even at 10%, the model is useful for what it was built for. It turns a TCAD run that takes hours into an evaluation that takes moments, so you can explore a design space quickly and save full TCAD for the final checks.

## What I took away

The most interesting part of this project was not the code. It was seeing how directly a process choice, a spacing or a contact height, shows up as a circuit number. That link between the process and the electrical result is what I want to keep working on, in process integration, TCAD or device characterization.

If you work on CFETs or MOL modelling and want to compare notes, I'd be glad to hear from you at [jain.ishaan@zohomail.eu](mailto:jain.ishaan@zohomail.eu).
