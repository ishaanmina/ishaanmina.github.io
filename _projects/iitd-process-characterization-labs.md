---
layout: page
title: process and characterization labs
seo_title: Hands-on Semiconductor Process and Characterization Labs (IIT Delhi) | Ishaan Jain
seo_description: Course labs at IIT Delhi where I ran sputtering, evaporation, oxidation, boron CVD and RIE, then measured the films and probed I-V and C-V on diodes and MOS capacitors.
description: Hands-on deposition, furnace, CVD and etch steps, followed by film metrology and electrical test.
img: assets/img/iitd-process-lab-flow.png
meta: "IIT Delhi · 2023 · course labs"
importance: 2
category: semiconductor and devices
---

**IIT Delhi** · January – May 2023 · Semiconductor process and characterization course labs

Most of my device work is simulation. This page is about the semester where I ran the tools myself: course
labs in which our group took films and test structures through deposition, thermal steps and etch, and then
measured what we had made. These were teaching labs in a small group, not a production line, and I operated the tool
for each step below.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/iitd-process-lab-flow.png" title="The steps I ran in the IIT Delhi labs, grouped into five stages. The dashed line is the loop that made the labs useful: a measurement decides the next split." class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    The steps I ran in the IIT Delhi labs, grouped into five stages. The dashed line is the loop that made the labs useful: a measurement decides the next split.
</div>

### Vacuum and deposition

Every deposition started with the chamber. I pumped it down, watched the Pirani gauge through the rough
vacuum range and the Penning gauge below it, ran bake-outs, and leak-checked before trusting a base pressure.
Then I deposited copper and boron films by **sputtering** and **thermal evaporation**.

The vacuum part sounds like housekeeping, but it is where most failed runs start. A chamber that will not
reach base pressure is telling you something about a seal or a contaminated surface, and it is far cheaper to
find that before the film than after it.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/iitd-thermal-evaporator.jpg" title="Thermal evaporation chamber at IIT Delhi" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/iitd-ebeam-evaporator.jpg" title="E-beam and thermal evaporation chamber at IIT Delhi" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    High-vacuum evaporation chambers at IIT Delhi, the same type as the ones I used for the deposition steps. Each is pumped by a rotary or scroll pump and a turbomolecular pump. Photo: IIT Delhi, GLAD and Nano-CVD Lab (<a href="https://web.iitd.ac.in/~jpsingh/facilities.php">web.iitd.ac.in/~jpsingh</a>)
</div>

### Thermal processing and the boron CVD split

I ran **oxidation** and **annealing** furnace steps, and a **boron thermal CVD** experiment in which we split
the deposition over **350–850 °C** and **10 s to 10 min**.

The result was the one physics predicts, which is the point of running it: longer runs gave thicker boron
films with lower sheet resistance. Seeing it on a 4-point probe after setting the recipe yourself is a
different thing from reading it in a textbook. It also taught me to plan a split so that one variable moves
at a time, otherwise you cannot say which knob did what.

<div class="row mt-3 justify-content-center">
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/iitd-cvd-tube-furnace.jpg" title="Tube furnace for CVD at IIT Delhi" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    A tube furnace for CVD and thermal steps at IIT Delhi, the same type as the one I used. Photo: IIT Delhi, GLAD and Nano-CVD Lab (<a href="https://web.iitd.ac.in/~jpsingh/facilities.php">web.iitd.ac.in/~jpsingh</a>)
</div>

### Patterning and etch

I spin-coated and developed resist, etched by **reactive ion etching** (plasma dry etch), and did wet etching
with acids and etchants in a fume hood, following the safety data sheets.

### Film metrology

Each film was measured, not assumed:

- **Ellipsometry** for thin transparent film thickness, such as grown oxide
- **Stylus profilometry** for step heights after deposition or etch
- **AFM** for surface roughness at the nanometre scale
- **4-point probe** for sheet resistance, without the contact resistance a two-probe reading includes

Using more than one method on the same film was useful in itself. When two thicknesses disagree, the
difference usually points to an assumption in one of the models, like the optical constants used to fit the
ellipsometry data.

<div class="row mt-3 justify-content-center">
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/iitd-afm.png" title="Atomic force microscope at IIT Delhi" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    An atomic force microscope at IIT Delhi, the same type as the one I used for surface roughness. Photo: IIT Delhi
</div>

### Electrical test

On a probe station I measured **I-V and C-V**, leakage and breakdown on **diodes, MOS capacitors and MIM
capacitors**, and extracted **oxide thickness and doping** from the data.

The extraction is standard and worth stating. In strong accumulation a MOS capacitor's capacitance is set by
the oxide alone, so the oxide thickness follows from the area and the permittivity. In depletion, the slope
of 1/C² against voltage gives the doping of the substrate. Leakage and breakdown then tell you whether the
oxide you grew in step 2 is any good.

<!-- Photo slot: a C-V or I-V plot from your own lab notebook would fit here. Only use real data. -->

### Also in that semester

In the same lab term I measured the critical temperature of a **YBCO** superconductor sample and got a value
outside the lab manual's error margin. The professors re-ran it, found the sample was the problem, and the
manual was revised. To log the old 1000 K temperature meter during the phase-transition runs, I wrote a
small Python and OpenCV program that read the meter display from a camera feed in real time.

Some of the older lab instruments had electronics you could get at, and their readings came out only on
segment displays that we copied down by hand. On those I opened the covers, put probes on the display board
and read the values straight into an Arduino or ESP, so the data was logged automatically instead of written
down.

### Where this connects

These labs are the hands-on side of the process simulation I did later. The
[SPAD thesis](/projects/spad-design-simulation/) runs the same kind of implant, lithography and thermal steps
in Silvaco Athena, and the [CFET work at IMEC](/projects/imec-cfet-mol-parasitics/) depends on knowing what a
real film stack and its tolerances look like.

### Skills

Sputtering · thermal evaporation · oxidation and anneal furnaces · thermal CVD · RIE · wet etch · resist
spin-coat · vacuum systems and leak checks · ellipsometry · profilometry · AFM · 4-point probe · I-V and C-V
characterization · instrument data logging with Arduino or ESP
