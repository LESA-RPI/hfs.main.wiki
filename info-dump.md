## Parts
- Microcontroller w/ Bluetooth capability (n)
- PI w/ Wi-fi and Bluetooth capability (1)
- Small display screen for real-time data (1)
- Photosensor (n)

## Design parameters
- Range: Is there a metal wall in the way?
- Bare minimum: 20 feet
- Ideal: 30-40 feet wide greenhouses, 50-60 feet long to 120-150 feet long, 
- Not much internet connection
- Can setup a PI as an access point
- There are scattered wall outlets, so max range is with length of a greenhouse

## Notes
- Don’t need to worry about changing the light wavelength, already should be at optimal levels.
- photosensor: 3 modes, 99%, 99.9%, 99.99% accuracy
  - Based on safety data sheet settling times, more accuracy means we need a longer flash

Optimal angle tests?
- Angles should be the same
- 45 45 was the best according to the old design

Flashlight style final design
- Spot measurements with a flashlight, mount or use
- Validate the angle hypothesis, one of the first things to do

Bluetooth communication? 

[Photon datasheet](https://docs.particle.io/reference/datasheets/wi-fi/photon-datasheet/#pin-and-button-definition)

Lock-in amplifier?
- needed for interference

Do some noise validation once you have a circuit

BLUETOOTH CONNECTIVITY
[Sending data over Python using Bluetooth](https://stackoverflow.com/questions/7485750/sending-messages-or-datas-with-bluetooth-via-python)

Need to look into mesh networks

Mesh Network -> Pi Access Point (with screen capabilities) -> Database (Node API Server w/ frontend webpage)

Have the user input the amount of samples taken, not the time (this should be calculated based on the recovery time of the sensor), we should show the user what time corresponds to the samples.

Testing: Does angle matter
- Redesign if not, otherwise start designing circular
- Cutting down to 3 * 3 LEDs, need testing

Get bluetooth connectivity up between 2 PIs
Do an inventory of power and components to see what we can cut down/upgrade
Look at the photo sensor datasheet

UI ideas
Something on github pages?

# Links
[How to test photodiodes](https://www.utmel.com/blog/categories/diodes/how-does-a-photodiode-work#:~:text=and%20solar%20farms.-,VII%20Detection%20Method,-1.%20Resistance%20Measurement)\
[Bluetooth range FAQ](https://blog.nordicsemi.com/getconnected/things-you-should-know-about-bluetooth-range)\
[Estimating bluetooth range](https://www.bluetooth.com/learn-about-bluetooth/key-attributes/range/)\
