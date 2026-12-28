# Pipe flow and pressure loss in Excel

How much pressure does a cooling water line lose to friction, and how much does the pipe diameter matter?

At **30 L/min** through **20 m** of straight pipe, increasing the inside diameter from 20 mm to 40 mm reduces the calculated pressure drop from **36.28 kPa to 1.17 kPa**. That is a **96.8% reduction** under the example conditions. The values are model predictions based on assumed inputs.

[Download the Excel workbook](https://github.com/Venkata-Suresh-Babu/pipe-flow-analysis-excel/raw/refs/heads/main/Pipe_Flow_Analysis.xlsx)

![Pressure drop at 30 litres per minute falls from 156.30 kPa at 15 mm to 0.66 kPa at 45 mm.](pressure-drop.svg)

Doubling the bore quadruples the flow area. At a fixed flow rate, that cuts the mean velocity to one quarter. Friction loss falls sharply because the Darcy–Weisbach equation includes both the square of velocity and the ratio of pipe length to diameter.

## Run the example

Open **Pipe_Flow_Analysis.xlsx** in Microsoft Excel. The workbook uses cell formulas and a linked chart. No macros or add-ins are required.

1. On **Pipe**, enter the operating conditions in the four yellow cells below. Use the actual inside diameter of the pipe.
2. Check that `C15` shows **Ready**. Follow the calculations in `C18:C28` from unit conversion to hydraulic power loss.
3. Open **Diameters** to compare seven fixed bores from 15 to 45 mm. This sheet uses the flow rate, length, roughness and water properties from **Pipe**. Changing `C10` affects only the single-pipe calculation.

| Input | Cell on Pipe | Example |
|---|---|---:|
| Volumetric flow rate | C9 | 30 L/min |
| Inside diameter | C10 | 25 mm |
| Distance between gauges | C11 | 20 m |
| Absolute wall roughness | C12 | 0.045 mm |

The example assumes water at 20 °C with a density of 998.2 kg/m³ and a dynamic viscosity of 1.002 mPa·s. The roughness represents an assumed new steel surface.

## Results for the 25 mm pipe

| Quantity | Calculated value |
|---|---:|
| Mean velocity | 1.019 m/s |
| Reynolds number | 25,368 |
| Flow regime | Turbulent |
| Darcy friction factor | 0.02864 |
| Pressure drop | 11.864 kPa |
| Friction head loss | 1.212 m |
| Hydraulic power dissipated | 5.932 W |

## Calculation method

The workbook converts flow rate to m³/s, diameter to metres and dynamic viscosity to Pa·s. It calculates cross-sectional area $A = \pi D^2/4$, mean velocity $V = Q/A$ and Reynolds number $Re = \rho VD/\mu$.

| Reynolds number | Treatment |
|---|---|
| Below 2,000 | Laminar flow. The Darcy friction factor is $f = 64/Re$. |
| 2,000 through 4,000 | Transitional flow. The workbook displays `n.a.` for the friction factor and dependent losses because the regime is uncertain. |
| Above 4,000 | Turbulent flow. The workbook estimates the Darcy friction factor with the Swamee–Jain equation. |

For a gauge spacing $L$, the Darcy–Weisbach equation gives pressure drop in pascals.

$$
\Delta p = f \frac{L}{D} \frac{\rho V^2}{2}
$$

The workbook reports pressure drop in kPa. It uses the value in pascals to calculate head loss $h_f = \Delta p/(\rho g)$ and hydraulic power loss $P = Q\Delta p$, with $g = 9.81$ m/s².

## Check the calculation

Keep the 25 mm bore and 20 m gauge spacing. Change only `Pipe!C9`.

| Flow rate | Expected regime | Expected pressure drop in C26 |
|---:|---|---:|
| 1 L/min | Laminar | 0.03484 kPa |
| 3 L/min | Transition | n.a. |
| 30 L/min | Turbulent | 11.86401 kPa |

For an independent check of the first row, the Hagen–Poiseuille equation gives $128\mu LQ/(\pi D^4) = 34.84$ Pa after rounding. Dividing by 1,000 gives the value shown in kPa. Restore 30 L/min to reproduce the chart above.

## Scope and limitations

The model assumes steady, fully developed flow of incompressible water through a full, straight, horizontal pipe of constant diameter. It excludes entrance effects, bends, valves, elevation changes and pump efficiency. The calculated power represents frictional dissipation in the pipe. Selecting a pump or an economical pipe size requires additional system and cost data.

## References

- [US EPA, EPANET 2.2 User Manual](https://19january2021snapshot.epa.gov/sites/static/files/2020-05/documents/epanet_userss_manual_2.2.0.pdf#page=32), sections 3.1 and 12.1. Pipe head loss and friction factor methods. This workbook leaves transitional losses undefined.
- [Cairo University, MEP 588, Physical Properties of Water](https://acc-vlab.cu.edu.eg/files/diploma/teaching/7__MEP-588_Teaching_Materials_Videos_and_References_for_Fluid_dynamics/MEP588-Part3-Reference.pdf#page=12), page 12. Density and viscosity at 20 °C.
