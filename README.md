# Soil Properties Calculation from Field Data Dashboard

A browser dashboard that turns site investigation data (SPT, CPT/CPTu, MASW and lab tests) into soil parameters for a random finite element model (RFEM) in PLAXIS 3D.

**[Open the live dashboard](https://rohitkr-mehta.github.io/Soil-Properties-calculation-from-field-data-dashboard/)**

It was developed for an M.Tech project on the reliability of a micropile-supported deep excavation in spatially varying soil. The dashboard prepares the inputs only: it does not run PLAXIS or calculate a probability of failure.

## What it calculates

For each soil layer:

- Effective cohesion c′, friction angle φ′, unit weight γ and small-strain shear modulus G0
- G0,ref for the PLAXIS HS-Small model
- Coefficient of variation (COV): calculated, published and design values
- Vertical and horizontal scales of fluctuation, δv and δh
- Cross-correlation matrix, with a Cholesky check that it is valid

Results can be saved as an HTML report, an Excel workbook or a CSV file.

## How to use it

1. Open the live dashboard. Synthetic demo data is already loaded.
2. Press **Submit and calculate** to see the demo results.
3. To use your own data, choose the file type, the test type and the file for each data set.
4. Check **Correlation settings** (water table, hammer energy, cone factor and others) for your site.
5. Press **Submit and calculate** again after any change.
6. Save the results from the **Export report** tab.

To run it offline, choose **Code → Download ZIP**, extract it and open `index.html` in Chrome or Edge.

Your data files are processed in your browser and are not uploaded.

## Input files

CSV, Excel (first sheet) or text files, with one row per reading and these column names:

| Test | Columns |
|---|---|
| SPT | `bh_id, x_m, y_m, depth_m, layer, N` |
| CPT / CPTu | `cpt_id, x_m, y_m, depth_m, layer, qc_MPa, fs_kPa, u2_kPa` |
| MASW | `site_id, x_m, y_m, depth_m, layer, Vs_mps` |
| Lab tests | `sample_id, x_m, y_m, depth_m, layer, c_kPa, phi_deg, gamma_kNm3, G0_MPa` |

- Use the same layer names in every file. Names containing `CLAY` or `SILT` use the clay formulas.
- Coordinates are needed to estimate δh.
- An optional `gwt_m` column gives the water table depth (m).

Example (SPT):

```csv
bh_id,x_m,y_m,depth_m,layer,N
BH01,34.3,35.8,1.5,CLAY,4
BH01,34.3,35.8,3.0,CLAY,3
```

## Methods

| Quantity | Method |
|---|---|
| Stresses | σ′v = σv − u0, with hydrostatic pore pressure |
| SPT corrections | Energy correction to N60; overburden correction by Liao & Whitman (1986), capped at 1.7 |
| φ′ | Hatanaka & Uchida (1996) for SPT; Kulhawy & Mayne (1990) for CPT in sand; NTH method (Mayne 2007) for CPTu in clay |
| c′ in clay | 0.10·su by default (Sorensen & Okkels 2013), or lab values |
| γ | Robertson & Cabal (2010) for CPT; Mayne (2001) from Vs |
| Vs | MASW; Robertson (2009) for CPT; a selectable Vs–N formula for SPT |
| G0 | ρ·Vs² |
| G0,ref | HS-Small stress correction (Benz 2007), K0 = 1 − sin φ′ |
| δv, δh | Gaussian correlation ρ = exp(−π(τ/δ)²), fitted to detrended data |
| Published COV | Phoon & Kulhawy (1999), Duncan (2000) and others |

The full method notes and references are in the **Export report** tab.

## Assumptions and limitations

- The correlations are empirical. Check that they suit your soil before using the results in design.
- c′ from SPT and CPT is a rule of thumb. Use lab tests for c′ and φ′ in clay where possible.
- K0 assumes normally consolidated soil, so G0,ref is overestimated in overconsolidated clay.
- δh is very uncertain with few boreholes. Run the RFEM for a range of values.
- The φ′–SPT formula can use a coefficient of 20 (default) or 15.4 (60 % energy basis). Check the original source before choosing.
- Some published COV values are assumed; they are marked in the COV tab.
- The method has been tested on synthetic data only, not against a real site.

## Built with

HTML, CSS and JavaScript, with [SheetJS](https://sheetjs.com/) for Excel files.
