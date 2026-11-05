# Synchronous Reluctance Motors (SynRM): Can Motors Work Without Magnets?

## Introduction

Most electric motors, like the ones in Electric Vehicles, use permanent magnets in the rotor. Those magnets usually contain rare-earth elements (REEs) like neodymium, which are expensive and suffer from supply chain instability. A synchronous reluctance motor (SynRM) takes a different approach, by using a rotor with no magnets and no windings. It contains only shaped steel. Even so, a SynRM can spin at a precise speed and reach efficiencies that compete with magnet motors.

## What Is Reluctance?

Reluctance is the magnetic analog to resistance. Current prefers paths with low resistance, and magnetic flux prefers paths with low reluctance:

$$\mathcal{R} = \frac{l}{\mu A}$$

Steel has a permeability thousands of times higher than air, so flux strongly prefers to travel through steel. A low-reluctance path also gives a high inductance, since the two are inversely proportional: $L = N^2/\mathcal{R}$. If you place a piece of steel in a magnetic field, it feels a force that lines it up so the flux path has the lowest reluctance. A SynRM uses this effect to generate torque.

> **[DIAGRAM 1: Cross-section of a SynRM rotor showing the steel flux guides and air flux barriers]**

<img width="415" height="397" alt="image" src="https://github.com/user-attachments/assets/050e345a-72db-4db2-8c19-c001b15100fe" />


## How the Rotor Creates Torque

The stator of a SynRM looks like the stator of a regular motor. Its three-phase windings produce a magnetic field that rotates around the air gap.

The rotor is built from stacked steel laminations with slots cut out of them, called flux barriers. This gives the rotor two directions. Along the **d-axis**, flux travels through steel easily, so the inductance $L_d$ is high. Along the **q-axis**, flux has to cross the air barriers, so $L_q$ is low.

The rotor tries to line its d-axis up with the stator field. As the field rotates, the rotor gets pulled along at exactly the same speed, which is why the motor is called *synchronous*.

The phrase "No magnets means no torque" is not necessarily true. The rotor doesn't need its own field. It only needs to be easier to magnetize in one direction than the other.

## The Torque Equation

In the rotating d-q reference frame, the stator currents become two DC-like currents, $i_d$ and $i_q$. With $p$ pole pairs, the torque is

$$T = \frac{3}{2}\, p\, (L_d - L_q)\, i_d\, i_q.$$

All of the torque comes from the difference between $L_d$ and $L_q$, and we need current on both axes. For a fixed current magnitude, ignoring saturation, torque per amp is highest when the current is split evenly between them.

Designers describe the rotor with the saliency ratio, $\xi = L_d / L_q$. Staton, Miller, and Wood call this ratio "by far the most important parameter for achieving high power factor" [1]. Under ideal assumptions, the best power factor is

$$PF_{max} = \frac{\xi - 1}{\xi + 1},$$

so a saliency ratio of 10 gives about 0.82. More layers of flux barriers raise $\xi$.

## Why SynRMs Need an Inverter

A SynRM can't simply be plugged into a simple wall outlet. At standstill, a 60 Hz field rotates far too fast for the rotor to lock onto. Instead, a variable-frequency drive ramps the frequency up from zero and uses field-oriented control (FoC) to keep the current vector at the right angle to the rotor. This requires rotor position from an encoder or an estimate. That dependence on control is why SynRMs took so long to become practical. One overview notes that the principle is old but could only be fully used due to "the recent rise of sophisticated control systems" [2].

> **[DIAGRAM 3: Block diagram of the drive: DC bus → three-phase inverter → SynRM, with current and position feedback into the field-oriented controller.]**

<img width="3000" height="1440" alt="image" src="https://github.com/user-attachments/assets/c1365b20-92a1-470a-9fae-e2a6c422867d" />


## Benefits

The main benefit of SynRMs is that they need no rare-earth materials, which lowers cost and supply chain risk. With no current in the rotor, there are also no rotor copper losses. KEB Automation lists "No fundamental rotor losses (I2R), no rotor slip" as the key advantage [3]. ABB reports its SynRMs meet the IE5 efficiency class, with "energy losses that are up to 50% lower than those of IE2 induction machines" [4], while fitting the same frame sizes as induction motors and requiring no REEs.

## Challenges and Limitations

Without a magnet providing flux, all of the magnetizing current comes from the stator. This lowers the power factor, so the inverter must handle more current than it would for a magnet motor of the same power. The flux barriers also cause something called torque ripple, which engineers reduce by skewing the rotor or tuning the barrier shapes. Finally, the thin steel bridges holding the rotor together leak some q-axis flux, but making them thinner weakens the rotor at high speed.

## Current Use Cases

SynRMs are common in industrial pumps, fans, compressors, and conveyors, where variable-speed drives are already used. A popular variation is the PM-assisted SynRM, which places cheap ferrite magnets in the flux barriers to raise power factor. Ferrite has a magnetic force "only one-third or less of those using rare-earths" [5], but the reluctance torque does most of the work. In 2026, Astemo announced a 180 kW ferrite-assisted SynRM for EVs, only about 30% larger than a rare-earth motor [5].

## Conclusion

A synchronous reluctance motor proves that you don't need magnets to build an efficient motor. By giving the rotor an easy and a hard direction for flux, it turns a difference in inductance into rotational force. Its performance depends on the saliency ratio and on a controller that can keep the current vector at the right angle. As rare-earth supply becomes less certain, it is becoming a practical choice for industry and transportation.

## Sources

1. D. A. Staton, T. J. E. Miller, and S. E. Wood, "Maximising the saliency ratio of the synchronous reluctance motor," *IEE Proceedings B – Electric Power Applications*, vol. 140, no. 4, pp. 249–259, 1993. https://manuscript.isc.ac/Inventory/49/920152.htm
2. E-Paddock, "The reluctance motor (SynRM and PMSynRM)." https://www.epaddock.it/en/synrm-reluctance-electric-motor/
3. KEB Automation, "Synchronous Reluctance Motors – VR Series." https://www.keb-automation.com/en-cz/products/motors-gears/motors/synchronous-reluctance-motors
4. Drives & Controls, "IE5 synchronous reluctance motors can halve losses." https://drivesncontrols.com/news/fullstory.php/aid/6336/.html
5. Drives & Controls, "Rare-earth-free reluctance motors for EVs could be world's first," Sep. 2026. https://drivesncontrols.com/rare-earth-free-synchronous-reluctance-ev-motors-could-be-worlds-first/