# Introduction

Active noise cancellation (ANC) is a technology in headphones today that reduces background noise by the generation of sound waves that oppose the unwanted noises. Unlike the ear cushions on headphones that physically block the sound from coming through the headphones, ANC actively works against the sound by using microphones and speakers alongside electronic processes to counteract the incoming noise [1]. This technology combines different concepts from electrical engineering including wave interference, signal processing, and feedback control, a process where a system uses output measurements to adjust its behavior. This article will explore and explain the engineering behind how ANC works, along with its benefits and limitations.

# Sound Waves and Destructive Interference

First, an understanding of what sound is is important. Sound, simply put, is a wave of air pressure that travels through the air. Multiple waves traveling the same path can overlap each other, and their varying compositions can be added together through something called superposition. If two sound waves have equal amplitudes, meaning equal maximum pressure variations, but are opposite in sign, they will cancel each other out due to destructive interference [1]. 

For example, let’s represent our sound signal as the sinusoidal expression p(t) = A sin(2πft).
Here, A represents the amplitude, f is the frequency in hertz (Hz), and t is the time in seconds. Phase describes the position of a sound wave within its oscillation cycle and is typically measured in degrees or radians. A phase difference of 180 degrees means that the peak of one wave aligns with the trough of the other wave. The anti-noise signal would be 180 degrees out of phase with the original noise signal so its anti-noise would be the same expression but just negative, p_anti(t) = -Asin(2πft). Through the superposition rule, the combined expression would then equate to 0.

Noise cancelling headphones attempt to produce this anti-noise signal near the listener’s ear. Real noise contains many frequencies, so achieving cancellation requires more than generating one inverted sine wave. Microphones measure noise, and a controller shapes the speaker output to counteract it.


<img width="600" height="250" alt="Screenshot 2026-11-04 203835" src="https://github.com/user-attachments/assets/a354aac9-be3d-4a09-861c-e03f759e91dc" />

Figure 1. Basic operation of active noise cancellation
The microphone will detect unwanted noise, and the circuit will generate the opposing signal and the earphone will play it to the listener’s ear.

<img width="600" height="250" alt="Screenshot 2026-11-04 203919" src="https://github.com/user-attachments/assets/7e2b3dee-9364-478b-aa68-9ff0acadf94a"  width="600"/>
Figure 2. Destructive interference between noise and anti-noise. Incoming noise (A) combines with an opposing sound wave (B), ideally producing a greatly reduced resulting signal (C). The flat dashed line illustrates ideal cancellation; actual headphones leave some residual noise.


# Benefits of Active Noise Cancellation

One of the major benefits of ANC is reducing persistent background noises that might be around the user at the time of use. Some of these noises can be engine rumbles, air conditioning systems, humming of machinery or any other noises you might hear out in public. This is what makes ANC so useful for studying, commuting, and traveling. Reducing background sound can make quieter details in recordings easier to hear without increasing playback volume.

It is important to note that ANC is especially useful for lower-frequency noise. Low frequencies have longer wavelengths which means that it is harder to counteract them just by using passive methods like the headphone cushions. But, having lower frequencies also means having longer periods which creates smaller phase errors when calculating and generating the anti-noise signals, this makes it easier for the ANC systems to achieve destructive interference [1].

On the other hand, higher frequencies tend to have significantly shorter periods, making it hard for the ANC system to create the anti-noise because of timing errors. This is when the passive methods are typically more effective than the ANC and so by combining the two ways of reducing unwanted noise, users are able to get the best possible experience through a broader frequency range of noise reduction.

# Necessary Technologies Behind ANC

A couple of different technologies need to be used in order for ANC to be possible. First, microphones pick up surrounding sounds and convert them into electrical signals. Then, Analog-to-digital converters (ADC) turn those electrical signals into digital data. The digital data then gets filtered by a digital signal processor in order to calculate the necessary anti-noise. Lastly, a digital-to-analog (DAC) converter then turns the digital anti-noise result back into an analog signal, which is amplified and played through the speaker [2], [3].

<img width="600" height="250" alt=""C:\Users\Ethan\Downloads\Simplified ANC Signal Processing Chain.png"" src="https://github.com/user-attachments/assets/7e2b3dee-9364-478b-aa68-9ff0acadf94a"  width="600"/>


Figure 3. Simplified signal processing chain of an ANC system. Environmental noise is detected by the reference microphone, processed through the ADC, DSP, DAC, amplifier, and speaker, and then combined with the original noise near the listener’s ear. The error microphone measures the remaining residual noise and sends feedback to the controller.


However, canceling noise takes more than simply inverting the microphone signal. The controller also needs to account for processing delays and how sound changes as it travels from the speaker to the ear. Latency, in this case, is the time that it takes for the headphones to detect the incoming signals and produce their matching anti-noise. Uncompensated latency can introduce phase errors during calculation, which means that it is harder to achieve proper destructive interference. Without these adjustments, the anti-noise may not line up with the incoming noise well enough to cancel it.

The secondary path is the path that the anti-noise signal takes from the controller through the amplifier, speaker, and air before reaching the error microphone. As the signal travels through this path, its amplitude and phase can change due to factors such as speaker characteristics and headphone fit. The controller must account for these changes to achieve effective destructive interference [6].

One commonly used adaptive filtering algorithm in ANC systems is the Filtered-x Least Mean Squares (FxLMS) algorithm. It uses a reference microphone to measure incoming noise and an error microphone to measure the remaining noise. By accounting for changes in the anti-noise signal as it travels through the secondary path, the algorithm continuously adjusts its filter coefficients to minimize unwanted noise.

ANC systems typically use one of three arrangements. Feedforward ANC places a microphone outside the earcup (housing that covers the ears) to pick up incoming noise. Although this allows the system to detect noise before it reaches the ear, it is sensitive to headphone fit and cannot directly measure the remaining noise. Feedback ANC uses a microphone inside the earcup to measure the sound that remains. This allows the system to adjust its output based on residual noise. However, an improperly designed feedback system can become unstable and amplify noise rather than reduce it.  Hybrid ANC combines both approaches, using the outside microphone to detect noise and the inside microphone to help correct what gets through. This gives the system more information to work with, but the extra microphones and processing make the design more complex.



<img width="800" height="400" alt="Screenshot 2026-11-04 203725" src="https://github.com/user-attachments/assets/e3719a32-3e76-41c7-b2ea-83193ea2a2db" />

Figure 3. Feedforward ANC headphone design. An external microphone detects surrounding noise and sends it to the ANC chip. The chip processes this signal to generate anti-noise, which the speaker plays alongside music or voice audio to reduce unwanted sound near the listener’s ear.

# Challenges and Limitations

Now if you have ever used noise cancelling headphones, you know that ANC cannot eliminate every sound. High frequency waves have shorter periods and so it is a lot harder for electronics to counteract them. Instead of counteracting, it may reinforce the loud noise with an incorrectly timed signal. 

The phase error caused by an uncompensated delay can be calculated using the equation: 
=360oft
Here,  represents the phase error in degrees, f is the frequency in hertz, and Δt is the uncompensated delay in seconds. For example, assuming a delay of 100 microseconds, a 100 Hz sound wave would experience a phase error of 3.6 degrees, while a 1,000 Hz sound wave would experience a phase error of 36 degrees. Despite having the same delay, the higher-frequency signal experiences a significantly larger phase error, making destructive interference more difficult to achieve.

Rapidly changing sounds, including speech and sudden impacts, are also more difficult to suppress consistently than steady rumbling. This is because the controller must quickly adapt to unpredictable changes in the incoming noise to generate the appropriate anti-noise signal.

The fit of the headphones also matters a lot. Loosely fitted ear tips or hair in the way of the headphones can change how the sound enters the ear and how the speaker couples to it as well. Microphone placement, speaker distortion, and wind noise introduce additional challenges. Engineers must balance cancellation strength, stability, sound quality, and battery consumption. These constraints explain why real headphones reduce noise rather than produce complete silence [1].


# Current Use Cases

ANC is very common in ear buds, headphones, and aviation headsets. If you have ever been in an airplane you would know that there is a constant rumbling noise in the cabin. ANC headphones that the pilots utilize help reduce that persistent noise. In offices or libraries, it is useful to reduce other continuous distractions. 

One example of ANC usage in aviation is the Bose A30 Aviation Headset, which offers three different settings of noise cancellation modes, allowing the pilots to adjust the level of noise reduction that they want, typically targeting the aircraft cockpit background sound. This helps them communicate with each other more effectively without being distracted by engine and other common flight noises.

ANC also provides system design students with a useful example of how to integrate sensors, computation, and actuators. By creating a working design, they require knowledge on microphones, controllers, and speakers and getting them to cooperate within strict timing constraints.


# Future Directions

Future improvements for ANC may focus on improving its ability to cancel out higher frequency noises or inconsistent noises like conversations. It may also include maintaining the noise cancellation when users move around and thus slightly move the headphone around. Research into multiple reference microphones also explores whether additional measurements can improve cancellation performance [4].

Other design goals that are in place also include reducing the power consumption and therefore increasing the battery life of devices that utilize ANC. 

# Conclusion

Active noise cancellation is the perfect utilization of destructive interference in order to create a listening technology that is practical for everyone. The generation of controlled anti-noise waves through measuring the unwanted sounds around the user, headphones are capable of reducing pressure variations from reaching the listener's ears. Although complete silence remains unrealistic, due to limitations and dependence on accurate sensing and fast processing, ANC demonstrates how wave physics and embedded systems can work together to solve an everyday engineering problem.

## Sources
[1] Ole Wolff Electronics, “Active noise cancellation.” [Online]. Available: https://owolff.com/en/application-support/active-noise-cancellation/ 

[2] Renesas Electronics, “DA7402: High-performance, ultra-low-power stereo Hi-Fi codec with wideband digital ANC.” [Online]. Available: https://www.renesas.com/en/products/da7402 

[3] Analog Devices, “Bowers & Wilkins’ noise-canceling headphones.” [Online]. Available: https://www.analog.com/en/signals/articles/bowers-wilkins-noise-canceling-headphones.html 

[4] V. Patel and J. Cheer, “A hybrid multi-reference subband control strategy for active noise control headphones,” Applied Acoustics, vol. 197, Art. no. 108932, Aug. 2022, doi: 10.1016/j.apacoust.2022.108932. 

[5] Bose Corporation, “Bose brings innovation in comfort, communication and noise reduction with new A30 Aviation Headset,” Mar. 28, 2023. [Online]. Available: https://www.bose.com/pressroom/a30-aviation-headset 

