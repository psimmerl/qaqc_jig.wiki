# Meeting Minutes
Minutes for the weekly Caltech BTL thursday meetings

---
# November 2023
## 2023-11-01
Discussed light yield vs bar, measuring glue width and comparing to light yield. Milano group has a way to decorrelate their test setup so there are no systematic errors (or the systematic errors the same across all channels?). Visitor (name sp?) coming 2023/11/7 for a day and will has a good setup for diagnosing LYSO crystals, need to test this setup and learn how to use it. Tray assembly workshop during CMS week (2023/12/4-2023/12/8) at CERN. 

---
# October 2023
## 2023-10-11
Paul Simmerling, Kai Svenson, Alex Albert, Zichun Hao, Thomas Sievert

Discussed BTL and the modules, Kai showed us how to use the QAQC jig/gui and what the settings we can change are (bias, over-voltage, software trigger, hardware trigger, etc), Kai also briefly showed us what he did this summer, talked about SPE and LYSO measurements, looked at the plots from the new modules glued on 2023-10-04 at Caltech, had a discussion on possible projects we need to do for commissioning (commented out, look at this page in raw). 

<!--
### Possible tasks/projects
#### Short Term
- ❗Read-the-docs wiki or similar (Github pages/wiki for now)
- ❗Gluing tests in different humidity
    - Glue two pieces of glass with similar dimensions to the LYSO and SiPM at varied humidity. Measure the force is takes to pull the pieces apart after different curing times.
- ❗Make analysis faster
    - Parallelize (this might be fairly simple... channel structure lends itself to being parallelized)
        - First step could be doing the integrations in parallel (if done per channel ~32x speed up)
        - Optimize hardware delays (currently hardcoded to a semi-arbitrary value that kai found worked)
        - Improve integration
- Excess noise factor (ENF) to compare theoretical width of photoelectron peak and what we observe (jason's suggestion) 
- Geant4 simulations of LYSO & SiPM
- Decide on what source will be used to characterize (LYSO vs sodium, cesium)
    - Add stepper motor back if we don't use LYSO?
- Maybe see if we could do simultaneous fit on multiple histograms to find leakage

#### Long Term
- Gluing
    - Maybe come up with a way to visually inspect glue
    - Need plastic scraper for spreading glue
- Develop QAQC procedure and cuts
    - "Good" vs "Bad" module
- Website needs multiple source options (instead of *just* LYSO)
- Create miniature commissioning setup with FEE
- How do we incorporate BTL into the trigger system
- Further R&D work for scintillator (shape, size, material, etc) and SiPM (pad size, resolution, etc)
-->

