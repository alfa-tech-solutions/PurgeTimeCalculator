# Purge Time Calculator

Estimates how long a multiphase flowline takes to flush the previous fluid after a well is aligned
to the test separator, so the well test starts only when the separator sees fluid from the new
well.

## Access

Open **https://alfa-tech-solutions.github.io/PurgeTimeCalculator/** in any modern browser (Chrome,
Edge, Firefox, Safari), on a computer, tablet or phone. Nothing to install and no account needed:
the calculation runs in your browser, and the data you type does not leave your computer.

## How to use it

The page opens with an example case and its result. Change the inputs and the results update as
you type.

1. **Fluid** tab: PVT correlation, oil gravity (°API), and gas and water specific gravity.
2. **Flow** tab:
   - **2.1 Profile**: line length, number of calculation segments, internal diameter, pipe material
     and wall roughness. If the pipe changes along the line, add **further pipe sections**, each
     with its start distance, diameter, material and roughness. Draw the elevation profile on the
     chart, type the points, or paste them from Excel.
   - **2.2 Model**: holdup and pressure-drop model, and the oil-water emulsion option.
3. **Well test** tab: choose the **boundary condition** and fill in what it asks for:
   - **A, rate and separator pressure known**: the choke bean that passes the rate is calculated.
   - **B, choke bean known**: the rate on which the choke and the line agree is calculated.
   - **C, rate and wellhead pressure known, no choke**: the pressure that arrives at the separator
     is calculated.

   Inputs that the chosen case calculates are locked and show the calculated value. Then set the
   separator and the purge criterion (fraction of new fluid, or stabilization of BSW and GOR).
4. Read the **results**: the purge time and the time to start the test are at the top of the page.

The **Examples** buttons load typical cases (base line, low-rate well, hilly terrain, gas, water,
gas well) to start from.

## What it gives

- **Purge time** until the separator outlet reaches the chosen fraction of new fluid (95 % by
  default), with liquid transit, gas transit and separator washout shown separately.
- **Stabilization criterion** as an alternative: the purge ends when the measured BSW and GOR are
  within a tolerance of the new well's values, given the old fluid's BSW and GOR.
- **Model range**: the purge time with every combination of 3 holdup models and 3 PVT correlations.
- **Checks**: rate against the maximum, flow pattern, choke, terrain slugging and liquid loading,
  each with a short explanation.
- **Animation** of the new fluid moving along the line to the separator, with the pressures and
  temperatures at both ends and the choke data, each marked as input, calculated or measured.
- **Charts**: new-fluid fraction over time, separator meter readings, pressure and holdup along the
  line, and the flow-pattern map.
- **Studies**: sensitivity sweep of any input, comparison of models and correlations, and saved
  scenarios side by side.
- **Units**: metric (Sm³/d, barg, °C), field (bbl/d, psig, °F), or chosen per quantity under
  **Custom** (for example kgf/cm², kPa, K, MMscf/d).

## Saving and sharing

- **Save case** (top bar) saves the case as a `.json` file, under a name you choose; **Open case**
  loads it again. Send the file to a colleague and they open it the same way.
- **Save as scenario** keeps a case in the browser, to compare it with others in the Studies.
- **Report** gives a one-page summary to print or save as PDF.
- **Download PDF** (bottom of the page) gives the technical reference: every equation and
  numerical method, with its source.

## Model

| Part             | Model                                                                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| PVT (black oil)  | Standing, Vasquez & Beggs or Glasø; DAK Z factor with Sutton pseudo-criticals; Beggs & Robinson oil and Lee, Gonzalez & Eakin gas viscosity |
| Holdup           | Flow-pattern model (Taitel & Dukler, Barnea, Taitel & Barnea), drift-flux (Bendiksen) or Beggs & Brill (optional Payne correction)          |
| Pressure profile | Steady state, marched along the line in segments                                                                                            |
| Friction         | Laminar 64/Re up to Re 2300, Haaland from Re 4000, linear blend in between                                                                  |
| Choke            | Sachdeva et al. (critical and subcritical) or Gilbert (critical)                                                                            |
| Transport        | Front transit time with Taylor dispersion, then tanks-in-series separator washout                                                           |

The full description is in the technical reference (**Download PDF** button on the page).

## Scope

A screening tool for planning well tests. Check critical operations against a transient
simulation (OLGA, ALFAsim) and the operator's procedures.

## References

- Taitel, Y., Dukler, A.E. (1976). A Model for Predicting Flow Regime Transitions in Horizontal and
  Near Horizontal Gas-Liquid Flow. AIChE J. 22(1), 47–55.
- Andritsos, N., Hanratty, T.J. (1987). Influence of interfacial waves in stratified gas-liquid
  flows. AIChE J. 33(3), 444–454.
- Barnea, D. (1986). Transition from annular flow and from dispersed bubble flow, unified models
  for the whole range of pipe inclinations. Int. J. Multiphase Flow 12(5), 733–744.
- Barnea, D. (1987). A unified model for predicting flow-pattern transitions for the whole range of
  pipe inclinations. Int. J. Multiphase Flow 13(1), 1–12.
- Taitel, Y., Barnea, D. (1990). Two-phase slug flow. Advances in Heat Transfer 20, 83–132.
- Gregory, G.A., Nicholson, M.K., Aziz, K. (1978). Correlation of the liquid volume fraction in the
  slug for horizontal gas-liquid slug flow. Int. J. Multiphase Flow 4(1), 33–39.
- Wallis, G.B. (1969). One-Dimensional Two-Phase Flow. McGraw-Hill.
- Xiao, J.J., Shoham, O., Brill, J.P. (1990). A Comprehensive Mechanistic Model for Two-Phase Flow
  in Pipelines. SPE 20631.
- Beggs, H.D., Brill, J.P. (1973). A Study of Two-Phase Flow in Inclined Pipes. JPT 25(5),
  607–617.
- Payne, G.A. et al. (1979). Evaluation of Inclined-Pipe, Two-Phase Liquid Holdup and
  Pressure-Loss Correlations. JPT 31(9).
- Sachdeva, R., Schmidt, Z., Brill, J.P., Blais, R.M. (1986). Two-Phase Flow Through Chokes.
  SPE 15657.
- Gilbert, W.E. (1954). Flowing and Gas-Lift Well Performance. API Drilling and Production
  Practice, 126–157.
- Bendiksen, K.H. (1984). An experimental investigation of the motion of long bubbles in inclined
  tubes. Int. J. Multiphase Flow 10(4), 467–483.
- Zuber, N., Findlay, J.A. (1965). Average volumetric concentration in two-phase flow systems.
  J. Heat Transfer 87(4), 453–468.
- Standing, M.B. (1947). A Pressure-Volume-Temperature Correlation for Mixtures of California Oils
  and Gases. API Drilling and Production Practice.
- Vasquez, M., Beggs, H.D. (1980). Correlations for Fluid Physical Property Prediction. JPT 32(6),
  968–970.
- Glasø, Ø. (1980). Generalized Pressure-Volume-Temperature Correlations. JPT 32(5), 785–795.
- McCain, W.D. (1990). The Properties of Petroleum Fluids, 2nd ed. PennWell.
- Dranchuk, P.M., Abou-Kassem, J.H. (1975). Calculation of Z Factors for Natural Gases Using
  Equations of State. JCPT 14(3).
- Sutton, R.P. (1985). Compressibility Factors for High-Molecular-Weight Reservoir Gases.
  SPE 14265.
- Lee, A.L., Gonzalez, M.H., Eakin, B.E. (1966). The Viscosity of Natural Gases. JPT 18(8).
- Beggs, H.D., Robinson, J.R. (1975). Estimating the Viscosity of Crude Oil Systems. JPT 27(9).
- Haaland, S.E. (1983). Simple and Explicit Formulas for the Friction Factor in Turbulent Pipe
  Flow. J. Fluids Eng. 105(1).
- Moody, L.F. (1944). Friction Factors for Pipe Flow. Trans. ASME 66(8), 671–684.
- Levenspiel, O. (1999). Chemical Reaction Engineering, 3rd ed. Wiley, ch. 14.
- Taylor, G.I. (1954). The dispersion of matter in turbulent flow through a pipe. Proc. R. Soc. A
  223, 446–468.
- Taitel, Y., Shoham, O., Brill, J.P. (1989). Simplified transient solution and simulation of
  two-phase flow in pipelines. Chem. Eng. Sci. 44(6), 1353–1359.
- Bendiksen, K.H. et al. (1991). The Dynamic Two-Fluid Model OLGA: Theory and Application. SPE
  Production Engineering 6(2).

---

© ALFA TECH Solutions
