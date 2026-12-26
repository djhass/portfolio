---
title: Smart Audio Mixer
description: A smart audio mixer circuit for future Home Assistant control
pubDate: 2025-9-13
heroImage: ../../assets/smart_mixer/IMG_6072.JPG
updatedDate: 2026-12-23
---

The living room speaker setup is almost fully controllable through Home Asssistant except adjusting the volumes of the TVs. The goal here is to understand how an audio mixer works in order to build or modify one that can be controlled through Home Assistant. This circuit shows a successful powered single channel audio mixer for standard 3.5mm "headphone jack" inputs and output using 2x 10kOhm potentiometers for volume adjustment and 2x OP37G OpAmp ICs. I planned to replace the potentiometers with a PWM logarithmic potentiometer IC but the design evolved to using a volume controller IC using I2C and mixing each output into the op amp mixing circuit.

Materials:
- 2x OP37G op amps
- 2x 10kOhm potentiometers
- Oscilloscope and function generator: ADALM2000 + software

<img src="../../assets/smart_mixer/breadboard_audiomixer.JPG" width="400">

The next step for me was to design a printed circuit board (PCB) that contains a microcontroller for the logic. After designing the digital schematic, the ESP32 microcontroller was chosen for its ability to handle these tasks:

- Send I2C volume signals to the PT2258 Volume IC
- Take in UI inputs from three rotary encoders (volume knobs)
- Be programmable through the same USB port that delivers power
- Power two status LEDs, one of which might be a IR led for sending remote control commands
- Connect to home assistant for controlling remotely

I ordered a PCB from PCBWay designed using Fusion. It features the op amp mixer using a TLV9062IDR IC, volume control using the PT2258 IC, an ESP32-C3-WROOM, and USB protection components which ended up being crucial. When first plugging in the board I found that a TVS diode used for protecting against static shocks from handling was placed backwards and shorted Vcc directly to Gnd. Luckily I also placed a resettable fuse that automatically tripped, saving my board and my laptop's USB port. After soldering the diode in the correct direction, and temporarily shorting two pins on the rotary encoder pins for flashing it, it was recognized by my computer.

<img src="../../assets/smart_mixer/Screenshot 2026-11-07 121636.png" width="400">
<img src="../../assets/smart_mixer/Screenshot 2026-12-23 163655.png" width="400">
<img src="../../assets/smart_mixer/IMG_E6068.JPG" width="400">

I then wrote firmware for testing to the board to see if the outputs were mixing properly. I used the same USB oscilloscope from the original breadboard circuit and found that it does successfully mix the audio with proper logarithmic volume control. These two screenshots show two input signals and the resulting output signal at full volume

<img src="../../assets/smart_mixer/IMG_6102 (1).JPG" width="400">
<img src="../../assets/smart_mixer/IMG_6103 (1).JPG" width="400">

Here are my next steps:

- Order and solder the through-hole components
- Create an enclosure, most likely 3D print
- Implement an IR LED for sending TV remote commands
- Connect to Home Assistant