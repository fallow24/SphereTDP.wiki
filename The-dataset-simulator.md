# Overview

The purpose of this subsystem is to evaluate the performance of the post-processing methods implemented. 
It provides the interfaces to define a robot consisting of an arbitrary sensor and mover. 
The sensor determines the elevation and azimuth of all rays of measurement, and the mover defines which movement the robot executes in a given timestep. 
Both components are equipped with an error model that models errors of a real measuring system.
The robot is then placed in an artificial environment where the robot is simulated for a given amount of time. 
Visualizing the resulting dataset can afterward be done using [3DTK](http://slam6d.sourceforge.net/).

# The noise models

There are two noise models implemented: A range noise model and a pose noise model.
Both models are defined by a mean and standard deviation. 
The range noise value (n) represents a percentage of the true measured range (T) added or subtracted sample from a normal distribution. I.e. R = T*(1 + n).

The pose noise model has its effect on the movement executed by the mover.
Consider the roller, which in a noise-free scenario rolls around one axis and translates in only one axis as well.
In the presence of noise, the robot still assumes the noise-free movement; however, in each timestep, an additional (not-observed) rotation about the same axis and the other axis induces translation.
I.e. dAngleX = RotationRate*(1 + n); dAngleY = RotationRate*n; and the corresponding translations. 
This causes the true pose and the observed pose to drift apart the longer the simulation runs, which is also observed in real systems.

# Implemented Models

The current program provides the following models for sensors, movers, and worlds:

## Sensor
- Ideal Multi-Line Scanner
- Noisy Multi-Line Scanner
- Livox Mid-40/70 (change FOV of mid40)
- Livox Mid-100
## Movers
- Roller: Spherical Robot that intends to roll around only one axis but, based on noise, also rolls around a second
- Descender: A robot that descends in a line while also rotating around its own axis, creating a spiral. Both movements are subjected to noise.
- Stepwise Descender: Similar to the descender. Alternates a full rotation with a non-rotating descend. 

## Worlds
- Rectangle World: A world defined by height, width, and depth. 
- Cylinder World: A world defined by height and radius.



# Remarks

As always: If you ask for help, you shall be given (bin/dataset_sim --help)