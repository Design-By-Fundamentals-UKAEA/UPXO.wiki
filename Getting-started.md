Hi. To help you get started with UPXO, we have created these introductory datasets.

* **Jupyter Notebook Demonstrations**
> These files take you through most of the high level applications of UPXO and hand-hold you along the way using explanations, which may sometimes be verbose. These are distributed with the repository. You may find them under appropriate topics under the demos folder. See further below for more information on some key notebook files, which will be good to start from.

* **Python Script Demonstrations**. 
> These files take you through applications which are often are difficuolt to explain in detail. You may use these as testing grounds of UPXO or templates to deal with UPXO functionalities in a more effective manner.

* **YouTube Videos**
> These videos are made to introduce the most fundamentals of UPXO and some run-rhgouhghs of common problems which can be solved using UPXO. These files are found in this [official YouTube channel](https://www.youtube.com/@UPXODBF).

---

A list of key functionalities can be found [here](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/dev/wikidocs/pages/keyFuncs1.md).

---

**START HERE: `..src/upxo/demos/gschar/gschar1.ipynb` avaialble [here](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/main/src/upxo/demos/gschar/gschar1.ipynb) --> for MCGS2D**.

This Juptyter notebook is a walkthrough for UPXO’s 2D MCGS basic workflow. It shows using the Excel user data input dashboard (`gschar1.xls`) to simulate grain structures, grain detection, morphology characterization, and visualization. It (A) exposes a basic end-to-end UPXO workflow in one place, (B)   helps users to validate that their UPXO environment is working correctly and (C) exposes important core data structures such as `pxt`, `pxt.gs[gsid]`, `lgi` and `prop`. Your key takeaways should be, how:
- to initialize and run a 2D MCGS simulation from an input dashboard,
- temporal slices (`gsid`/`tslice`) organize evolving grain structures,
- to detect grains and interpret state/grain partitioning,
- to compute core morphology metrics (area, aspect ratio, solidity, axis lengths),
- to inspect metadata and per-grain property tables, and
- to visualize labeled grain maps.

---

**Author**: SA. **Last edit**: 13-03-2026