## Overview

The [Posifa PLF2105](https://posifatech.com/PLF2000/) is a low-cost liquid flow meter designed for rates of 50 to 700 ml/min.

### Specs
- Use with 1/4" ID tubing
- 5V Power supply
- I2C digital output

It has a 5ms response rate and should be ideal for use in espresso machine flow rate measurement. 

To minimize the difficulty / invasiveness of install a flow sensor, COM-GND is attempting to install it on the inflow tube of the machine. This should require minimal modification. 

## Pulsation Dampening

In initial testing, one issue is that the pulsation caused by common vibratory pumps like the Ulka cause peek flow rates that exceed the 700ml/min maximum rate of the sensor. This issue is especially prevalent when the pump is running under nominal load (< 2 bars pressure).

This is a known limitation with flow sensing and the common solution is to add a pulsation damper into the system. 

There are some existing dampers designed for Ulka pumps (e.g. [one made for Quick Mill machines](https://www.chriscoffee.com/products/pulsor-for-qm67). However, these are designed to be attached to the outflow of the pump and make the installation very complicated. 

There is another type of damper call a "discharge tube" that uses a simple tube and flow restrictor arrangement (such as this one [recommended](https://www.chriscoffee.com/products/pulsor-for-qm67)). The advantage being that this can be installed inline with the flow sensor. [This page](https://www.masterflex.com/tech-article/reducing-pulsation) also offers some guidance to the construction.

A length of soft silicone tube between the sensor and the pump will act as a simple damper. Combining it with a flow restrictor will help ensure that the max rate of the sensor is not exceeded. 

If that does not sufficiently reduce the pulsation, and simple damper reservoir made from a Bulb dropper will be tested as well. 

**Flow Restrictors**
- Note: Sensor max flow is .7L/min or about .15G/min
- Fixed: https://www.mcmaster.com/2258N35-2258N23/
- Variable: https://www.mcmaster.com/2897N11/

**Soft, food-grade silicone-tube for use as "discharge tubing"**
- https://www.mcmaster.com/3038K17-3038K172/

**Bulb Dropper for use as a damper vessel**
- https://www.mcmaster.com/catalog/128/1900

**Tee Connector to connect Bulb Dropper**
- https://www.mcmaster.com/53055K172/







