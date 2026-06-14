# H1_Cantenna_Preamp

Copyright (c) 2026 Robert S. Stricklin Jr

This hardware design is licensed under the CERN Open Hardware License Version 2 - Permissive (CERN-OHL-P-2.0).

You may obtain a copy of the license in the `LICENSE` file included with this repository.

## Overview

This design has not be fabricated and tested. It is being posted as an optional development effort. The design is done in KiCAD 10. Note there are some Design Rule Errors but these are mostly due to parts being placed on top of other component keep out space. This was done to keep the layout as small as possible.

This design is a Radio Astronomy Preamplifier intended for operation at 1420 MHz, which is approximately the frequency of the neutral hydrogen spectral line produced by the hyperfine spin-flip transition of hydrogen atoms in space. This signal is commonly referred to as the **Hydrogen Line** or the **21-centimeter Hydrogen Line**.

The goal of this preamplifier is to provide a single stage of amplification which can be placed very close to the antenna feed point. A cantenna type dish feed may be used as an input to the preamplifier. 

For best performance, the preamplifier is powered from a low-noise 5-volt power supply (5.5 V maximum). 

The total current required by the preamplifier is approximately 60 mA, although this value may vary somewhat with temperature and component tolerances. At 5 volts and 60 mA, the power dissipation is approximately 300 mW at 25°C, so good thermal management should be considered when mounting the preamplifier in an enclosure on the antenna.


## Amateur Radio Astronomy

This design was created to support the educational and scientific goals of the Society of Amateur Radio Astronomers (SARA). Additional information about SARA can be found at:

https://www.radio-astronomy.org/

Many of the ideas incorporated into this design were discussed during SARA's regular monthly Zoom meetings and educational activities.

If you enjoy physics, astronomy, radio astronomy, electronics, and scientific experimentation, please consider joining SARA (https://www.radio-astronomy.org) and participating in their programs. SARA is an especially good opportunity for students and young people who are interested in science, engineering, and technology. Most participation is conducted online through video conference meetings.

## Acknowledgements

This design was inspired from discussions with Alex Pratt a contributing member of SARA.

If you use KiCad, please consider making a donation to the project to help support the continuing development and distribution of this outstanding open-source electronic design software.
