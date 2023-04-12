# Chlorophyll Flourescence
The driving mechanisms that make this project possible are largely driven by a phenomenon commonly found across various plant species: chlorophyll A flourescence.

## How It Works
Fluorescence is simply the reemission of absorbed light or other radiation [\[1\]]. In the context of plants, a photosystem will absorb light through a pigment called chlorophyll. Most plants typically have one of two types of this pigment: chlorophyll A or chlorophyll B. However, other pigments called carotenes also exist in certain plants (beta-carotene, fucoxanthin, phycoerythrin, and  xanthophyll) [\[2\]]. Chlorophyll A will typically give plants their blue-green color while chlorophyll B typically gives plants a more yellow-green color, however, chlorophyll A is typically considered the main active pigment for energy absorbtion. This is important as both pigments have different absorbance spectrum, as shown in [Figure 1](#f1). Absorbing a photon means a plant has a chance to gain energy, while a reflected photon gains the plant no energy. Since chlorophyll A has high absorbance in the blue and red spectrums, plants are able to gain the most energy from photons travelling near these wavelength spectra.

<a name="f1"></a>

| ![image](https://upload.wikimedia.org/wikipedia/commons/thumb/2/23/Chlorophyll_ab_spectra-en.svg/1024px-Chlorophyll_ab_spectra-en.svg.png) |
|:--:|
| Figure 1: Absorbance spectra of both chlorophyll pigments [\[3\]] |

Once a photon of a given wavelength (excitation wavelength) has been absorbed by the photosystem, it's energy will be reduced in one of three ways as shown in [Figure 2](#f2): flourescence, heat production (energy loss), or photosynthesis. Because of the energy loss, flouresced photons will have corresponding decrease in wavelength (emission wavelength), which can be measured through [various devices](#Flourometry). The specific mechanics of this energy loss are widely studied and vary slightly depending on species, although it is worth noting that the energy loss is non-constant. [Figure 3](#f3) shows the resulting emission wavelength intensity when subjecting a cucumber leaf to various different excitation frequencies.

<a name="f2"></a>

| ![image](img/chlf_yields.png) |
|:--:|
| Figure 2: Diagram of the three ways a photosystem dissapates the energy of an absorbed photon [\[4\]] |

<a name="f3"></a>

| ![image](img/chlf_response.png) |
|:--:|
| Figure 3: A flourescence response matrix for a healthy cucumber leaf. Each column represents the full response from an exitation light at a given wavelength. The gray/blue areas represent relatively lower flourescence intensity and the yellow/red areas represent relatively higher flourescence intensity. For example, an exitation wavelength of 600nm has a corresponding flourescence emission peak in the 660-770nm range [\[4\]] |

Despite this seeming simplicity, the flourescence response of a plant is dependent on many more factors than just the exitation wavelength. 

### Dark Adaptation

Plants which are exposed to darkness for a period of time (typically around ten minutes) go through a process known as dark adaptation. During this time, photocenters in the plant begin to close up, removing the plant's ability to dissapate energy through photosynthesis. Because of this, a plant in a dark adapted state that is exposed to light will exhibit a greater flourescence response than a plant in a light adapted state [\[5\]]. 

However, this effect does not last for long. A dark adapted plant exposed to light will typically see flourescence levels rise for one or two seconds [\[5\]].

### Photochemical Quenching

When a plant is exposed to light for a long period of time (multiple minutes), the observed flourescence response will slowly decrease. One of the reasons for this is photochemical quenching: the process that occurs when a plant exposed to light will begin to open its photocenters, allowing more energy to be dissapated via photosynthesis instead of flourescence and heat generation [\[5\]]. 

### Non-Photochemical Quenching

The other main reason for a decreased flourescence over time is non-photochemical quenching. This is a phenomenon that causes the photocenters in  [\[5\]].

## Why It Matters

Chlorophyll flourescence alone is typically a useless value due to the variety of factors that influence it and how it is measured. It is generally given a fake unit, left unitless, or reported in volts (a unit which is extremely device dependent). Becuase of this, if you were given one flourescence measurement and no other information, you could obtain no useful information. However, when you combine multiple measurements (usually in the form of a ratio) at specific times, exitation wavelengths, or emission wavelengths, you can turn flourescence into a more meaningful value. These flourescence ratios have a variety applications in measuring various plant characteristics (such as chlorophyll content, electron transport efficiency, PSII yield, stress, hydration, and nitrogen content) which will be discussed in more detail [later on](#Novel Uses for Flourometry). 

For our purposes, it can also be used as a general indicator of plant health before the plant shows physical symptoms of deterioration. If the relative flourescence of a light adapted plant begins to decrease over time, that is a strong indication that *something* is wrong. This generalization is what led to the first iteration of this project, the FUSSy (shown in [Figure 4](#f4)). This device acted as a flourometer which used an excitation wavelength of 447nm and detected flourescence emission at 680nm and 740nm. While testing the device, it was found that the flourescence response could be used to predict relative growth rates, net assimilation rates, plant area, and leaf area ratio [\[6\]]. However, all of these correlations are species specific and require manual calibration before flourescence readings can be converted to more meaningful values. Thus, as a drop in solution, it can only function as a general indicator.

<a name="f4"></a>

| ![image](img/fussy.png) |
|:--:|
| Figure 4:  [\[6\]] |







There are two types of chlorophyll flourescence (A and B). 

https://www.yorku.ca/planters/photosynthesis/2014_08_15_lab_manual_static_html/index.html
https://rpi.app.box.com/file/967560882971
https://rpi.app.box.com/file/968051612464 (light absorbtion spectra)
https://rpi.app.box.com/file/968125645072 (response, traditional parameters and calcs)

## Flourometry

Measuring the amount of flourescence coming from a plant can be achieved through a variety of means, but at a fundamental level, the light intensity at the flouresced wavelength must be detected.

Overexposure of light

https://en.wikipedia.org/wiki/Fluorometer
https://en.wikipedia.org/wiki/Fluorescence_spectroscopy
https://rpi.app.box.com/file/968122479052 (FUSSy)
https://rpi.app.box.com/file/967560544943 (what we have)
https://rpi.app.box.com/file/967557140818 (elsa)
https://rpi.app.box.com/file/968083969642 (nice diagram of chla)
https://rpi.app.box.com/file/968103820522 (1 Hz system with nice diagram)
https://rpi.app.box.com/file/968149773153 (great transient diagram)
https://rpi.app.box.com/file/968113187879 (comparison of all systems)
https://rpi.app.box.com/file/967558840009
https://rpi.app.box.com/file/967559429954
https://rpi.app.box.com/file/997895969888 (system similar to ours)
https://rpi.app.box.com/file/997892019962 (amazing overview)
https://rpi.app.box.com/file/997896142848
https://rpi.app.box.com/file/997896475824 (good overview of various sensors)



## Novel Uses for Flourometry

https://rpi.app.box.com/file/997892490293
https://rpi.app.box.com/file/997893371336
https://rpi.app.box.com/file/997891561687
https://rpi.app.box.com/file/997892404494
https://rpi.app.box.com/file/968150736498 (biofeedback system)



Charts like the one in Figure 3 are extremely useful when determining optimal areas to dose


https://doi.org/10.2525/ecb.47.101


[//]: # (References)

[//]: # ()
[\[1\]]: https://en.wikipedia.org/wiki/Fluorescence

[//]: # ()
[\[2\]]: https://www.yorku.ca/planters/photosynthesis/2014_08_15_lab_manual_static_html/index.html

[//]: # ()
[\[3\]]: https://en.wikipedia.org/wiki/Chlorophyll_b

[//]: # (Chlorophyll Fluorescence Imaging of the Chlorophyll Fluorescence Induction Phenomenon for Plant Health Monitoring)
[\[4\]]: http://dx.doi.org/10.2525/ecb.47.101

[//]: # ()
[\[5\]]: https://en.wikipedia.org/wiki/Chlorophyll_fluorescence

[//]: # (FUSSy - Remote Detection of Growth Dynamics in Red Lettuce Using a Novel Chlorophyll a Fluorometer)
[\[6\]]: https://doi.org/10.3390/agronomy8100227

[//]: # (References)
[\[7\]]: ./Research-and-Results

[//]: # (References)
[\[8\]]: ./Next-Steps

[//]: # (References)
[\[9\]]: ./Next-Steps

[//]: # (References)
[\[10\]]: ./Next-Steps

[//]: # (References)
[\[11\]]: ./Next-Steps

[//]: # (References)

[//]: # (Pulse-Amplitude-Modulation Fluorometry and Saturation Pulse Method: An Overview)
[\[30000\]]: http://dx.doi.org/10.1007/978-1-4020-3218-9_11