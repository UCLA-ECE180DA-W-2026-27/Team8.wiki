# Controlling LEDs and Motors with Pulse-Width Modulation (PWM)

## Why use PWM?

A microcontroller's digital output pin usually has two states: logic low and logic high. That's enough to turn an LED on or off. The limitation is that it can't directly output all the voltages between zero and the supply. With pulse-width modulation (PWM), we can still change the apparent power reaching a load. We do this by repeatedly switching the output on and off, then changing how much time it spends high in each cycle.

Dimming an LED is one use for PWM. Another is controlling the speed or torque of a brushed DC motor through a driver. Using it in a circuit means getting the timer settings and load connections right.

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

<img width="1100" height="510" alt="pwm_waveforms" src="https://github.com/user-attachments/assets/6c3bd23b-854d-493f-839d-f3c6e69c72cc" />

An ideal active-high signal alternates between 0 V and $V_{\mathrm{high}}$. Its average voltage depends on the duty cycle:

$$
V_{\mathrm{avg}} \approx D \, V_{\mathrm{high}}.
$$

“PWM writes an analog voltage.” Usually, the output is switching rapidly between digital states. A filter or load may smooth its effect, but the signal at the pin is still a pulse train.

Our eyes integrate an LED's light over time. In a motor winding, inductance limits how fast current can change. That makes it possible to control average winding voltage and current with PWM.

## How the timer makes the waveform

On most microcontrollers, a hardware timer handles PWM. A clock advances the timer's counter through a range of values. At the programmed period, the counter starts over or reverses direction. The PWM peripheral compares the count with a threshold, called the compare value.

Passing that threshold changes the output state. Whether it goes high above or below that threshold depends on the mode. We change the threshold to adjust the pulse width. The count range or clock divider lets us adjust period and frequency.

For a basic up-counter, the settings we need are the timer clock $f_{\mathrm{timer}}$, prescaler $P$, and number of ticks per period $N$. We can estimate the PWM frequency as

$$
f_{\mathrm{PWM}} \approx \frac{f_{\mathrm{timer}}}{P \times N}.
$$

The exact formula depends on the timer's counting mode and whether it includes the top count. With $N$ usable steps, the duty cycle resolution is roughly $1/N$. More steps allow smaller duty changes, but they also take more ticks to complete a period. The maximum PWM frequency then drops if the timer clock is fixed. We have to decide how much resolution and frequency the load and application need.

Toggling a GPIO in a software loop is another option, although its timing depends on the processor's other work. Other code and interrupts can delay the loop. Using hardware PWM generally gives us steadier timing.

## Dimming an LED

A simple indicator LED can be dimmed from a PWM pin through a current-limiting resistor, provided its current stays within the pin's electrical limits. Near zero duty cycle, the LED appears off. The LED will usually look brighter as we increase its high time. The change in brightness we perceive isn't linear with duty cycle. If the steps need to look evenly spaced, gamma correction or a measured lookup table may be needed.

The driver and board, available power, and viewing conditions determine which frequencies are suitable. Use the device documentation to guide the choice, then measure the circuit.

Higher-current LED strips and lamps need a transistor or LED driver with appropriate ratings. The GPIO is there to control it. Load current flows through the driver.

## Driving a brushed DC motor

A microcontroller pin usually can't deliver enough current to power a motor. The PWM signal tells a driver when to switch current from the load supply, as shown below.

<img width="1100" height="430" alt="pwm_load_driver" src="https://github.com/user-attachments/assets/196b5106-c4e4-4633-9a06-368351d754a6" />

Size the motor driver or MOSFET stage for the motor's voltage and current requirements. That includes startup and stall current, not just the current while running.

The PWM input controls when the driver switches motor power. In a simple low-side circuit, one motor terminal stays connected to the supply. A transistor connects the other terminal to ground when switched on.

Cutting off the winding current produces a voltage because of its inductance. We need a protection path to handle that. When building a discrete circuit for rotation in one direction, a flyback diode is the usual choice. A motor driver may include this circuitry. For rotation in both directions, an H-bridge or similar driver can reverse the polarity across the motor. It controls the motor's power too.

“50% duty means half speed.” It means the output is high for half of each period. The motor's speed depends on the whole electrical and mechanical system.

To hold a speed as the load changes, we need feedback control with an encoder or another speed sensor.

Motor whine and larger current ripple are possible at low PWM frequencies. The driver's datasheet gives its recommended PWM range and input limits. Use those to choose the frequency, rather than a general rule of thumb.

## Checking the circuit

Read the load and driver datasheets for operating limits, the required PWM input, supported frequencies, and necessary protection.

Measure the real circuit. An oscilloscope or logic analyzer can show the waveform's period, high time, and voltage levels. Measure load current using a method suited to the circuit, and check the driver temperature.

Test startup, reduced supply voltage, and both ends of the duty range: 0% and 100%. Change the load and repeat transitions too. Also check the output during reset and software faults. Verify that the output ends up in a safe state.

On the motor, record speed and current across duty cycles at several loads. Let it run long enough to check temperature as well.

## References

1. Arduino, [Arduino API: `analogWrite()`](https://docs.arduino.cc/learn/programming/reference/).
2. Arduino, [UNO Rev3 technical specifications](https://docs.arduino.cc/hardware/uno-rev3/).
3. Texas Instruments, [Real-Time Control Reference Guide](https://www.ti.com/lit/eb/slyy211/slyy211.pdf).
4. Texas Instruments, [PWM and motor interface fundamentals](https://www.ti.com/video/6272403276001).
