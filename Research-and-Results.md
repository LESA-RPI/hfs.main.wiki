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

The other main reason for a decreased flourescence over time is non-photochemical quenching. This is a phenomenon that causes the photocenters in [\[5\]].

## Why It Matters

Chlorophyll flourescence alone is typically a useless value due to the variety of factors that influence it and how it is measured. It is generally given a fake unit, left unitless, or reported in volts (a unit which is extremely device dependent). Becuase of this, if you were given one flourescence measurement and no other information, you could obtain no useful information. However, when you combine multiple measurements (usually in the form of a ratio) at specific times, exitation wavelengths, or emission wavelengths, you can turn flourescence into a more meaningful value. These flourescence ratios have a variety applications in measuring various plant characteristics (such as chlorophyll content, electron transport efficiency, PSII yield, stress, hydration, and nitrogen content) which will be discussed in more detail [later on](#Novel-Uses-for-Flourometry). 

For our purposes, it can also be used as a general indicator of plant health before the plant shows physical symptoms of deterioration. If the relative flourescence of a light adapted plant begins to decrease over time, that is a strong indication that *something* is wrong. This generalization is what led to the first iteration of this project, the FUSSy (shown in [Figure 4](#f4)). This device acted as a flourometer which used an excitation wavelength of 447nm and detected flourescence emission at 680nm and 740nm. While testing the device, it was found that the flourescence response could be used to predict relative growth rates, net assimilation rates, plant area, and leaf area ratio [\[6\]]. However, all of these correlations are species specific and require manual calibration before flourescence readings can be converted to more meaningful values. Thus, as a drop in solution, it can only function as a general indicator of plant health in certain circumstances.

<a name="f4"></a>

| ![image](img/fussy.png) |
|:--:|
| Figure 4: FUSSy device setup while measuring red lettuce plants from seedlings to fully grown [\[6\]] |

## Flourometry

Measuring the amount of flourescence coming from a plant can be achieved through a variety of means, but at a fundamental level, the number of photons per unit area the plant flouresces must be detected. Now, in the wild, the intuitive unit of photons/m2 is almost never found. As mentioned earlier, these reported units are instead calibrated to a different scale (such as the PAM-2500 we have) or not calibrated at all (as was the case with the FUSSy) [\[7\]]. At a basic level, flourescence measurements are just a voltage reading from a sensor (camera, photodiode, etc) that completely depends on that sensor's sensitivity along with a variety of other factors [\[8\]] [\[9\]]. 

## Novel Uses for Flourometry

There are a good deal of interesting uses and implimentations of flourometry, but sometimes it can be useful to know the basics first. Most devices that any self respecting plant scientist these days uses will likely report values similar to the PAM-2500 we have. While I won't go into detail on how it works, I will reccomend [this](https://link.springer.com/chapter/10.1007/978-94-017-2087-8_13) paper explaining how Pulse Amplitude Modulation (PAM) works. If you are having a hard time finding it (or any other paper I have linked), it can be found [here](https://rpi.app.box.com/file/968083969642) in the past semester's [Box folder](https://rpi.app.box.com/folder/164483789521). A good deal of research exists in this area, and there are so many things an accurate PAM sensor can detect. If you want to delve into this more, [this](https://rpi.app.box.com/file/968125645072) paper gives a brief overview of a ton of different technical parameters for these traditional PAM devices. 

Some interesting implimentations of flourescence include:
* Integrating flourescence sensors into a biofeedback system [\[13\]]
* Measuring plant phenotyping [\[14\]]
* Aid in automtic lawnmowers [\[15\]]

From this point onward, I will be notating the measured flourescence in a different way. The reasoning behind this can be found in the [Design Tips](./Design-Tips) section, but the notation $ChlF_{λe_{600}, λm_{700}}$ indicates the value of a flourescence reading (in any units) at an excitation frequency of 600nm and flourescence measured at 700nm. The following relationships between flourescence and various plant phenomena have been verified by various studies:

* The ratio $log(\frac{ChlF_{λe_{n}, λm_{735}}}{ChlF_{λe_{n}, λm_{700}}})$ is a relaible indicator of chorophyll content [\[10\]]
* The ratio $\frac{ChlF_{λe_{637}, λm_{730-780}}}{ChlF_{λe_{637}, λm_{680-690}}}$ can be related to a chorophyll balance index for certain plants [\[12\]] [\[11\]]  
* The ratio $\frac{ChlF_{λe_{515}, λm_{730-780}}}{ChlF_{λe_{637}, λm_{730-780}}}$ can be related to a chorophyll balance index for certain plants  [\[11\]]  [\[12\]]
* The ratio $log(\frac{ChlF_{λe_{637}, λm_{730-780}}}{ChlF_{λe_{370}, λm_{730-780}}})$ can be related to a flavinol balance index for certain plants  [\[11\]]  [\[12\]]
* The ratio $\frac{ChlF_{λe_{370}, λm_{730-780}}}{ChlF_{λe_{637}, λm_{680-690}}}$ can be related to a nitrogen balance index for certain plants  [\[11\]]  [\[12\]]
* The ratio $\frac{ChlF_{λe_{515}, λm_{730-780}} * ChlF_{λe_{370}, λm_{730-780}}}{(ChlF_{λe_{637}, λm_{730-780}})^2}$ can be related to a nitrogen balance index for certain plants [\[11\]]  [\[12\]]

## Final Remarks
Lastly, I wanted to link some content that wasn't worth summarizing here, but instead think those working on the project should at least skim over.

[Sensing Crop Nitrogen Status with Fluorescence Indicators](https://doi.org/10.1007/s13593-011-0041-1)

As a review, this article does a wonderful job overviewing the entire flourescence process and it is the one I reccomend the most. There are some amazing diagrams in here as well!

[Chlorophyll Fluorescence in Plant Biology](http://dx.doi.org/10.5772/35111)

Want to know what factors will change flourescence or why it happens? This paper is for you. Absolutely amazing, 10/10.

[The 1-Hz Fluoromoter: A New Approach to Fast and Sensitive Lon-Term Studies of Active Chlorophyll and Environmental Influences](https://doi.org/10.1007/BF02368401)

This paper details what happens to flourescence over long periods of time (1+ seconds), which could be extremely useful to keep in mind while testing. 

[Instrumentation in Developing Chlorophyll Fluorescence Biosensing](https://doi.org/10.3390/s120911853)

This paper gives a similarly good overview of what happens to flourescence over time.

[Automated Monitoring of Greenhouse Crops](http://dx.doi.org/10.1051/agro:2001133)

This paper gives a really good overview of what we want to do!

[Chlorophyll a Fluorescence Induction: Can Just a One-Second Measurement be Used to Quantify Abiotic Stress Responses?](https://doi.org/10.1007/s11099-018-0770-3)

While this paper does get a little technical, it greatly describes what happens in the short interval we want to look at. Abslutely amazing, another 10/10.

### Honorable Mentions
These papers are for anyone really interested in this topic and are nice supplamental material I didn't want to just throw away.

[Using a Microscale Approach To Rapidly Separate and Characterize Three Photosynthetic Pigment Species from Fern](http://dx.doi.org/10.1021/ed500344c)

[The Fluorescence Transient as a Tool to Characterize and Screen Photosynthetic Samples](https://rpi.app.box.com/file/968125645072)

[Pulse-Amplitude-Modulation (PAM) Fluorometry and Saturation Pulse Method: An Overview](http://dx.doi.org/10.1007/978-1-4020-3218-9_11)

[Comparison of Different Types of Chlorophyll Fluorometers](https://www.researchgate.net/publication/220035751_Comparison_of_different_types_of_chlorophyll_fluorometers)

[Chlorophyll Fluorescence Analysis: A Guide to Good Practiceand Understanding Some New Applications](https://doi.org/10.1093/jxb/ert208)

[Chlorophyll Fluorescence:A Probe of PhotosynthesisIn Vivo](https://doi.org/10.1146/annurev.arplant.59.032607.092759)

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
[\[7\]]: ./Next-Steps

[//]: #  (PAM-2500 Portable Chlorophyll Fluorometer Handbook)
[\[8\]]: https://www.walz.com/files/downloads/manuals/pam-2500/PAM_2500_07-2.pdf

[//]: # ()
[\[9\]]: https://en.wikipedia.org/wiki/Fluorescence_spectroscopy

[//]: # (The Chlorophyll Fluorescence Ratio F735/F700 as an Accurate Measure of the Chlorophyll Content in Plants)
[\[10\]]: https://doi.org/10.1016/S0034-4257(99)00023-1

[//]: # (Fluorescence-Based Versus Reflectance Proximal Sensing of Nitrogen Content)
[\[11\]]: https://doi.org/10.1016/j.eja.2012.10.011

[//]: # (In field non-invasive sensing of the nitrogen status in hybrid bermudagrass (Cynodon dactylon × C. transvaalensis Burtt Davy) by a fluorescence-based method)
[\[12\]]: http://dx.doi.org/10.1016/j.eja.2014.11.007

[//]: # (A Chlorophyll Fluorescence-based Biofeedback System to Control Photosynthetic Lighting in Controlled Environment Agriculture)
[\[13\]]: http://dx.doi.org/10.21273/JASHS.141.2.169

[//]: # (Sensors for Measuring Plant Phenotyping: A Review)
[\[14\]]: http://dx.doi.org/10.25165/j.ijabe.20181102.2696

[//]: # (A Novel Chlorophyll Fluorescence-BasedApproach for Mowing Area Classification)
[\[15\]]: https://doi.org/10.1109/JSEN.2020.3032722