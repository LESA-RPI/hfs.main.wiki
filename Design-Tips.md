# Design Overview
Our design framework focuses on three things: cost, ease of use, and portability. A traditional fluorometer is highly sensitive to fluorescence readings and can detect changes in the microseconds. This allows for specific fast biological mechanisms to be measured indirectly, however, highly increases the cost. To overcome this limitation, we use less precise measurements and rely on slower biological mechanisms.

As of the time of writings this, the current design goal is to make a point and shoot model.
low cost
design distance, def of remote

# Challenges


## Abstract Units and Measurements
Detecting flourescence is complicated. Detecting flourescence is even more complicated.

For a moment, let's revisit the FUSSy design. The FUSSy design uses a rather open facing LED array to illuminate and detect flourescence. Because it detects flourescence over an area, the canopy coverage (CC) strongly influences the reading it will report. If seedlings are growing and there is little or no canopy, flourescence will be very low. As the canopy increases, the flourescence value will artifically inflate until there is 100% canopy coverage. In certain circumstances, this may be preferable, but is worth taking into consideration. The PAM is able to remove this variable by always ensuring the canopy coverage is 100%, something that is difficult in our situation.

One way to potentially avoid this bias is by taking a flourescence ratio (the most common solution to all of our problems). If we assume that the relationship between canopy coverage and flourescence is linear, then we can take two measurements in a small time delta. Since time between measurements is small, we can assume that both values have the same leaf area coverage. Since $ChlF = f(x)\cdot CC$, we can remove canopy coverage from the equation by dividing by another flourescence value. $\frac{ChlF_1}{ChlF_2} = \frac{f(x)_1\cdot CC}{f(x)_2\cdot CC} = \frac{f(x)_1}{f(x)_2}$. ___**If you take one thing away from this section, this is it.**___ If we take two measurements and assume that whatever factors influence flourescence are constant, those two factors cancel out. The equation below displays most of the things likely to impact flourescence.

$$ChlF = f(health, species)\cdot f(CC)\cdot f(C_T)\cdot f(I)\cdot f(λ_e)\cdot$$

If we assume that
1. $f(C_T)$ and $f(CC)$are the same function for all plants (does not matter what function)
2. $λ_e$ and $I$ are known

Then we get the following ratio:

$$\frac{ChlF_1}{ChlF_2} = f(dt)\cdot \frac{f(health)_1}{f(health)_2}\cdot \frac{f(CC)_1}{f(CC)_2}\cdot \frac{f(C_T)_1}{f(C_T)_2}\cdot \frac{f(I_1)_1}{f(I_2)_2}\cdot \frac{f(λ_{e_{1}})_{1}}{f(λ_{e_{2}})_{2}}$$

Which simplifies to:
$$\frac{ChlF_1}{ChlF_2} = f(dt)\cdot \frac{f(I_1)_1}{f(I_2)_2}\cdot \frac{f(λ_{e_{1}})_{1}}{f(λ_{e_{2}})_{2}}$$

Now we take some more risky leaps and assume that
1. $dt$ $\simeq$ 0
2. $f(dt=0)$ $\simeq$ 1
3. $f(λ_e)$ is the same function for all plants
4. $f(I)$ is the same function for all plants

We get this:
$$\frac{ChlF_1}{ChlF_2} = \frac{I_1}{I_2}\cdot \frac{λ_{e_{1}}}{λ_{e_{2}}}$$

You may have noticed that we are no longer measuring plant health, which seems to be quite an issue. The problem here lies in our assumptions: the plant health influences the equations of our variables inequally. In other words, plant health doesn't conviniently seperate out. To show this, we can make a small modification to our equation:

$$\frac{ChlF_1}{ChlF_2} = \frac{f(health, I_1, λ_{e_{1}})_{1}}{f(health, I_2, λ_{e_{2}})_{2}}\cdot \frac{I_1}{I_2}\cdot \frac{λ_{e_{1}}}{λ_{e_{2}}}$$

Let's make that a little nicer, shall we?

$$\frac{ChlF_1}{ChlF_2} = \frac{health_{I_1, λ_{e_{1}}}}{f(health, I_2, λ_{e_{2}})_{2}}\cdot \frac{I_1}{I_2}\cdot \frac{λ_{e_{1}}}{λ_{e_{2}}}$$


CC => canopy coverage in sensing area
C_T => Canopy topography
I => light intensity
λ_e => excitation wavelength
dt => time between measurements
d_e => distance from the light to the canopy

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

# Appendix A - Definitions
unit descriptions

# Appendix B - Equations
formulas