## Introduction

Maximum power point tracking (MPPT) is an electronic control technique used in photovoltaic (PV) systems to extract the greatest available electrical power from solar panels. It works by adjusting the panel's operating voltage and current as environmental conditions change. MPPT is distinct from mechanical solar tracking, which physically rotates panels toward the sun. Instead, an MPPT controller changes how the electrical system draws energy from the panels.

This article explains why a solar panel has one best operating point, how a DC–DC converter moves the panel to that point, how two common tracking algorithms decide which way to move, and why partial shading can trap a tracker at the wrong point. One example is used throughout: a 300 W, 60-cell panel charging a 24 V battery. All numbers and curves come from a model of this panel.

## Solar Panel Electrical Characteristics

Photovoltaic cells convert sunlight into electricity, and are combined into modules, or solar panels, to provide useful voltage and power. A panel does not produce the same current at every voltage. Its behavior is described by a current–voltage characteristic, or I–V curve (blue in Figure 1). Two endpoints are particularly useful. The short-circuit current, Isc, occurs when the terminal voltage is approximately zero, and is 10.0 A for the example panel. The open-circuit voltage, Voc, occurs when no current flows, and is 40.0 V for the example panel.

Neither endpoint represents maximum power. Since $P = V \cdot I$, power is about zero at a short circuit and zero at an open circuit. Between these endpoints lies the operating point where the voltage–current product is greatest, called the maximum power point (MPP). Plotting power against voltage produces a P–V curve (orange in Figure 1). Under uniform sunlight, it has a single peak, and MPPT seeks the voltage at that peak.

![I–V and P–V curves of the example panel, showing Isc, Voc, the maximum power point at 32 V and 299 W, and the 24 V battery point at 239 W](https://github.com/user-attachments/assets/573d7e29-d3da-4725-919d-2a4dd09fe6a6)

*Figure 1. The example panel at standard test conditions. Its MPP is 32.0 V × 9.35 A ≈ 299 W. Wired straight to the battery, it is forced to 24 V and delivers 24 V × 9.95 A ≈ 239 W.*

That is about 25% more power from the same panel, just from choosing a better operating point.

## Effects of Sunlight and Temperature

Irradiance, the solar power incident on a surface per unit area (W/m²), strongly affects the current a panel can produce. In Figure 2(a), a cloud that cuts irradiance from 1,000 to 500 W/m² drops the example panel's maximum power from 299 W to 149 W.

Temperature also matters. For typical silicon cells, increasing temperature slightly increases current but reduces voltage more, so maximum power falls. Commercial crystalline-silicon modules typically lose about 0.45% of their power per °C [5]. Panels often run about 30 °C hotter than the surrounding air, so cell temperatures above 50 °C are common, costing roughly 12% of rated power [5]. At 55 °C, the example panel drops from 299 W to 264 W, and its MPP voltage shifts from 32.0 V to 28.2 V (Figure 2b).

<img width="1416" height="563" alt="P–V curves at 1000 and 500 W/m² (peaks 299 W and 149 W), and at 25 °C and 55 °C (peaks 299 W at 32.0 V and 264 W at 28.2 V)" src="https://github.com/user-attachments/assets/86b3bacb-cf26-4f1e-a0ca-6f7ba3426c39" />

*Figure 2. Clouds mainly scale power down, while heat shifts the peak to a lower voltage.*

Panel ratings use standard test conditions (STC) of 1,000 W/m² and 25 °C, but real conditions vary all day, so tracking must run continuously.

## How an MPPT Controller Works

An MPPT system combines electrical measurements, a tracking algorithm, and a controllable power converter (Figure 3). The controller calculates power from voltage and current, decides whether the panel voltage should go up or down, and the converter carries out that decision.

<img width="1076" height="480" alt="Block diagram: the solar panel feeds a buck DC–DC converter, which feeds a 24 V battery; the MPPT controller measures panel voltage and current and sets the converter's duty cycle" src="https://github.com/user-attachments/assets/8c5d1ff5-bc11-416a-9efd-cdc94edee2fc" />

*Figure 3. The controller closes a loop: measure the panel, decide, and adjust the converter's duty cycle.*

A DC–DC converter takes in DC power at one voltage and delivers it at another. It sits between the panel and the receiving system, such as a battery or an inverter. An inverter converts DC into the AC used by homes and the grid, and its DC bus is the internal DC connection, usually backed by a large capacitor, where power collects before conversion.

Inside the converter, a transistor switches on and off tens of thousands of times per second. The switching duty cycle, $D$, is the fraction of each cycle that the switch is on. In the example's buck (step-down) converter, the ideal output voltage is $V_\text{battery} = D \cdot V_\text{panel}$ [6]. Since the battery holds the output near 24 V, the duty cycle directly sets the panel voltage:

$$V_\text{panel} = \frac{V_\text{battery}}{D}$$

| Duty cycle $D$ | Panel voltage | Panel power |
|---|---|---|
| 0.70 | 34.3 V | ≈ 282 W |
| 0.75 | 32.0 V | ≈ 299 W (MPP) |
| 0.80 | 30.0 V | ≈ 292 W |

Raising $D$ lowers the panel voltage, and lowering $D$ raises it. To the panel, the converter acts like an adjustable load, since a resistance $R$ on the output appears as $R/D^2$ at the input [6]. Because energy is conserved, the converter trades voltage for current, so the panel's 32.0 V at 9.35 A reaches the battery as about 12.5 A at 24 V.

A common misconception is that MPPT "boosts" the power a panel makes. The converter cannot create energy. It only lets the panel operate where it naturally produces the most.

## Perturb and Observe

Perturb and observe, or P&O, is the most common MPPT algorithm, mainly because it is simple to implement [2]. It makes a small change to the operating voltage and compares the new power with the previous measurement. If power increases, it continues in the same direction. If power decreases, it reverses.

For example, at 31.5 V the panel delivers 31.5 V × 9.48 A = 298.6 W. The controller steps to 32.0 V and measures 32.0 V × 9.35 A = 299.1 W. Power increased, so it steps to 32.5 V and measures 32.5 V × 9.18 A = 298.4 W. Power decreased, so it reverses. It never stops at the peak, and keeps stepping back and forth across it.

The step size creates a tradeoff (Figure 4). Starting from 28 V, 0.5 V steps take 7 steps to come within 1 W of the peak, then average 298.8 W. Steps of 2 V get there in 2 steps but swing between 30 V and 34 V, averaging only 294.1 W. Many controllers use variable step sizes, making larger changes far from the peak and smaller ones near it [2].

<img width="1416" height="563" alt="P&O traces starting from 28 V: 0.5 V steps climb slowly and settle near 299 W, while 2 V steps oscillate between 30 V and 34 V" src="https://github.com/user-attachments/assets/e917d9d9-6dcc-4d8e-9be8-6d36f394375f" />

*Figure 4. Small steps track slowly but settle precisely, while large steps track quickly but waste power at the top.*

P&O also has a known failure mode. It assumes every change in power came from its own step, which breaks down when irradiance changes quickly [2], [3]. Suppose the panel is at its 299.1 W peak and steps to 32.5 V just as a cloud clears and irradiance rises 2%. It measures 304.1 W, an apparent 5.0 W gain, even though the step itself cost 0.7 W. P&O credits its step and keeps raising the voltage, moving further from the peak as long as the sun keeps brightening.

## Incremental Conductance

Incremental conductance (IncCond) identifies the maximum power point using the slope of the P–V curve, which is zero at the peak [3]. Starting with $P = VI$ and differentiating with respect to voltage gives:

$$\frac{dP}{dV} = I + V\frac{dI}{dV}$$

Since $V$ is positive, the controller can find the sign of $dP/dV$ by comparing $dI/dV$ with $-I/V$:

- If $dI/dV > -I/V$, the panel is left of the MPP, so the controller raises the voltage.
- If $dI/dV = -I/V$, the panel is at the MPP, so the controller holds.
- If $dI/dV < -I/V$, the panel is right of the MPP, so the controller lowers the voltage.

Here, $dI/dV$ is the incremental conductance, estimated from two successive measurements, and $I/V$ is the instantaneous conductance.

<img width="1047" height="581" alt="P–V curve shaded blue left of the MPP (raise voltage) and red right of it (lower voltage), with test points at 30 V and 35 V" src="https://github.com/user-attachments/assets/2bd68b7a-bc51-4211-a03a-6ce62a61a499" />

*Figure 5. One pair of measurements tells IncCond which side of the peak it is on.*

For example, at 30.0 V the panel produces 9.73 A, and measurements give $dI/dV \approx -0.13$ A/V while $-I/V = -0.32$ A/V. Since −0.13 is greater than −0.32, the panel is left of the peak and the controller raises the voltage. At 32.0 V, the two values are −0.296 and −0.292, equal within about 1%, so it holds.

IncCond also handles changing sunlight more carefully. If the voltage did not change but the current did, the change must have come from the environment, so the controller adjusts to the new conditions instead of crediting its own step [1], [3]. Compared with P&O, it knows which side of the peak it is on and can hold at the MPP, but it requires more calculations, and sensor noise means it still moves slightly around the peak in practice [1].

## Partial Shading and Multiple Power Peaks

Partial shading creates a more complicated tracking problem. A tree, chimney, or nearby structure may shade some cells while leaving others illuminated. Because cells are connected in series, a shaded cell can restrict current through its whole group, and if forced to carry more current it is driven to a reverse voltage and heats up.

Bypass diodes prevent this. A bypass diode is wired in parallel with a group of cells, and a typical 60-cell panel has three, one for every 20 cells. When its group cannot carry the panel's current, the diode turns on and provides an alternative path around it.

However, bypass diodes can produce multiple peaks in the P–V curve [7]. In Figure 6, one third of the example panel is shaded to 300 W/m². The highest peak, the global maximum power point, is 195 W at 20.8 V. A lower local maximum sits at 35.4 V and only gives 103 W.

<img width="995" height="593" alt="P–V curve with one third of the panel shaded: global peak of 195 W at 20.8 V and local peak of 103 W at 35.4 V, compared with the unshaded 299 W curve" src="https://github.com/user-attachments/assets/6e8ebba2-4da2-40ea-a2cc-1c52e086dde3" />

*Figure 6. With one third of the panel shaded, the higher peak sits at a much lower voltage.*

If the shadow falls while the tracker is at 32 V, both P&O and IncCond climb to the nearby local peak and settle at 103 W, about half of what is available. More advanced approaches add a wider search or shading detection to locate the global maximum. For example, Patel and Agarwal proposed an algorithm that finds the global peak about ten times faster than a conventional controller [4].

## Practical Importance

MPPT appears in solar battery chargers and photovoltaic inverters, including microinverters mounted on individual panels. Tracking performance must be considered alongside conversion efficiency. At an illustrative 97% converter efficiency, the example's 299 W becomes about 290 W at the battery, still 51 W more than wiring the panel directly.

## Conclusion

MPPT connects photovoltaic physics with feedback control. A panel has one best operating point under uniform light, 299 W at 32.0 V for the example panel compared with 239 W at 24 V, and a DC–DC converter reaches it by setting its duty cycle. P&O is simple but oscillates and can be fooled by changing sunlight, while IncCond uses the slope of the P–V curve to know which way to move. Under partial shading, both can settle on a local peak, so advanced trackers search for the global maximum.

## References

[1] T. Esram and P. L. Chapman, "Comparison of photovoltaic array maximum power point tracking techniques," *IEEE Transactions on Energy Conversion*, vol. 22, no. 2, pp. 439–449, Jun. 2007, doi: 10.1109/TEC.2006.874230.

[2] N. Femia, G. Petrone, G. Spagnuolo, and M. Vitelli, "Optimization of perturb and observe maximum power point tracking method," *IEEE Transactions on Power Electronics*, vol. 20, no. 4, pp. 963–973, Jul. 2005, doi: 10.1109/TPEL.2005.850975.

[3] K. H. Hussein, I. Muta, T. Hoshino, and M. Osakada, "Maximum photovoltaic power tracking: An algorithm for rapidly changing atmospheric conditions," *IEE Proceedings – Generation, Transmission and Distribution*, vol. 142, no. 1, pp. 59–64, Jan. 1995, doi: 10.1049/ip-gtd:19951577.

[4] H. Patel and V. Agarwal, "Maximum power point tracking scheme for PV systems operating under partially shaded conditions," *IEEE Transactions on Industrial Electronics*, vol. 55, no. 4, pp. 1689–1698, Apr. 2008, doi: 10.1109/TIE.2008.917118.

[5] J. Oh, B. Rammohan, A. Pavgi, S. Tatapudi, G. Tamizhmani, G. Kelly, and M. Bolen, "Reduction of PV module temperature using thermally conductive backsheets," accepted manuscript, 2018. [Online]. Available: https://www.osti.gov/servlets/purl/1617289

[6] R. W. Erickson and D. Maksimović, *Fundamentals of Power Electronics*, 3rd ed. Cham, Switzerland: Springer, 2020.

[7] H. Patel and V. Agarwal, "MATLAB-based modeling to study the effects of partial shading on PV array characteristics," *IEEE Transactions on Energy Conversion*, vol. 23, no. 1, pp. 302–310, Mar. 2008, doi: 10.1109/TEC.2007.914308.

*Figures 1–6 were generated by the author from a single-diode model of a 60-cell panel (three 20-cell bypass-diode groups) with Isc = 10.0 A and Voc = 40.0 V at STC.*
