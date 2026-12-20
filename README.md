# SAE AS568D & ISO 3601-1 3D O-Ring & Cutaway Piston Gland STEP CAD Library

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25460466.svg)](https://doi.org/10.5281/zenodo.25460466)
[![License: MIT](https://img.shields.io/badge/License-MIT-0D9488.svg)](LICENSE)

![OXXRING AS568 & ISO 3601 3D CAD Hero Showcase](renders/OXXRING_AS568_ISO3601_3D_CAD_Hero_Showcase.png)

> **Permanent CERN Zenodo Archive (DataCite DOI):** Concept DOI [`10.5281/zenodo.25460466`](https://doi.org/10.5281/zenodo.25460466) · Version `v1.0.1` DOI [`10.5281/zenodo.25460467`](https://doi.org/10.5281/zenodo.25460467)

**Free, open-source, metrology-verified 3D CAD library (`.STEP` AP214/ISO 10303-21 + `.STL`)** of the 28 most widely used industrial **SAE AS568D inch** and **ISO 3601-1 metric** O-rings, paired with **2 cutaway hydraulic piston gland reference assemblies** demonstrating nominal thermal expansion clearance vs. compact-gland groove-lock risk.

Generated directly via **OpenCASCADE 7.9.3** (`build123d 0.12.0`) with automated B-Rep validity and analytical torus metrology verification (**0.000% volume error**, **0.000 mm OD/CS error**, **0.000 mm³ assembly interference**).

---

## What Is Included (30 Verified `.STEP` + 30 `.STL` Files)

| Folder | Count | Description |
| :--- | :---: | :--- |
| `step/as568/` | **16** | Workhorse **SAE AS568D** dash sizes spanning all five standard cross-sections (`1.78`, `2.62`, `3.53`, `5.33`, `6.99 mm`): `-006, -010, -012, -014, -110, -114, -116, -120, -210, -214, -218, -222, -325, -330, -338, -425`. |
| `step/iso3601_metric/` | **12** | Common **ISO 3601-1 / DIN 3771** metric O-rings (`CS 2.00` to `5.00 mm`): `10×2.0, 12×2.0, 16×2.0, 20×2.5, 25×2.5, 25×3.0, 30×3.0, 32×3.5, 40×3.5, 50×4.0, 60×5.0, 80×5.0 mm`. |
| `step/reference_glands/` | **2** | **AS568-214** (`ID 24.99 × CS 3.53 mm`) 270° cutaway static piston gland assemblies (`H = 2.80 mm`, `0.05 mm` radial clearance, volume-conserved compressed stadium O-ring profile): **Standard Safe Gland (`G = 4.80 mm`)** vs. **Compact Risk Gland (`G = 4.20 mm`)**. |
| `stl/` | **30** | Watertight, manifold binary `.STL` meshes (`0.005 mm` ring deflection / `0.01 mm` assembly deflection) ready for 3D visualization, FEA meshing, and rapid prototyping. |
| `CATALOG_MANIFEST.csv` | 1 | Complete dimensional table (`ID`, `ID tol`, `CS`, `CS tol`, `OD`, exact OCCT volume, typical applications). |
| `CAD_METROLOGY_QA_20261220.json` | 1 | Automated OpenCASCADE metrology & B-Rep audit receipt for all 30 models. |

---

## Why We Included Two Cutaway Gland Assemblies (`G = 4.80 mm` vs. `G = 4.20 mm`)

When upgrading an existing hydraulic or process seal from NBR to **FKM** or **FFKM**, engineers often keep a legacy compact groove (`G = 4.20 mm` for an AS568-214 seal). Because fluoroelastomers have higher linear thermal expansion coefficients (`α ≈ 1.8×10⁻⁴ K⁻¹` for FKM; `2.4×10⁻⁴ K⁻¹` for FFKM) than steel housings (`α ≈ 1.2×10⁻⁵ K⁻¹`), coupled thermal expansion plus moderate fluid swell can push groove fill past **100%**, causing hydrostatic extrusion and split seals:

| AS568-214 Piston Gland (`H = 2.80 mm`) | Groove Width `G` | Ambient Fill (`F₀`) | Hot + Swell Nominal Fill (`ΔT = +100 K`, `15%` Swell, FKM) | Worst-Case Tolerance Fill | Engineering Status |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Standard -2XX Safe Gland** | `4.80 mm` | `72.8%` | `88.3%` | `96.0%` | Safe operating margin (`0.35 mm/side` ambient clearance) |
| **Compact Risk Gland** | `4.20 mm` | `83.2%` | **`100.9%`** | **`110.1%`** | **Volumetric Groove Lock (>100% fill)** |

Both cutaway assemblies model the **exact area-conserved compressed elastomer profile** (`h = 2.796 mm`, `w = 4.100 mm`, `A = 9.787 mm²`) with zero B-Rep solid interference (`0.000 mm³`) so you can inspect axial thermal-expansion clearance directly in SolidWorks, Inventor, Creo, Siemens NX, Fusion, FreeCAD, or Onshape.

---

## Independent B-Rep & Metrology QA Summary

- **CAD Kernel**: OpenCASCADE 7.9.3 (`build123d 0.12.0`, ISO 10303-21 AP214 STEP with preserved XCAF assembly colors)
- **O-Ring Accuracy**: `28/28` PASS — `0.000%` max analytical torus volume deviation ($V = 2\pi^2 R r^2$), `0.000 mm` max OD & CS deviation
- **Assembly B-Rep Check**: `2/2` PASS (`BRepCheck_Analyzer`: `3/3` valid closed solids, `0` open shells, `0.000 mm³` interference, verified `0.050 mm` radial extrusion gap)

---

## Companion Open Engineering Tools & Catalog References

- **Interactive AS568 & ISO 3601 Size Chart**: [oxxring.com/pages/size-guide](https://oxxring.com/pages/size-guide)
- **Free O-Ring Groove & Thermal Fill Calculator**: [oxxring.com/pages/o-ring-groove-design-calculator](https://oxxring.com/pages/o-ring-groove-design-calculator)
- **AS568 Inch O-Ring Catalog (NBR, EPDM, FKM, VMQ, FFKM)**: [oxxring.com/collections/as568-o-rings](https://oxxring.com/collections/as568-o-rings)
- **DIN / ISO 3601 Metric O-Ring Catalog**: [oxxring.com/collections/din-iso-metric-o-rings](https://oxxring.com/collections/din-iso-metric-o-rings)
- **Empirical Material Selection & Failure Guide**: [FKM vs. EPDM vs. NBR O-Ring Selection & Failure Guide](https://oxxring.com/blogs/knowledge-base/fkm-vs-epdm-vs-nbr-o-ring-selection-failure-guide)

---

## License

Released under the **MIT License** — free for commercial, OEM, maintenance, and academic CAD assemblies. Maintained by the **OXXRING Technical Applications Team** (`support@oxxring.com`).
