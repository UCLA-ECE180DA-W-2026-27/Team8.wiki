# Synchronous Reluctance Motors (SynRM): Can Motors Work Without Magnets?

## Introduction

Induction motors are the most common motors in industry, while most electric vehicles (EVs) use permanent magnet (PM) motors [1]. The strongest magnets are made with rare-earth elements (REEs) such as neodymium, which are expensive and come from an unstable supply chain. A synchronous reluctance motor (SynRM) avoids this problem. Its rotor has no magnets and no wires, only shaped steel. Even so, it can reach efficiencies close to magnet motors.

This article explains how a SynRM makes torque, works through its torque equation, and compares it with other motors. It assumes basic circuits knowledge but no background in motors.

## Motor Basics

Every rotating motor has two main parts, shown in Fig. 1:

- **Stator:** the outer ring that stays still. It is a steel core with copper coils (windings) placed in slots around its inner edge.
- **Rotor:** the inner part that spins and turns the shaft. A thin **air gap** separates it from the stator.

Both parts are made from **laminations**: thin, insulated steel sheets stacked together to reduce wasted energy.

The stator coils carry **three-phase** current: three sine waves shifted 120° apart. Together they create a magnetic field that rotates around the air gap. In an induction motor the rotor turns slightly slower than this field. In a *synchronous* motor the rotor turns at exactly the same speed as the field.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bb9346b4-0bd6-4465-9a7a-36a3f70174d4" width="600" alt="Labeled cross-section of a SynRM">
  <br>
  <em>Fig. 1. Cross-section of a SynRM: the stator with copper windings, the air gap, and a steel rotor with air flux barriers. The d-axis (blue) and q-axis (red) are the rotor's easy and hard magnetic directions.</em>
</p>

## What Is Reluctance?

In a circuit, **resistance** describes how much a material resists electric current. **Reluctance** is the magnetic version: how much a path resists magnetic flux. Current follows the path of lowest resistance, and flux follows the path of lowest reluctance:

$$\mathcal{R} = \frac{l}{\mu A}$$

Here $l$ is the length of the path, $A$ is its cross-sectional area, and $\mu$ is the permeability, which describes how easily a material can be magnetized. Steel's permeability is thousands of times higher than air's, so flux much prefers to travel through steel. A path with low reluctance also has high inductance ($L$).

A piece of steel in a magnetic field turns until flux can pass through it as easily as possible. For example, an iron nail near a fridge magnet is not a magnet itself, but it still swings to line up with the magnet. A SynRM uses this same effect to make torque.

## How the Rotor Makes Torque

A SynRM uses the same kind of stator as an induction motor (Fig. 1). The difference is the rotor. Its laminations have curved slots, called **flux barriers** (the curved gaps in the rotor in Fig. 1), that give it two directions:

- **d-axis:** flux can travel through solid steel, so it passes easily. The inductance in this direction, $L_d$, is high.
- **q-axis:** flux has to cross the air in the barriers, so it passes poorly. The inductance in this direction, $L_q$, is low.

Like the nail, the rotor turns to line up its d-axis with the stator's field. As the field rotates, it pulls the rotor along at exactly the same speed. This is why the motor is called *synchronous*. The rotor does not need a magnetic field of its own. It only needs to be easier to magnetize in one direction than in the other.

## The Torque Equation

### The d-q frame

The three stator currents are sine waves, which makes the math hard to work with. Engineers simplify it by describing the current as a single arrow (a vector) and splitting that arrow into two parts measured along the rotor's axes: $i_d$ along the d-axis and $i_q$ along the q-axis (Fig. 2). This change of view is called the Park transform.

Because these axes spin with the rotor, the current arrow does not move relative to them. So, at a steady speed, $i_d$ and $i_q$ stay constant like DC currents, which makes the motor much easier to analyze and control.

<p align="center">
  <img src="https://github.com/user-attachments/assets/133b775f-be27-44f4-8d4c-a488f9e1e0eb" width="500" alt="Current vector split into d and q parts">
  <br>
  <em>Fig. 2. The stator current, of size I<sub>s</sub> at angle θ from the d-axis, split into i<sub>d</sub> and i<sub>q</sub>.</em>
</p>

### Torque

For a motor with $p$ pole pairs, the torque is

$$T = \frac{3}{2}\, p\, (L_d - L_q)\, i_d\, i_q.$$

The $3/2$ comes from the way the Park transform is usually scaled. In this common version, $i_d$ and $i_q$ have the same size as the peak current in each phase, and the $3/2$ adds back the contribution of all three phases [2].

All of the torque comes from the difference between $L_d$ and $L_q$, and current is needed on both axes. For a fixed total current, the torque is largest when the current is split evenly, at $\theta = 45^\circ$ (Fig. 3). Real motors push this angle slightly higher because of **saturation**, the point where steel cannot carry much more flux and its inductance starts to drop.

### Worked example

Consider a four-pole SynRM ($p = 2$) of the size used to drive an industrial pump, with $L_d = 60$ mH and $L_q = 10$ mH. The controller supplies a peak current of 20 A at $\theta = 45^\circ$.

1. Split the current: $i_d = i_q = 20 \cos 45^\circ \approx 14.1$ A.
2. Find the torque: $T = \tfrac{3}{2}(2)(0.060 - 0.010)(14.1)(14.1) \approx 30$ N·m.
3. Find the power at 1500 rpm (157 rad/s): $P = T\omega \approx 4.7$ kW.

At 30° instead of 45°, the same current gives only about 26 N·m. If the rotor were a plain steel cylinder ($L_d = L_q$), it would give no torque at all.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1320cd37-36d8-42a3-b796-483b525e54c4" width="650" alt="Torque versus current angle">
  <br>
  <em>Fig. 3. Torque versus current angle for the example motor (ignoring saturation). Torque peaks at 45° and grows with the square of the current.</em>
</p>

### Saliency ratio and power factor

Designers describe a rotor by its saliency ratio, $\xi = L_d / L_q$. Staton, Miller, and Wood call this ratio "by far the most important parameter for achieving high power factor" [3]. **Power factor** is the share of the supplied current that does useful work. A lower power factor means the drive and wiring must carry extra current. In the ideal case, the best power factor is

$$PF_{max} = \frac{\xi - 1}{\xi + 1}.$$

The example motor ($\xi = 6$) reaches at most 0.71, while a ratio of 10 gives about 0.82. More layers of flux barriers raise $\xi$.

## Why SynRMs Need an Inverter

A SynRM cannot be plugged straight into a wall outlet, because a 60 Hz field turns far too fast for a stopped rotor to catch. Instead, an inverter (a circuit that makes three-phase AC at any frequency) starts at a low frequency and slowly raises it.

The inverter uses **field-oriented control (FOC)**. It measures the motor currents, uses the rotor's position to find $i_d$ and $i_q$, and adjusts the voltages to keep the current at the chosen angle (Fig. 4). The rotor position comes from a sensor or is estimated from the motor's signals. This need for control is why SynRMs took so long to become practical; one overview notes that the idea is old but could only be fully used after "the recent rise of sophisticated control systems" [4].

<p align="center">
  <img src="https://github.com/user-attachments/assets/e60bdcd3-b606-495a-9f51-aba88ae5b0c4" width="700" alt="SynRM drive block diagram">
  <br>
  <em>Fig. 4. Drive block diagram: DC supply → three-phase inverter → SynRM, with current and position feedback to the field-oriented controller.</em>
</p>

## Benefits

SynRMs need no rare-earth materials, which lowers cost and supply chain risk. With no current in the rotor, they also avoid rotor copper losses. KEB Automation lists "No fundamental rotor losses (I2R), no rotor slip" as the main advantage [5].

Motor efficiency is rated with the IEC's "IE" classes, from IE1 (standard) to IE5 (ultra-premium). ABB reports that its SynRMs meet IE5, with "energy losses that are up to 50% lower than those of IE2 induction machines" [6].

## Challenges and Limitations

- **Lower power factor:** with no magnet, the stator must supply all of the magnetizing current. The inverter must therefore handle more current than it would for a magnet motor of the same power.
- **Torque ripple:** the torque rises and falls slightly as the flux barriers pass the stator slots, which causes vibration and noise. Twisting the rotor stack slightly or reshaping the barriers reduces it.
- **Weak bridges:** thin steel bridges hold the rotor together across the barriers. They leak some flux, but making them thinner weakens the rotor at high speed.

## Comparison with Other Motor Types

*Table 1. Comparison of common AC motor types.*

| Property | Induction motor | PM motor | SynRM |
|---|---|---|---|
| Rotor | Steel with metal bars | Steel with magnets | Shaped steel only |
| Rare earths | None | Usually | None |
| Rotor losses | Yes | Very low | Very low |
| Rotor speed | Slightly behind the field | Matches the field | Matches the field |
| Power factor | Medium | High | Lower |
| Runs straight off the grid | Yes | Usually no | No |
| Typical uses | General industry | EVs, robots | Pumps, fans, compressors |

## Current Use Cases

SynRMs are common in pumps, fans, and compressors. A popular variation, the PM-assisted SynRM, adds cheap ferrite magnets inside the flux barriers to raise power factor. On October 27, 2025, Astemo announced a rare-earth-free EV drive based on this design [7]. Its 180 kW main motor uses ferrite magnets, and its active length is about 30% greater than that of a 180 kW neodymium motor [1].

## Conclusion

A SynRM shows that an efficient motor does not need magnets. By giving the rotor an easy and a hard direction for flux, it turns a difference in inductance into torque. As rare-earth supply becomes less certain, SynRMs are becoming a practical choice for industry and transportation.

## Sources

1. Electrive, "Astemo plans synchronous reluctance motor for 2030," Jan. 12, 2026. https://www.electrive.com/2026/01/12/astemo-plans-synchronous-reluctance-motor-for-2030
2. P. C. Krause, O. Wasynczuk, S. D. Sudhoff, and S. Pekarek, *Analysis of Electric Machinery and Drive Systems*, 3rd ed. Hoboken, NJ, USA: Wiley-IEEE Press, 2013.
3. D. A. Staton, T. J. E. Miller, and S. E. Wood, "Maximising the saliency ratio of the synchronous reluctance motor," *IEE Proceedings B – Electric Power Applications*, vol. 140, no. 4, pp. 249–259, 1993. https://manuscript.isc.ac/Inventory/49/920152.htm
4. E-Paddock, "The reluctance motor (SynRM and PMSynRM)." https://www.epaddock.it/en/synrm-reluctance-electric-motor/
5. KEB Automation, "Synchronous Reluctance Motors – VR Series." https://www.keb-automation.com/en-cz/products/motors-gears/motors/synchronous-reluctance-motors
6. Drives & Controls, "IE5 synchronous reluctance motors can halve losses." https://drivesncontrols.com/news/fullstory.php/aid/6336/.html
7. Astemo, Ltd., "Astemo develops new rare-earth-free motor that reduces resource risks," press release, Oct. 27, 2025. https://www.astemo.com/en/news/20251027-01/
