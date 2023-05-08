# Design Overview
Our design framework focuses on three things: cost, ease of use, and portability. A traditional fluorometer is highly sensitive to fluorescence readings and can detect changes in the microseconds. This allows for specific fast biological mechanisms to be measured indirectly, however, highly increases the cost. To overcome this limitation, we use less precise measurements and rely on slower biological mechanisms.

As of the time of writings this, the current design goal is to make a point and shoot model.
low cost
design distance, def of remote

# Challenges


## Abstract Flourescence
Detecting flourescence is complicated. Detecting flourescence is even more complicated.

For a moment, let's revisit the FUSSy design. The FUSSy design uses a rather open facing LED array to illuminate and detect flourescence. Because it detects flourescence over an area, the canopy coverage (CC) strongly influences the reading it will report. If seedlings are growing and there is little or no canopy, flourescence will be very low. As the canopy increases, the flourescence value will artifically inflate until there is 100% canopy coverage. In certain circumstances, this may be preferable, but is worth taking into consideration. The PAM is able to remove this variable by always ensuring the canopy coverage is 100%, something that is difficult in our situation.

One way to potentially avoid this bias is by taking a flourescence ratio (the most common solution to all of our problems). If we assume that the relationship between canopy coverage and flourescence is linear, then we can take two measurements in a small time delta. Since time between measurements is small, we can assume that both values have the same leaf area coverage. Since $ChlF = f(x)\cdot CC$, we can remove canopy coverage from the equation by dividing by another flourescence value. $\frac{ChlF_{1, λ_{r}}}{ChlF_{2, λ_{r}}} = \frac{f(x)_1\cdot CC}{f(x)_2\cdot CC} = \frac{f(x)_1}{f(x)_2}$. ___**If you take one thing away from this section, this is it.**___ If we take two measurements and assume that whatever factors influence flourescence are constant, those two factors cancel out. The equation below displays most of the things likely to impact flourescence.

$$ChlF = f(health)\cdot f(species)\cdot f(CC)\cdot f(C_T)\cdot f(I)\cdot f(λ_e)\cdot$$

However, the plant health influences the equations of our variables inequally. In other words, plant health doesn't conviniently seperate out since the systems of the plant that respond to certain stimuli can be affected differently.  We know that certain health condition affect different biological systems (ChlF) in different ways. We also know that biological systems react in different ways when hit with different intensities and wavelengths of light. So for a given species, we can say that $ChlF = f(health, stimuli, system)$. Since we know the stimuli and the system is just a funtion of health and stimuli, we can simplify this to $ChlF_{λ_{r}} = f(health, stimuli) = f(health, I, λ_e)$

In addition, if we assume that
1. $f(C_T)$ and $f(CC)$are the same function for all plants (does not matter what function)
2. $λ_e$, λ_{r}, and $I$ are known

Then we get the following ratio:

$$\frac{ChlF_{1, λ_{r}}}{ChlF_{2, λ_{r}}} = f(dt)\cdot \frac{f(health, I_1, λ_{e_{1}})}{f(health, I_2, λ_{e_{2}})}\cdot \frac{f(C_T)}{f(C_T)}\cdot$$

Which simplifies to:

$$\frac{ChlF_{1, λ_{r}}}{ChlF_{2, λ_{r}}} = f(dt)\cdot \frac{f(health, I_1, λ_{e_{1}})}{f(health, I_2, λ_{e_{2}})}$$

You may have noticed that we are assuming no variation of response in plant species, which is likely not true. However, most plants function ___mostly___ the same, so we can take the risky leap that the difference is insignificant (this assumption may greatly affect the comparability of reported values between species, be warned). Then we take some more risky leaps and assume that
1. $dt$ $\simeq$ 0
2. $f(dt=0)$ $\simeq$ 1

Taking that into consideration, we get this: 

$$\frac{ChlF_{1, λ_{r}}}{ChlF_{2, λ_{r}}} = \frac{f(health, I_1, λ_{e_{1}})}{f(health, I_2, λ_{e_{2}})} = f(health, I_1, λ_{e_{1}}, I_2, λ_{e_{2}})$$

This equation tells us that if we take two relatively similar flourescence measurements, the resulting ratio of the measurement is dependent on the health of the plant. We can rearrange the equation to make that more apparent:

$$f(health) = \frac{m(I_1, λ_{e_{1}})}{m(I_2, λ_{e_{2}})}\cdot \frac{ChlF_{1, λ_{r}}}{ChlF_{2, λ_{r}}}$$

However, there is a better way to notate this. We can say that the ChlF of a measurement at a given excitation wavelength, emission wavelength, and intensity correlates to the health of a plant.

$$f(health) = \frac{ChlF_{I_1, λ_{e_{1}}, λ_{r_{1}}}}{ChlF_{I_2, λ_{e_{2}}, λ_{r_{2}}}}$$

Since the function $f(health)$ has no units, we need an empirical model to describe what certain values of it mean. This is where the research comes into play. Many of these papers will give you the function $m()$ along with what different values $f(health)$ correlates to. Those equations can be found in the [research](./Research-and-Results) section.

All of this to say something really simple: **ratios of flourescence are one of the best ways to give meaning to a normally unitless value**.

CC => canopy coverage in sensing area
C_T => Canopy topography
I => light intensity
λ_e => excitation wavelength
dt => time between measurements
d_e => distance from the light to the canopy

There is one other thing I need to mention. If you read the other sections of this wiki, you might have noticed something called a flourescence factor. This is another way of giving the value meaning. In the research section I mentioned that the most intuitive measurement of flourescence is photons/m2 (or similar). Well, this is (mostly) what the flourescence factor is. It reflects the percentage of light flouresced by the plant. Determinaton of the equation for this measurement was determined via a computer simulation (also found in this Github). While the equation should work in theory, it has not (yet) been verified via testing. In addition, some of the issues listed below will still cause a great deal of headaches that will likely require some adjustments to this equation. Either way, here is the equation:

$\frac{reading * \frac{4095}{reading_{max}} * k}{flux_{avg}^2 * distance^2}$



## Canopy Variations
lambartian source

## Electromagnetic Radiation (Noise)
YUP

## Inverse Squared Law
distance causes response to become weaker

## Limited Photosensor Range
optimize the detection range

## Low Intensity FLourescence
Fluorescence is difficult to measure due to its low intensity. Because of this, wavelength optimization of both incoming and detection wavelengths is crucial. For most plants, fluorescence is at a maximum when hit with ~600nm and ~475nm light.

## Meaningful Measurements
Fluorescence alone is also not a useful measurement, and many uses for it have been found experimentally using fluorescence ratios.

## Measurement Variations
Current theory is that we are measuring between pulses, potentially related to response time.

## Minimum Timestep
PAM can detect in the nanoseconds, we can't

## Overexposure of Light
paper that said how plants were bad 

## Photosystem Response Time
response time of the photosystem will cause an offet from our lock in amplifier

## Species Variations
lambartian source