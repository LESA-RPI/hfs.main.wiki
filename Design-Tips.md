# Design Overview
As of the time of writings this, the current design goal is to make a point and shoot model.
low cost
design distance, def of remote

# Challenges


## Aerial Measurements
Detecting Chlf over and area is complicated
as plants grow, so does chlf because there is just more area

For a moment, let's revisit the FUSSy design. The FUSSy design uses a rather open facing LED array to illuminate and detect flourescence. Because it detects flourescence over an area, the canopy coverage (CC) strongly influences the reading it will report. If seedlings are growing and there is little or no canopy, flourescence will be very low. As the canopy increases, the flourescence value will artifically inflate until there is 100% canopy coverage. In certain circumstances, this may be preferable, but is worth taking into consideration. 

One way to potentially avoid this bias is by taking a flourescence ratio (the most common solution to all of our problems). If we assume that the relationship between canopy coverage and flourescence is linear, then we can take two measurements in a small time delta. Since time between measurements is small, we can assume that both values have the same leaf area coverage. Since $ChlF = f(x)\cdot CC$, we can divorce the canopy coverage by dividing by another ratio. $\frac{ChlF_1}{ChlF_2} = \frac{f(x)_1\cdot CC}{f(x)_2\cdot CC} = \frac{f(x)_1}{f(x)_2}$.  

## Canopy Variations
lambartian source

## Electromagnetic Radiation (Noise)
YUP

## Inverse Squared Law
distance causes response to become weaker

## Limited Photosensor Range
optimize the detection range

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