<html><head></head><body><h1>Synchronous Reluctance Motors (SynRM): Can Motors Work Without Magnets?</h1>
<h2>Introduction</h2>
<p>Induction motors are the most common motors in industry, while most electric vehicles (EVs) use permanent magnet (PM) motors [1]. The strongest magnets are made with rare-earth elements (REEs) such as neodymium, which are expensive and come from an unstable supply chain. A synchronous reluctance motor (SynRM) avoids this problem. Its rotor has no magnets and no wires, only shaped steel. Even so, it can reach efficiencies close to magnet motors.</p>
<p>This article explains how a SynRM makes torque, works through its torque equation, and compares it with other motors. It assumes basic circuits knowledge but no background in motors.</p>
<h2>Motor Basics</h2>
<p>Every rotating motor has two main parts, shown in Fig. 1:</p>
<ul>
<li><strong>Stator:</strong> the outer ring that stays still. It is a steel core with copper coils (windings) placed in slots around its inner edge.</li>
<li><strong>Rotor:</strong> the inner part that spins and turns the shaft. A thin <strong>air gap</strong> separates it from the stator.</li>
</ul>
<p>Both parts are made from <strong>laminations</strong>: thin, insulated steel sheets stacked together to reduce wasted energy.</p>
<p>The stator coils carry <strong>three-phase</strong> current: three sine waves shifted 120° apart. Together they create a magnetic field that rotates around the air gap. In an induction motor the rotor turns slightly slower than this field. In a <em>synchronous</em> motor the rotor turns at exactly the same speed as the field.</p>

<img width="1236" height="923" alt="fig1-motor-cross-section" src="https://github.com/user-attachments/assets/42f16a7b-f645-4ec6-9a6c-afbe91b3cdee" />

<p>&lt;p align="center"&gt;&lt;img src="images/fig1-motor-cross-section.png" width="600" alt="Labeled cross-section of a four-pole SynRM"&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 1. Cross-section of a SynRM: the stator with copper windings, the air gap, and a steel rotor with air flux barriers. The d-axis (blue) and q-axis (red) are the rotor's easy and hard magnetic directions.&lt;/em&gt;&lt;/p&gt;</p>
<h2>What Is Reluctance?</h2>
<p>In a circuit, <strong>resistance</strong> describes how much a material resists electric current. <strong>Reluctance</strong> is the magnetic version: how much a path resists magnetic flux. Current follows the path of lowest resistance, and flux follows the path of lowest reluctance:</p>
<p>$$\mathcal{R} = \frac{l}{\mu A}$$</p>
<p>Here $l$ is the length of the path, $A$ is its cross-sectional area, and $\mu$ is the permeability, which describes how easily a material can be magnetized. Steel's permeability is thousands of times higher than air's, so flux much prefers to travel through steel. A path with low reluctance also has high inductance ($L$).</p>
<p>A piece of steel in a magnetic field turns until flux can pass through it as easily as possible. For example, an iron nail near a fridge magnet is not a magnet itself, but it still swings to line up with the magnet. A SynRM uses this same effect to make torque.</p>
<h2>How the Rotor Makes Torque</h2>
<p>A SynRM uses the same kind of stator as an induction motor (Fig. 1). The difference is the rotor. Its laminations have curved slots, called <strong>flux barriers</strong> (Fig. 2), that give it two directions:</p>
<ul>
<li><strong>d-axis:</strong> flux can travel through solid steel, so it passes easily. The inductance in this direction, $L_d$, is high.</li>
<li><strong>q-axis:</strong> flux has to cross the air in the barriers, so it passes poorly. The inductance in this direction, $L_q$, is low.</li>
</ul>
<p>&lt;p align="center"&gt;&lt;img width="450" alt="SynRM rotor lamination with flux barriers" src="https://github.com/user-attachments/assets/050e345a-72db-4db2-8c19-c001b15100fe" /&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 2. SynRM rotor cross-section. Steel paths carry flux along the d-axis, and air flux barriers block it along the q-axis.&lt;/em&gt;&lt;/p&gt;</p>
<p>Like the nail, the rotor turns to line up its d-axis with the stator's field. As the field rotates, it pulls the rotor along at exactly the same speed. This is why the motor is called <em>synchronous</em>. The rotor does not need a magnetic field of its own. It only needs to be easier to magnetize in one direction than in the other.</p>
<h2>The Torque Equation</h2>
<h3>The d-q frame</h3>
<p>The three stator currents are sine waves, which makes the math hard to work with. Engineers simplify it by describing the current as a single arrow (a vector) and splitting that arrow into two parts measured along the rotor's axes: $i_d$ along the d-axis and $i_q$ along the q-axis (Fig. 3). This change of view is called the Park transform.</p>
<p>Because these axes spin with the rotor, the current arrow does not move relative to them. So, at a steady speed, $i_d$ and $i_q$ stay constant like DC currents, which makes the motor much easier to analyze and control.</p>
<p>&lt;p align="center"&gt;&lt;img src="images/fig3-dq-current-vector.png" width="450" alt="Current vector split into d and q components"&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 3. The stator current, of size $I_s$ at angle $\theta$ from the d-axis, split into $i_d$ and $i_q$.&lt;/em&gt;&lt;/p&gt;</p>
<h3>Torque</h3>
<p>For a motor with $p$ pole pairs, the torque is</p>
<p>$$T = \frac{3}{2}\, p\, (L_d - L_q)\, i_d\, i_q.$$</p>
<p>The $3/2$ comes from the way the Park transform is usually scaled. In this common version, $i_d$ and $i_q$ have the same size as the peak current in each phase, and the $3/2$ adds back the contribution of all three phases [2].</p>
<p>All of the torque comes from the difference between $L_d$ and $L_q$, and current is needed on both axes. For a fixed total current, the torque is largest when the current is split evenly, at $\theta = 45^\circ$ (Fig. 4). Real motors push this angle slightly higher because of <strong>saturation</strong>, the point where steel cannot carry much more flux and its inductance starts to drop.</p>
<h3>Worked example</h3>
<p>Consider a four-pole SynRM ($p = 2$) of the size used to drive an industrial pump, with $L_d = 60$ mH and $L_q = 10$ mH. The controller supplies a peak current of 20 A at $\theta = 45^\circ$.</p>
<ol>
<li>Split the current: $i_d = i_q = 20 \cos 45^\circ \approx 14.1$ A.</li>
<li>Find the torque: $T = \tfrac{3}{2}(2)(0.060 - 0.010)(14.1)(14.1) \approx 30$ N·m.</li>
<li>Find the power at 1500 rpm (157 rad/s): $P = T\omega \approx 4.7$ kW.</li>
</ol>
<p>At 30° instead of 45°, the same current gives only about 26 N·m. If the rotor were a plain steel cylinder ($L_d = L_q$), it would give no torque at all.</p>
<p>&lt;p align="center"&gt;&lt;img src="images/fig4-torque-vs-current-angle.png" width="650" alt="Torque versus current angle for three current levels"&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 4. Torque versus current angle for the example motor (ignoring saturation). Torque peaks at 45° and grows with the square of the current.&lt;/em&gt;&lt;/p&gt;</p>
<h3>Saliency ratio and power factor</h3>
<p>Designers describe a rotor by its saliency ratio, $\xi = L_d / L_q$. Staton, Miller, and Wood call this ratio "by far the most important parameter for achieving high power factor" [3]. <strong>Power factor</strong> is the share of the supplied current that does useful work. A lower power factor means the drive and wiring must carry extra current. In the ideal case, the best power factor is</p>
<p>$$PF_{max} = \frac{\xi - 1}{\xi + 1}.$$</p>
<p>The example motor ($\xi = 6$) reaches at most 0.71, while a ratio of 10 gives about 0.82. More layers of flux barriers raise $\xi$.</p>
<h2>Why SynRMs Need an Inverter</h2>
<p>A SynRM cannot be plugged straight into a wall outlet, because a 60 Hz field turns far too fast for a stopped rotor to catch. Instead, an inverter (a circuit that makes three-phase AC at any frequency) starts at a low frequency and slowly raises it.</p>
<p>The inverter uses <strong>field-oriented control (FOC)</strong>. It measures the motor currents, uses the rotor's position to find $i_d$ and $i_q$, and adjusts the voltages to keep the current at the chosen angle (Fig. 5). The rotor position comes from a sensor or is estimated from the motor's signals. This need for control is why SynRMs took so long to become practical; one overview notes that the idea is old but could only be fully used after "the recent rise of sophisticated control systems" [4].</p>
<p>&lt;p align="center"&gt;&lt;img width="750" alt="SynRM drive block diagram" src="https://github.com/user-attachments/assets/c1365b20-92a1-470a-9fae-e2a6c422867d" /&gt;&lt;/p&gt;
&lt;p align="center"&gt;&lt;em&gt;Fig. 5. Drive block diagram: DC supply → three-phase inverter → SynRM, with current and position feedback to the field-oriented controller.&lt;/em&gt;&lt;/p&gt;</p>
<h2>Benefits</h2>
<p>SynRMs need no rare-earth materials, which lowers cost and supply chain risk. With no current in the rotor, they also avoid rotor copper losses. KEB Automation lists "No fundamental rotor losses (I2R), no rotor slip" as the main advantage [5].</p>
<p>Motor efficiency is rated with the IEC's "IE" classes, from IE1 (standard) to IE5 (ultra-premium). ABB reports that its SynRMs meet IE5, with "energy losses that are up to 50% lower than those of IE2 induction machines" [6],.</p>
<h2>Challenges and Limitations</h2>
<ul>
<li><strong>Lower power factor:</strong> with no magnet, the stator must supply all of the magnetizing current. The inverter must therefore handle more current than it would for a magnet motor of the same power.</li>
<li><strong>Torque ripple:</strong> the torque rises and falls slightly as the flux barriers pass the stator slots, which causes vibration and noise. Twisting the rotor stack slightly or reshaping the barriers reduces it.</li>
<li><strong>Weak bridges:</strong> thin steel bridges hold the rotor together across the barriers. They leak some flux, but making them thinner weakens the rotor at high speed.</li>
</ul>
<h2>Comparison with Other Motor Types</h2>
<p>&lt;p align="center"&gt;&lt;em&gt;Table 1. Comparison of common AC motor types.&lt;/em&gt;&lt;/p&gt;</p>

Property | Induction motor | PM motor | SynRM
-- | -- | -- | --
Rotor | Steel with metal bars | Steel with magnets | Shaped steel only
Rare earths | None | Usually | None
Rotor losses | Yes | Very low | Very low
Rotor speed | Slightly behind the field | Matches the field | Matches the field
Power factor | Medium | High | Lower
Runs straight off the grid | Yes | Usually no | No
Typical uses | General industry | EVs, robots | Pumps, fans, compressors


<h2>Current Use Cases</h2>
<p>SynRMs are common in pumps, fans, and compressors. A popular variation, the PM-assisted SynRM, adds cheap ferrite magnets inside the flux barriers to raise power factor. On October 27, 2025, Astemo announced a rare-earth-free EV drive based on this design [7]. Its 180 kW main motor uses ferrite magnets, and its active length is about 30% greater than that of a 180 kW neodymium motor [1].</p>
<h2>Conclusion</h2>
<p>A SynRM shows that an efficient motor does not need magnets. By giving the rotor an easy and a hard direction for flux, it turns a difference in inductance into torque. As rare-earth supply becomes less certain, SynRMs are becoming a practical choice for industry and transportation.</p>
<h2>Sources</h2>
<ol>
<li>Electrive, "Astemo plans synchronous reluctance motor for 2030," Jan. 12, 2026. https://www.electrive.com/2026/01/12/astemo-plans-synchronous-reluctance-motor-for-2030</li>
<li>P. C. Krause, O. Wasynczuk, S. D. Sudhoff, and S. Pekarek, <em>Analysis of Electric Machinery and Drive Systems</em>, 3rd ed. Hoboken, NJ, USA: Wiley-IEEE Press, 2013.</li>
<li>D. A. Staton, T. J. E. Miller, and S. E. Wood, "Maximising the saliency ratio of the synchronous reluctance motor," <em>IEE Proceedings B – Electric Power Applications</em>, vol. 140, no. 4, pp. 249–259, 1993. https://manuscript.isc.ac/Inventory/49/920152.htm</li>
<li>E-Paddock, "The reluctance motor (SynRM and PMSynRM)." https://www.epaddock.it/en/synrm-reluctance-electric-motor/</li>
<li>KEB Automation, "Synchronous Reluctance Motors – VR Series." https://www.keb-automation.com/en-cz/products/motors-gears/motors/synchronous-reluctance-motors</li>
<li>Drives &amp; Controls, "IE5 synchronous reluctance motors can halve losses." https://drivesncontrols.com/news/fullstory.php/aid/6336/.html</li>
<li>Astemo, Ltd., "Astemo develops new rare-earth-free motor that reduces resource risks," press release, Oct. 27, 2025. https://www.astemo.com/en/news/20251027-01/</li>
</ol></body></html>