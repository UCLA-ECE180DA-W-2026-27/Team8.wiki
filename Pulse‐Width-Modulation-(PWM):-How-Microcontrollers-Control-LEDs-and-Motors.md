# Controlling LEDs and Motors with Pulse-Width Modulation (PWM)

## Why use PWM?

A microcontroller's digital output pin usually has two states: logic low and logic high. That's enough to turn an LED on or off. The limitation is that it can't directly output all the voltages between zero and the supply. With pulse-width modulation (PWM), we can still change how much power a load receives. We do this by repeatedly switching the output on and off, then changing how much time it spends high in each cycle.

Dimming an LED is one use for PWM. Another is controlling the speed or torque of a brushed DC motor through a driver. This article shows how to read a PWM waveform, how timer settings set its frequency and duty cycle, and how to wire and check an Arduino LED circuit or a brushed DC motor driver.

## Reading a PWM signal

One complete cycle takes $T$ seconds. This is the period; its inverse gives the frequency, or the number of cycles per second:

$$
f = \frac{1}{T}
$$

We call the time spent active $T_{\mathrm{on}}$. For an active-high output, duty cycle compares the time high with the length of the whole cycle:

$$
D = \frac{T_{\mathrm{on}}}{T}, \qquad 0 \le D \le 1.
$$

We usually express duty cycle as a percentage. A 25% duty cycle leaves the output high for a quarter of the period. At 75%, that high pulse takes up three quarters. We use frequency for the pulse repetition rate and duty cycle for the fraction of each period spent high. We can set these separately, within the limits of the timer configuration.

Figure 1 shows what stays fixed when we change the duty cycle: all three rows have the same period, but their high pulses have different widths.

<img width="1100" height="510" alt="Three PWM traces at 25%, 50%, and 75% duty with the same period" src="https://github.com/user-attachments/assets/6c3bd23b-854d-493f-839d-f3c6e69c72cc" />

**Fig. 1.** At a period of about 2.04 ms (the Arduino pin 9 example below), the high pulses last about 0.51, 1.02, and 1.53 ms, respectively.

An ideal active-high signal alternates between 0 V and $V_{\mathrm{high}}$. Its average voltage depends on the duty cycle:

$$
V_{\mathrm{avg}} \approx D \, V_{\mathrm{high}}.
$$

**Common misconceptions**

- **“PWM writes an analog voltage.”** On a PWM pin, the signal still switches between two levels. For example, `analogWrite(9, 64)` on an Arduino Uno Rev3 gives about 25% duty [1], [2]. With a 5 V high and 0 V low, the average is about 1.25 V, but a scope still shows pulses between about 0 and 5 V.
- **“50% duty means half speed.”** It only means the signal is high for half the period. Motor speed also depends on load and losses, as explained below.

Our eyes integrate an LED's light over time. In a motor winding, inductance limits how fast current can change. That makes it possible to control average winding voltage and current with PWM.

## How the timer makes the waveform

On most microcontrollers, a hardware timer handles PWM. A clock advances the timer's counter through a range of values. At the programmed period, the counter starts over or reverses direction. The PWM peripheral compares the count with a threshold, called the compare value.

Passing that threshold changes the output state. Whether it goes high above or below that threshold depends on the mode. We change the threshold to adjust the pulse width. The count range or clock divider lets us adjust period and frequency.

For a basic up-counter, the settings we need are the timer clock $f_{\mathrm{timer}}$, prescaler $P$ (a divider that slows the clock feeding the counter), and number of ticks per period $N$. We can estimate the PWM frequency as

$$
f_{\mathrm{PWM}} \approx \frac{f_{\mathrm{timer}}}{P \times N}.
$$

The exact tick count depends on the timer mode and whether it counts in both directions. **Duty-cycle resolution** is the smallest change in duty cycle the timer can make. A counter that supports more distinct pulse widths can make finer changes, but typically needs more ticks per period, reducing the frequency at a fixed timer clock.

On the Uno Rev3 with the standard Arduino AVR core and no timer changes, pin 9 uses Timer1. Its 16 MHz clock is divided by 64 and its phase-correct counter goes from 0 to 255 and back, taking 510 ticks per period [2], [3]. The result is $16{,}000{,}000/(64 \times 510) \approx 490$ Hz, or about 2.04 ms per cycle. The smallest interior duty step is about $1/255$, or 0.39 percentage points.

Toggling a general-purpose input/output (GPIO) pin in a software loop is another option, although its timing depends on the processor's other work. Other code and interrupts can delay the loop. Using hardware PWM generally gives us steadier timing.

## Dimming an LED

A simple indicator LED can be dimmed from a PWM pin through a current-limiting resistor, provided its current stays within the pin's electrical limits. Near zero duty cycle, the LED appears off. The LED will usually look brighter as we increase its high time. The change in brightness we perceive isn't linear with duty cycle. If the steps need to look evenly spaced, gamma correction or a measured lookup table may be needed.

**Worked example.** Connect Uno pin 9 through a 220 Ω resistor to the anode of a red indicator LED, then connect the cathode to ground. Assuming an LED forward voltage of about 2.0 V, the on-current is $(5.0-2.0)\,\mathrm{V}/(220\,\Omega) \approx 13.6\,\mathrm{mA}$, below the Uno's specified 20 mA per I/O pin [2]. Use an LED rated for this current and check its minimum forward voltage when sizing the resistor. Run this sketch with the Arduino Uno board selected:

```cpp
void setup() {
  pinMode(9, OUTPUT);
  analogWrite(9, 64);
}
void loop() {}
```

Expect about 25% duty, or roughly 3.4 mA time-averaged LED current. Size the resistor for the **on-current**, not that average. Try values of 128 and 191 to compare the other two traces in Fig. 1.

The Uno's roughly 490 Hz works as a starting point for this indicator. For a dedicated LED driver, try a kHz-scale setting if it supports one; for example, TI specifies 90 Hz to 22 kHz for the TPS61196's external PWM dimming input [4]. Check for flicker or camera banding in the intended setup rather than assuming one frequency works for every use.

Higher-current LED strips and lamps need a transistor or LED driver with appropriate ratings. The GPIO is there to control it. Load current flows through the driver.

## Driving a brushed DC motor

A microcontroller pin usually can't deliver enough current to power a motor. The PWM signal tells a driver when to switch current from the motor supply. Figure 2 separates the logic signal from the power path.

<img width="1100" height="430" alt="Microcontroller PWM drives a separate power stage that supplies the load" src="https://github.com/user-attachments/assets/196b5106-c4e4-4633-9a06-368351d754a6" />

**Fig. 2.** For the motor example below, Uno pin 9 sends logic-level PWM to the DRV8833, while the motor supply provides winding current through the bridge. The Uno and driver share ground.

Size the motor driver or MOSFET stage for the motor's voltage and current requirements. That includes startup and stall current, not just the current while running.

In a simple **low-side** circuit, the switch sits between the motor and ground; the other motor terminal stays connected to the supply. When the switch opens, the winding's inductance resists a sudden drop in current: $v_L=L\,di/dt$. Without a path for the current, the switched terminal can spike high enough to damage the transistor. A **flyback diode**, placed across the motor with its cathode at the positive supply in this one-direction circuit, normally blocks current. At switch-off it conducts the winding current around a loop and limits the spike [5]. An **H-bridge** is a four-switch circuit that can reverse the voltage across the motor and provide paths for winding current to recirculate [5], [6].

A spinning motor generates **back electromotive force (back EMF)**, a voltage opposing the applied drive that increases with angular speed $\omega$. Once the winding current repeats each PWM cycle, the average inductive voltage over that cycle is zero, so $V_{\mathrm{avg}} \approx R\,I_{\mathrm{avg}} + k_e\,\omega$, where $R$ is winding resistance and $k_e$ is the back-EMF constant [5]. Increasing average terminal voltage tends to raise speed for a similar load, but a heavier load draws more current and increases the resistive drop. Driver decay mode and friction also matter, particularly near startup.

**Example driver.** For a small 6 V brushed motor, use a DRV8833 breakout whose current and thermal ratings accommodate the motor’s stall current at 6 V. Connect a separate 6 V supply to VM, share ground with the Uno, and connect the motor across AOUT1 and AOUT2. With the breakout enabled (nSLEEP high) and AIN2 held low, connect pin 9 to AIN1 and use `analogWrite(9, 128)` for roughly 50% forward PWM in fast-decay mode [6]. The driver carries motor current; the Uno pin, rated at 20 mA per I/O [2], only drives the logic input. The logic duty does not imply exactly 3 V at the motor or half its full speed.

To hold a speed as the load changes, we need feedback control with an encoder or another speed sensor.

The Uno's stock PWM is useful for showing the wiring and may produce an audible whine. For brushed motors, Microchip suggests 4–20 kHz as a starting range [5]. If switching whine is a problem, a setting just above 20 kHz moves the switching tone above the usual audible range; only try it if the driver supports it, and check heating because faster switching increases switching losses [5], [7].

## Checking the circuit

Read the load and driver datasheets for operating limits, the required PWM input, supported frequencies, and necessary protection.

Measure the real circuit. An oscilloscope or logic analyzer can show the waveform's period, high time, and voltage levels. Measure load current using a method suited to the circuit, and check the driver temperature.

Test startup, reduced supply voltage, and both ends of the duty range: 0% and 100%. Change the load and repeat transitions too. Also check the output during reset and software faults. Verify that the output ends up in a safe state.

On the motor, record speed and current across duty cycles at several loads. Let it run long enough to check temperature as well.

## Summary

Duty cycle sets the high fraction; frequency sets how often it repeats. For an LED, size the resistor for the current while the pin is high. For a motor, use a driver rated for stall current with a path for winding current at switch-off. Measure the waveform and check what the load actually does before assuming the timer settings give the intended brightness or speed.

## References

[1] Arduino, “Arduino API: `analogWrite()`.” [Online]. Available: https://docs.arduino.cc/learn/programming/reference/

[2] Arduino, “UNO R3,” board documentation and pinout. [Online]. Available: https://docs.arduino.cc/hardware/uno-rev3/

[3] Arduino, “Secrets of Arduino PWM.” [Online]. Available: https://docs.arduino.cc/tutorials/generic/secrets-of-arduino-pwm/

[4] Texas Instruments, “TPS61196 6-String 400-mA WLED Driver With Independent PWM Dimming for Each String,” data sheet. [Online]. Available: https://www.ti.com/lit/ds/symlink/tps61196.pdf

[5] R. Condit, “Brushed DC Motor Fundamentals,” Microchip Technology, application note AN905, 2004. [Online]. Available: https://www.microchip.com/en-us/application-notes/an905

[6] Texas Instruments, “DRV8833 Dual H-Bridge Motor Driver,” data sheet SLVSAR1E, Jul. 2015. [Online]. Available: https://www.ti.com/lit/ds/symlink/drv8833.pdf

[7] Texas Instruments, “How to Reduce Audible Noise in Stepper Motors,” application report SLVAES8A. [Online]. Available: https://www.ti.com/lit/an/slvaes8a/slvaes8a.pdf
