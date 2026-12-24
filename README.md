# 🔬 ShodhaAstra

### All-in-One Scientific Laboratory Calculator Suite

ShodhaAstra brings frequently used wet-lab calculations into one browser-based workspace. It is designed for researchers, laboratory professionals, life-science students, pharmacologists, and experimental scientists working with solutions, dilutions, formulations, buffers, cell cultures, and PCR/qPCR master mixes.

🌐 **[Open ShodhaAstra](https://researchhassle.github.io/SciCalcStudio/)**

> **Version note:** The features below describe the updated application. If the live website has not yet been updated with the latest HTML file, it may differ from this README.

---

## ✨ Key Features

ShodhaAstra includes eight specialised tools: seven calculators are available together in the All-in-One Workbench, and the Neubauer Counter has its own tab.

### 1. 🧪 Molarity & Solution Preparation Suite

- Calculate solute mass from molarity, volume, and molecular weight.

- Calculate solution volume from solute mass and concentration.

- Calculate molarity from solute mass, molecular weight, and volume.

- Calculate stock dilution volumes using the dilution equation.

- Work with common concentration and volume units.

**Equations**

- Mass: `m = M × V × MW`

- Volume: `V = m / (M × MW)`

- Molarity: `M = m / (MW × V)`

- Dilution: `C₁V₁ = C₂V₂`

Use consistent units: for the first three equations, mass is in grams, volume in litres, molarity in mol/L, and molecular weight in g/mol.

### 2. ⚖️ Moles ⇄ Grams Molecular Converter

Convert between mass and amount of substance using molecular weight, with flexible input units and a unit-prefix breakdown.

- Moles: `n = m / MW`

- Mass: `m = n × MW`

### 3. 🧫 Dilutions & Multi-Step Serial Dilution Matrix

Plan concentration gradients for laboratory assays and experimental workflows.

- Set the initial stock concentration, dilution factor, number of steps, and final volume per well.

- Use 2×, 3×, and 10× dilution presets or enter a custom factor.

- View calculated concentrations, log₁₀ values, a plate visualisation, and pipetting guidance.

- Copy the generated pipetting instructions.

### 4. 🐁 In Vivo Formulation & Animal Dosing Calculator

Estimate drug and formulation requirements for experimental animal dosing.

- Enter dose, animal body weight, dosing volume, and number of animals.

- Calculate working concentration, total drug mass, and formulation volume.

- Configure solvent ratios and view DMSO master-stock and sequential preparation guidance.

- Work with DMSO, PEG300, Tween 80, and saline or double-distilled water.

### 5. 🧬 Chemical Formula & Molecular Weight Engine

Calculate formula weight and elemental composition from chemical formulas.

- Parse formulas containing parentheses and hydrate notation.

- View element counts, mass contributions, and mass percentages.

- Copy the calculated molecular weight.

Examples: `NaCl`, `C6H12O6`, `CuSO4*5H2O`, `(NH4)2SO4`, and `C4H11NO3`.

### 6. 🧴 Standard Buffer & Solution Recipe Book

Scale selected laboratory buffer recipes to the desired preparation volume.

- Use volume presets from 100 mL to 10 L or adjust the volume.

- View scaled reagent quantities, weighing tables, and preparation notes.

- Copy the reagent table.

### 7. 🔬 Neubauer Counter & Cell Seeding Calculator

Count unstained animal-cell suspension images from the four large corner squares of an Improved Neubauer chamber. Image processing runs locally in the browser.

- Upload four separate images: top-left, top-right, bottom-left, and bottom-right.

- Automatically detect cells and review or manually adjust markers and counting regions.

- Apply the top/left inclusion and bottom/right exclusion rule when enabled.

- Calculate cell concentration and total cells using the dilution factor and entered total suspension volume.

- Plan seeding by cells per well or cells per cm² for **4-, 6-, 12-, 24-, 48-, 96-, 384-, and 1536-well plates**.

- Enter the well count, final volume, optional growth area, and extra mixture percentage; view required cell suspension and medium.

- Export a detailed printable report, including annotated images, count details, detection settings, and the current seeding calculation. Choose **Print / Save as PDF** in the report window.

- Save count summaries in the browser's session log.

**Counting equations**

For the included large corner squares of an Improved Neubauer chamber (1 mm² per square, 0.1 mm depth):

- `Cells/mL = (sum of counts ÷ number of included squares) × dilution factor × 10⁴`

- `Total cells = cells/mL × total suspension volume (mL)`

The calculator can display a preliminary result with fewer than four included corners. Review all four corners and manually verify detections before using results. Enter the **entire available suspension volume**, not only the volume loaded onto the chamber. Plate growth areas and working volumes vary by manufacturer and must be verified.

### 8. 🧬 MasterMix — PCR, qPCR, cDNA & NGS Master Mix Calculator

Build an editable reaction recipe, then scale shared reagents for a batch of reactions. MasterMix is available in the All-in-One Workbench and in its own navigation tab.

- Start with 11 editable presets: standard, hot-start, high-fidelity, multiplex and direct/blood PCR; SYBR Green and TaqMan probe qPCR; digital PCR; one-step RT-qPCR; cDNA synthesis; and NGS library amplification. Custom mixes are also supported.

- Set reaction count, final volume per reaction, separately added template or sample volume, and overage as a percentage or a number of extra reactions.

- Add, edit, or remove reagents; calculate stock-to-final concentrations and automatically fill the remaining shared-mix volume with the selected solvent.

- Review live batch totals and pipetting guidance, and tick off reagents as you work.

- Copy the worksheet as tab-separated data, export it as CSV, or print it. Use the browser's **Save as PDF** option if available.

- Recipes and run settings are saved locally in the browser when browser storage is available; nothing is uploaded.

**Master mix equations**

- Effective reactions: `reactions × (1 + overage % ÷ 100)`, or `reactions + extra reactions`.

- Reagent total: `volume per reaction × effective reactions`.

- Final concentration: `stock concentration × (reagent volume ÷ final reaction volume)`.

- Solvent fill: `final reaction volume − template volume − sum of shared reagent volumes`.

Presets are editable starting points, not validated protocols. Confirm reagent concentrations, magnesium, primer/probe ratios, enzyme requirements, and cycling conditions against the manufacturer’s instructions and your laboratory SOP.

---

## 🎯 Who Can Benefit?

- Research scientists and laboratory researchers

- Microbiologists, molecular biologists, and biochemists

- Biotechnology and drug discovery researchers

- Pharmacologists and preclinical researchers

- Undergraduate and postgraduate science students

- Academic institutions and research laboratories

## 🚀 Getting Started

1. Open the **[live application](https://researchhassle.github.io/SciCalcStudio/)** in a browser.

2. Choose a calculator from the navigation, or use the All-in-One Workbench.

3. Enter the required experimental parameters and check the units.

4. Review the result and independently verify important calculations.

The application is designed as a browser-based tool. The updated single HTML file can also be opened locally; Neubauer image analysis runs in the browser. Browser features such as printing, clipboard access, and local storage depend on browser permissions and settings. A local copy will not automatically update the published website.

## 🧮 Scientific Accuracy & Responsible Use

ShodhaAstra is a computational aid, not a substitute for experimental validation, professional judgment, institutional standard operating procedures, or approved protocols.

- Verify chemical formulas, molecular weights, and units before preparing solutions.

- Validate dilution schemes before transferring experimental samples.

- Independently review animal dosing, solvent compatibility, and preparation instructions; follow institutional and animal ethics requirements.

- Review automated cell detections, counting boundaries, and seeding assumptions. Confirm plate specifications and suitability for your cell line.

- Verify MasterMix presets and reagent concentrations against your kit or protocol; do not treat presets as validated experimental conditions.

- Treat PDF reports as user-generated session snapshots, **not tamper-evident audit trails or validated regulated records**. Retain original images and follow your laboratory's recordkeeping procedures.

## 🌱 Future Development

Potential additions may include pH and buffer-capacity tools, enzyme kinetics, antibiotic stock calculators, protein concentration and dilution tools, and OD₆₀₀-based cell-density calculations. These are ideas for future development, not current features.

## 🤝 Contributions

Suggestions, bug reports, feature requests, and scientific feedback are welcome:

1. Open an issue in the [GitHub repository](https://github.com/researchhassle/SciCalcStudio).

2. Describe the problem or proposed feature and include relevant calculation examples.

3. Submit a pull request if you would like to contribute code.

## ☕ Support the Project

If ShodhaAstra is useful to your research or laboratory work, consider supporting its continued development through the support option in the application. Thank you for supporting open scientific tools!

## 📜 License

Refer to the repository's `LICENSE` file, if provided, for the applicable terms of use and distribution.

---

## 🔬 Project Information

- **Project:** ShodhaAstra — All-in-One Science Lab Calculator Suite

- **Live application:** [https://researchhassle.github.io/SciCalcStudio/](https://researchhassle.github.io/SciCalcStudio/)

- **GitHub repository:** [https://github.com/researchhassle/SciCalcStudio](https://github.com/researchhassle/SciCalcStudio)

- **Developed by:** [Ram Bharti, PhD](https://www.linkedin.com/in/ram-bharti-phd-754921405/)

*Built for science. Designed for researchers.*
