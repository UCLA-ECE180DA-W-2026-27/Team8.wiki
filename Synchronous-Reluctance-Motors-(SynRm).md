<html><head></head><body><h1>Synchronous Reluctance Motors (SynRM): Can Motors Work Without Magnets?</h1>
<h2>Introduction</h2>
<p>Electric motors fall into a few families. Induction motors are the workhorse of industry, while most electric vehicles (EVs) use permanent magnet (PM) motors because they pack the most power into the smallest size [1]. The strongest magnets contain rare-earth elements (REEs) such as neodymium, which are expensive and depend on an unstable supply chain. A synchronous reluctance motor (SynRM) takes a different approach: its rotor has no magnets and no windings, only shaped steel. Even so, a SynRM spins at a precise speed and reaches efficiencies that compete with magnet motors.</p>
<p>This article explains where a SynRM's torque comes from, works through its torque equation, and compares it with other motors. It assumes circuits knowledge but no background in electric machines.</p>
<h2>Motor Basics</h2>
<p>Every rotating motor has two main parts, shown in Fig. 1:</p>
<ul>
<li><strong>Stator:</strong> the stationary outer ring. It is a steel core with copper coils (windings) in slots around its inner edge.</li>
<li><strong>Rotor:</strong> the part that spins, mounted on the shaft. A thin <strong>air gap</strong> separates it from the stator.</li>
</ul>
<p>Both cores are built from <strong>laminations</strong>: thin steel sheets, each coated with insulation and stacked together. In solid steel, the changing field would drive wasteful circulating "eddy" currents; the insulated sheets break up those loops.</p>
<p>The stator windings are fed <strong>three-phase</strong> current: three sine waves offset by 120°. Their combined effect is a magnetic field that rotates around the air gap at a speed set by the supply frequency. An induction motor's rotor lags slightly behind this field (called <em>slip</em>), while a <em>synchronous</em> motor's rotor turns at exactly its speed.</p>
<p>&lt;p align="center"&gt;&lt;img src="images/fig1-motor-cross-section.png" width="600" alt="Labeled cross-section of a four-pole SynRM"&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 1. Cross-section of a four-pole SynRM: stator with copper windings, air gap, and a steel rotor with air flux barriers. The d-axis (blue) and q-axis (red) are the rotor's easy and hard magnetic directions.&lt;/em&gt;&lt;/p&gt;</p>
<h2>What Is Reluctance?</h2>
<p>In a circuit, <strong>resistance</strong> describes how strongly a material opposes the flow of electric current. <strong>Reluctance</strong> is the magnetic equivalent: how strongly a path opposes magnetic flux. Current prefers low-resistance paths, and flux prefers low-reluctance paths:</p>
<p>$$\mathcal{R} = \frac{l}{\mu A}$$</p>
<p>where $l$ is the path length, $A$ its cross-sectional area, and $\mu$ the material's permeability (how easily it can be magnetized). Steel's permeability is thousands of times higher than air's, so flux strongly prefers steel. A low-reluctance path also gives a high inductance, since $L = N^2/\mathcal{R}$ for a coil of $N$ turns.</p>
<p>A piece of steel placed in a magnetic field feels a force that turns it until the flux path has the lowest reluctance. A simple example is an iron nail near a fridge magnet: the nail is not magnetized, yet it swings to line up with the magnet. A SynRM uses this same effect to produce continuous torque.</p>
<h2>How the Rotor Creates Torque</h2>
<p>A SynRM's stator is the same kind used in an induction motor (Fig. 1); the difference is in the rotor. The rotor laminations have curved slots cut into them, called <strong>flux barriers</strong> (Fig. 2). They give the rotor two distinct directions. Along the <strong>d-axis</strong> (direct axis), flux can travel through continuous steel, so the inductance $L_d$ is high. Along the <strong>q-axis</strong> (quadrature axis, 90 electrical degrees away), flux has to cross the air barriers, so $L_q$ is low.</p>
<p>&lt;p align="center"&gt;&lt;img width="450" alt="SynRM rotor lamination with flux barriers" src="https://github.com/user-attachments/assets/050e345a-72db-4db2-8c19-c001b15100fe" /&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 2. SynRM rotor cross-section. Steel flux guides carry flux along the d-axis, and air flux barriers block it along the q-axis.&lt;/em&gt;&lt;/p&gt;</p>
<p>The rotor tries to align its d-axis with the stator's field, just like the nail aligning with the magnet. As the field rotates, the rotor is pulled along at exactly the same speed, which is why the motor is called <em>synchronous</em>.</p>
<p>So the rotor does not need its own magnetic field. It only needs to be easier to magnetize in one direction than the other.</p>
<h2>The Torque Equation</h2>
<h3>The d-q reference frame</h3>
<p>The three stator currents are sine waves, which makes the math awkward. Engineers simplify it with the <strong>Park transform</strong>, which rewrites the three phase currents as two components measured in a coordinate frame attached to the rotor: $i_d$ along the d-axis and $i_q$ along the q-axis (Fig. 3).</p>
<p>Because this frame spins in step with the stator's field, the current vector stays still relative to it. In steady state, the three sine waves therefore appear as two constant, DC-like values that a controller can regulate like DC quantities.</p>
<p>&lt;p align="center"&gt;&lt;img src="images/fig3-dq-current-vector.png" width="450" alt="Current vector split into d and q components"&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 3. The stator current vector of magnitude $I_s$ at angle $\theta$ from the d-axis, split into $i_d$ and $i_q$.&lt;/em&gt;&lt;/p&gt;</p>
<h3>Torque</h3>
<p>With $p$ pole pairs, the torque is</p>
<p>$$T = \frac{3}{2}\, p\, (L_d - L_q)\, i_d\, i_q.$$</p>
<p>The $3/2$ factor comes from the transform convention. This article uses the common amplitude-invariant form of the Park transform, in which $i_d$ and $i_q$ have the same magnitude as the peak phase current [2]. Converting two-axis power back to three phases introduces the $3/2$; with the power-invariant convention, it does not appear.</p>
<p>All of the torque comes from the difference $L_d - L_q$, and current is needed on both axes. Writing $i_d = I_s\cos\theta$ and $i_q = I_s\sin\theta$ gives</p>
<p>$$T = \frac{3}{4}\, p\, (L_d - L_q)\, I_s^2 \sin 2\theta.$$</p>
<p>For a fixed current magnitude and ignoring saturation, torque per amp is highest at $\theta = 45^\circ$, when the current is split evenly between the axes (Fig. 4). <strong>Saturation</strong> is the point where steel cannot carry much more flux, so its inductance drops as current rises. In real motors $L_d$ saturates first, which pushes the best angle somewhat above 45°.</p>
<h3>Worked example</h3>
<p>Consider a four-pole SynRM ($p = 2$) of the size used to drive an industrial pump, with $L_d = 60$ mH and $L_q = 10$ mH. The drive supplies $I_s = 20$ A (peak) at $\theta = 45^\circ$:</p>
<ol>
<li>Split the current: $i_d = i_q = 20\cos 45^\circ \approx 14.14$ A.</li>
<li>Apply the torque equation: $T = \tfrac{3}{2}(2)(0.060 - 0.010)(14.14)(14.14) = 3 \times 0.05 \times 200 = 30$ N·m.</li>
<li>Find the output power at 1500 rpm ($\omega = 157.1$ rad/s, which needs a 50 Hz supply for this four-pole motor): $P = T\omega \approx 4.7$ kW.</li>
</ol>
<p>Two quick checks show what the equation means. If the same current is applied at $\theta = 30^\circ$, then $i_d = 17.3$ A, $i_q = 10$ A, and torque falls to about 26 N·m, so angle control matters. If the rotor were a plain steel cylinder ($L_d = L_q$), the torque would be zero at any current.</p>
<p>&lt;p align="center"&gt;&lt;img src="images/fig4-torque-vs-current-angle.png" width="650" alt="Torque versus current angle for three current levels"&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 4. Ideal torque versus current angle for the example motor. Torque peaks at 45° and scales with the square of current.&lt;/em&gt;&lt;/p&gt;</p>
<h3>Saliency ratio and power factor</h3>
<p>Designers summarize the rotor with the saliency ratio, $\xi = L_d / L_q$. Staton, Miller, and Wood call this ratio "by far the most important parameter for achieving high power factor" [3].</p>
<p><strong>Power factor</strong> is the fraction of the current drawn from the supply that does useful work. Below 1, extra current flows back and forth to magnetize the motor, and the inverter and wiring must still carry it. Under ideal assumptions, a SynRM's best power factor is</p>
<p>$$PF_{max} = \frac{\xi - 1}{\xi + 1}.$$</p>
<p>The example motor ($\xi = 6$) reaches at most 0.71, and a ratio of 10 gives about 0.82. Adding more layers of flux barriers raises $\xi$.</p>
<h2>Why SynRMs Need an Inverter</h2>
<p>A SynRM can't simply be plugged into a wall outlet. At standstill, a 60 Hz field rotates far too fast for the rotor to lock onto. Instead, a variable-frequency drive (an inverter that synthesizes three-phase AC at any frequency from a DC supply) ramps the frequency up from zero.</p>
<p>The drive uses <strong>field-oriented control (FOC)</strong>. It measures the phase currents, uses the rotor angle to convert them into $i_d$ and $i_q$, and adjusts the voltages to hold the current vector at the chosen angle (Fig. 5). The rotor angle comes from an encoder or is estimated from the motor's voltages and currents. This dependence on control is why SynRMs took so long to become practical; one overview notes that the principle is old but could only be fully used due to "the recent rise of sophisticated control systems" [4].</p>
<p>&lt;p align="center"&gt;&lt;img width="750" alt="SynRM drive block diagram" src="https://github.com/user-attachments/assets/c1365b20-92a1-470a-9fae-e2a6c422867d" /&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 5. Drive block diagram: DC bus → three-phase inverter → SynRM, with current and position feedback into the field-oriented controller.&lt;/em&gt;&lt;/p&gt;</p>
<h2>Benefits</h2>
<p>SynRMs need no rare-earth materials, which lowers cost and supply chain risk, and with no rotor current there are no rotor copper losses. KEB Automation lists "No fundamental rotor losses (I2R), no rotor slip" as the key advantage [5].</p>
<p>Efficiency is rated using the IEC's "IE" classes, which run from IE1 (standard) to IE5 (ultra-premium), with each step cutting losses by roughly 20%. ABB reports that its SynRMs meet IE5, with "energy losses that are up to 50% lower than those of IE2 induction machines" [6], while fitting the same frame sizes as induction motors.</p>
<h2>Challenges and Limitations</h2>
<p>Without a magnet providing flux, all of the magnetizing current comes from the stator. This lowers the power factor, so the inverter must handle more current than it would for a magnet motor of the same power.</p>
<p>The flux barriers also cause <strong>torque ripple</strong>: small periodic dips and peaks in torque as each barrier passes the stator slots, felt as vibration and noise. Engineers reduce it by skewing the rotor (twisting the lamination stack slightly along its length) or tuning the barrier shapes.</p>
<p>Finally, thin steel "bridges" at the rotor's edge hold the lamination together across the barriers. They leak some q-axis flux, which lowers saliency, but making them thinner weakens the rotor at high speed.</p>
<h2>Comparison with Other Motor Types</h2>
<p>&lt;p align="center"&gt;&lt;em&gt;Table 1. Qualitative comparison of common AC motor types.&lt;/em&gt;&lt;/p&gt;</p>

Property | Induction motor | PM synchronous motor | SynRM
-- | -- | -- | --
Rotor construction | Steel with copper or aluminum bars | Steel with embedded magnets | Shaped steel only
Rare-earth materials | None | Usually (neodymium) | None
Rotor losses | Yes, from induced bar currents | Very low | Very low
Rotor speed | Slightly below field speed (slip) | Synchronous | Synchronous
Power factor | Moderate | High | Lower (raised by ferrite assist)
Runs directly off the grid | Yes | Generally no | No, needs a drive
Typical uses | General industry | EVs, robotics, servos | Variable-speed pumps, fans, compressors


<h2>Current Use Cases</h2>
<p>SynRMs are common in industrial pumps, fans, compressors, and conveyors, where variable-speed drives are already used. A popular variation is the PM-assisted SynRM, which places cheap ferrite magnets in the flux barriers to raise power factor. Ferrite has a magnetic force "only one-third or less of those using rare-earths" [7], but reluctance torque does most of the work.</p>
<p>On October 27, 2025, Astemo announced a rare-earth-free EV drive system built on this idea [8]. Its 180 kW main drive is a ferrite-assisted SynRM whose active length is about 30% greater than that of a 180 kW neodymium PM motor [1]. A magnet-free SynRM serves as the auxiliary drive, and Astemo targets production around 2030 [1], [8].</p>
<h2>Conclusion</h2>
<p>A SynRM shows that an efficient motor doesn't need magnets. By giving the rotor an easy and a hard direction for flux, it turns a difference in inductance into torque, $T \propto (L_d - L_q)\, i_d\, i_q$. Its performance depends on a high saliency ratio and on a controller that holds the current at the right angle. As rare-earth supply grows less certain, it is becoming a practical choice for industry and transportation.</p>
<h2>Sources</h2>
<ol>
<li>Electrive, "Astemo plans synchronous reluctance motor for 2030," Jan. 12, 2026. https://www.electrive.com/2026/01/12/astemo-plans-synchronous-reluctance-motor-for-2030</li>
<li>P. C. Krause, O. Wasynczuk, S. D. Sudhoff, and S. Pekarek, <em>Analysis of Electric Machinery and Drive Systems</em>, 3rd ed. Hoboken, NJ, USA: Wiley-IEEE Press, 2013.</li>
<li>D. A. Staton, T. J. E. Miller, and S. E. Wood, "Maximising the saliency ratio of the synchronous reluctance motor," <em>IEE Proceedings B – Electric Power Applications</em>, vol. 140, no. 4, pp. 249–259, 1993. https://manuscript.isc.ac/Inventory/49/920152.htm</li>
<li>E-Paddock, "The reluctance motor (SynRM and PMSynRM)." https://www.epaddock.it/en/synrm-reluctance-electric-motor/</li>
<li>KEB Automation, "Synchronous Reluctance Motors – VR Series." https://www.keb-automation.com/en-cz/products/motors-gears/motors/synchronous-reluctance-motors</li>
<li>Drives &amp; Controls, "IE5 synchronous reluctance motors can halve losses." https://drivesncontrols.com/news/fullstory.php/aid/6336/.html</li>
<li>Drives &amp; Controls, "Rare-earth-free reluctance motors for EVs could be world's first," Sep. 2026. https://drivesncontrols.com/rare-earth-free-synchronous-reluctance-ev-motors-could-be-worlds-first/</li>
<li>Astemo, Ltd., "Astemo develops new rare-earth-free motor that reduces resource risks," press release, Oct. 27, 2025. https://www.astemo.com/en/news/20251027-01/</li>
</ol></body></html>