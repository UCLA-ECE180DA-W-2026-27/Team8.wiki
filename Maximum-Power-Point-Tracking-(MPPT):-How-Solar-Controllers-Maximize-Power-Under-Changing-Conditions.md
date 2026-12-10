Maximum power point tracking (MPPT) is an electronic control technique that lets a photovoltaic (PV) system extract the greatest available power from its solar panels. It works by adjusting the panel's operating voltage and current as conditions change. Unlike mechanical solar tracking, which rotates panels toward the sun, MPPT never moves the panel. It changes how the electrical system draws energy from it.

**What you will learn.** By the end of this article you should be able to:

1. Explain why a panel has one best operating point, and find it from current and voltage data.
2. Explain how a DC–DC converter's duty cycle moves the panel to that point.
3. Trace the perturb-and-observe and incremental-conductance algorithms, and name each one's weakness.
4. Explain why partial shading can trap a tracker at the wrong power peak.

**Running example.** One system is used throughout: a 300 W, 60-cell panel charging a 24 V battery. All numbers and curves come from one model of this panel.

## Solar Panel Electrical Characteristics

PV cells convert sunlight into electricity, and cells are combined into modules, or solar panels, to provide useful voltage and power. A panel does not produce the same current at every voltage. Its behavior is described by an I–V curve (blue in Figure 1), with two useful endpoints:

- **Short-circuit current (Isc):** the current at about zero volts. For the example panel, 10.0 A.
- **Open-circuit voltage (Voc):** the voltage when no current flows. For the example panel, 40.0 V.

Both endpoints give zero power ($P = V \cdot I$), because either voltage or current is zero. In between lies the **maximum power point (MPP)**, where $V \cdot I$ is greatest. Plotting power against voltage gives the P–V curve (orange). Under uniform sunlight it has a single peak, and MPPT seeks the voltage at that peak.

![I–V and P–V curves of the example panel](<img width="1070" height="639" alt="image" src="https://github.com/user-attachments/assets/573d7e29-d3da-4725-919d-2a4dd09fe6a6" />)

*Figure 1. The example panel at standard test conditions. Its MPP is 32.0 V × 9.35 A ≈ 299 W. Wired straight to the battery, it is forced to 24 V and delivers 24 V × 9.95 A ≈ 239 W.*

That comparison is the case for MPPT: operating at the right point gives about 25% more power from the same panel in the same sunlight.

## Effects of Sunlight and Temperature

The MPP moves as conditions change, so the controller must keep finding it.

**Irradiance**, the solar power striking a surface per unit area (W/m²), mainly sets how much current the panel produces. In Figure 2(a), a cloud that halves irradiance from 1,000 to 500 W/m² cuts maximum power from 299 W to 149 W.

**Temperature** works differently. In silicon cells, heat slightly raises current but lowers voltage more, so power falls. Commercial crystalline-silicon modules typically lose about 0.45% of power per °C [5]. Panels often run about 30 °C above the air, so cell temperatures above 50 °C are common, costing roughly 12% of rated power [5]. At a 55 °C cell temperature, the example panel drops from 299 W to 264 W, and its MPP voltage shifts from 32.0 V to 28.2 V (Figure 2b). A tracker that stayed at 32.0 V would be in the wrong place.

![P–V curves at two irradiances and two temperatures](<img width="1416" height="563" alt="fig2-irradiance-temperature" src="https://github.com/user-attachments/assets/ab524935-d8a3-45db-8843-2b6e23b8933e" />)

*Figure 2. Clouds mainly scale power down; heat shifts the peak to a lower voltage.*

Panel ratings use **standard test conditions (STC)**: 1,000 W/m² and a 25 °C cell. Real conditions change all day, so tracking runs continuously.

## How an MPPT Controller Works

An MPPT system measures the panel's voltage and current, runs an algorithm that decides whether panel voltage should go up or down, and uses a power converter to carry out that decision (Figure 3).

![Block diagram of panel, converter, battery and controller](<img width="1076" height="480" alt="fig3-block-diagram" src="https://github.com/user-attachments/assets/c32a6ecf-3a7b-4ca7-b581-acbf6534fa7d" />)

*Figure 3. The controller closes a loop: measure the panel, decide, adjust the converter's duty cycle.*

The converter is a **DC–DC converter**, a circuit that takes DC power at one voltage and delivers it at another. It sits between the panel and a battery or an inverter. (An **inverter** converts DC to the AC used by homes and the grid; its **DC bus** is the internal DC connection, usually backed by a large capacitor, where incoming power collects before conversion.)

Inside the converter, a transistor switches on and off tens of thousands of times per second. The **switching duty cycle**, $D$, is the fraction of each cycle the switch is on.

**How duty cycle moves the panel.** In an ideal buck (step-down) converter, $V_\text{battery} = D \cdot V_\text{panel}$ [6]. The battery holds its side near 24 V, so:

$$V_\text{panel} = \frac{V_\text{battery}}{D}$$

| $D$ | Panel voltage | Panel power |
|---|---|---|
| 0.70 | 34.3 V | ≈ 282 W |
| 0.75 | 32.0 V | ≈ 299 W (MPP) |
| 0.80 | 30.0 V | ≈ 292 W |

Raising $D$ lowers panel voltage; lowering $D$ raises it. To the panel, the converter looks like an adjustable load: a resistance $R$ on the output appears as $R/D^2$ at the input [6]. Because energy is conserved, the converter trades voltage for current. The panel's 32.0 V at 9.35 A reaches the battery as about 12.5 A at 24 V.

## Perturb and Observe

Perturb and observe (P&O) is the most common MPPT algorithm because it is simple [2]. It changes the operating voltage slightly, measures the new power, and continues in the same direction if power rose or reverses if it fell.

**Worked example.** At 31.5 V the panel delivers 31.5 V × 9.48 A = 298.6 W. The controller steps to 32.0 V: 32.0 × 9.35 = 299.1 W. Power rose, so it steps again, to 32.5 V: 32.5 × 9.18 = 298.4 W. Power fell, so it reverses. P&O never stops; it keeps stepping back and forth across the peak.

**Step size is a tradeoff** (Figure 4). Starting from 28 V, 0.5 V steps take 7 steps to come within 1 W of the peak, then settle averaging 298.8 W. Steps of 2 V arrive in 2 steps but rattle between 30 V and 34 V, averaging 294.1 W and losing about 5 W continuously. Many controllers therefore use large steps far from the peak and small steps near it [2].

![P&O traces with 0.5 V and 2 V steps](<img width="1416" height="563" alt="fig4-po-step-size" src="https://github.com/user-attachments/assets/112915e7-034a-41da-bed8-7ab8f77753f4" />)

*Figure 4. Small steps track slowly but settle precisely; large steps track fast but waste power at the top.*

**Failure mode: fooled by the sun.** P&O assumes every change in power came from its own step. When irradiance changes quickly, that breaks [2], [3]. Suppose the panel is at its 299.1 W peak and steps to 32.5 V just as a cloud edge clears and irradiance rises 2%. It measures 304.1 W, an apparent +5.0 W, though the step alone cost 0.7 W. P&O credits its step and keeps raising voltage, marching away from the peak for as long as the sun keeps brightening.

## Incremental Conductance

Incremental conductance (IncCond) uses the *slope* of the P–V curve, which is zero at the peak [3]. Differentiating $P = VI$:

$$\frac{dP}{dV} = I + V\frac{dI}{dV}$$

Dividing by $V$ gives a test using only current and voltage:

| Condition | Meaning | Action |
|---|---|---|
| $dI/dV > -I/V$ | Left of MPP | Raise voltage |
| $dI/dV = -I/V$ | At MPP | Hold |
| $dI/dV < -I/V$ | Right of MPP | Lower voltage |

$dI/dV$, estimated from two successive measurements, is the incremental conductance; $I/V$ is the instantaneous conductance.

![P–V curve divided into raise-voltage and lower-voltage regions](<img width="1047" height="581" alt="fig5-inccond-regions" src="https://github.com/user-attachments/assets/460b97c2-99a2-485c-9ad5-0d1fdfdc58a3" />)

*Figure 5. One pair of measurements tells IncCond which side of the peak it is on.*

**Worked example.** At 30.0 V (9.73 A), measurements give $dI/dV \approx -0.13$ A/V, while $-I/V = -0.32$ A/V. Since $-0.13 > -0.32$, the panel is left of the peak: raise voltage. At 32.0 V the two values are −0.296 and −0.292, equal within about 1%, so it holds.

IncCond adds one more branch. If voltage did not change but current did, the change must have come from the sun, not the controller, so it adjusts toward the new conditions instead of misreading the change as the result of its own step [1], [3].

**Compared with P&O**, IncCond knows which side of the peak it is on without stepping past it, can hold at the MPP, and tracks better during rapid changes [3]. The cost is more computation, and sensor noise means real versions still dither slightly [1].

## Partial Shading and Multiple Power Peaks

Partial shading is harder. A tree or chimney may shade some cells while others stay in full sun. Because cells are connected in series, a shaded cell limits the current of its whole chain, and if forced to carry more current it is driven to a reverse voltage and heats up.

A **bypass diode** prevents this. It is wired in parallel with a group of cells (a typical 60-cell panel has three, one per 20 cells) and turns on when its group cannot carry the string's current, routing current around the shaded group.

Bypass diodes protect the panel but create multiple peaks in the P–V curve [7]. In Figure 6, one third of the example panel is shaded to 300 W/m². The **global maximum** is 195 W at 20.8 V, where the shaded group is bypassed. A **local maximum** of only 103 W sits at 35.4 V.

![P–V curve with one third shaded, showing two peaks](<img width="995" height="593" alt="fig6-partial-shading" src="https://github.com/user-attachments/assets/4113d3ff-8dc8-4c7d-8ae7-7c5d242c2cf4" />)

*Figure 6. With one third shaded, the higher peak sits at a much lower voltage.*

If the shadow falls while the tracker is at 32 V, both P&O and IncCond climb to the nearby local peak and settle at 103 W, about half of what is available. Advanced trackers add a wider search or shading detection; Patel and Agarwal, for example, proposed an algorithm that locates the global peak about ten times faster than a conventional controller [4].

## Practical Importance

MPPT appears in solar battery chargers and PV inverters, including microinverters mounted on individual panels. The converter and controller also use energy: at an illustrative 97% converter efficiency, the example's 299 W becomes about 290 W at the battery, still 51 W more than wiring directly. The real benefit depends on the extra energy recovered relative to these losses.

## Summary

MPPT links PV physics with feedback control. Returning to the four goals:

1. **One best point:** the example panel peaks at 299 W at 32.0 V, versus 239 W at 24 V.
2. **The converter:** $V_\text{panel} = V_\text{battery}/D$, so $D = 0.75$ holds the panel at its MPP.
3. **The algorithms:** P&O is simple but oscillates and can be fooled by changing sunlight; IncCond compares $dI/dV$ with $-I/V$ to know which side of the peak it is on.
4. **Partial shading:** a simple tracker can settle on a 103 W local peak while 195 W is available.

## References

[1] T. Esram and P. L. Chapman, "Comparison of photovoltaic array maximum power point tracking techniques," *IEEE Transactions on Energy Conversion*, vol. 22, no. 2, pp. 439–449, Jun. 2007, doi: 10.1109/TEC.2006.874230.

[2] N. Femia, G. Petrone, G. Spagnuolo, and M. Vitelli, "Optimization of perturb and observe maximum power point tracking method," *IEEE Transactions on Power Electronics*, vol. 20, no. 4, pp. 963–973, Jul. 2005, doi: 10.1109/TPEL.2005.850975.

[3] K. H. Hussein, I. Muta, T. Hoshino, and M. Osakada, "Maximum photovoltaic power tracking: An algorithm for rapidly changing atmospheric conditions," *IEE Proceedings – Generation, Transmission and Distribution*, vol. 142, no. 1, pp. 59–64, Jan. 1995, doi: 10.1049/ip-gtd:19951577.

[4] H. Patel and V. Agarwal, "Maximum power point tracking scheme for PV systems operating under partially shaded conditions," *IEEE Transactions on Industrial Electronics*, vol. 55, no. 4, pp. 1689–1698, Apr. 2008, doi: 10.1109/TIE.2008.917118.

[5] J. Oh, B. Rammohan, A. Pavgi, S. Tatapudi, G. Tamizhmani, G. Kelly, and M. Bolen, "Reduction of PV module temperature using thermally conductive backsheets," accepted manuscript, 2018. [Online]. Available: https://www.osti.gov/servlets/purl/1617289

[6] R. W. Erickson and D. Maksimović, *Fundamentals of Power Electronics*, 3rd ed. Cham, Switzerland: Springer, 2020.

[7] H. Patel and V. Agarwal, "MATLAB-based modeling to study the effects of partial shading on PV array characteristics," *IEEE Transactions on Energy Conversion*, vol. 23, no. 1, pp. 302–310, Mar. 2008, doi: 10.1109/TEC.2007.914308.

*Figures 1–6 were generated by the author from a single-diode model of a 60-cell panel (three 20-cell bypass-diode groups) with Isc = 10.0 A and Voc = 40.0 V at STC.*
