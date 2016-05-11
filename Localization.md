# Robot Localization

## Introduction:
Localization consist of several elements. Beacons with set location that broadcast their location, and the robot being able to detect the distance from the beacon. Furthermore the robot must be able to detect several beacons in order to triangulate its own location using the collected distances from nearby beacons.

## Kalman Filter:
The Kalman filter is a set of mathematical equations that provides an efficient computational (recursive) means to estimate the state of a process, in a way that minimizes the mean of the squared error. The filter supports estimations of past, present, and even future states, and it can do so even when the precise nature of the modeled system is unknown.

It uses a system's dynamics model , known control inputs to that system, and multiple sequential measurements (such as from sensors) to form an estimate of the system's varying quantities (its state) that is better than the estimate obtained by using any one measurement alone. As such, it is a common sensor fusion and data fusion algorithm.

## Particle Filter:
This type of filter is an essential tool for tracking and modeling a dynamic system like in this robot navigation project. For example, it could be used to compare and analyze our expected outcome of how the robot navigation changes in time from the given inputs and the expected state the robot at various time intervals. Particle Filtering is also closely related to Kalman filtering but very efficient in solving and bigger and challenging problems. This particle filter is an useful tool for variety of situations especially in tracking, image processing, smart environments and so forth. However we have changed our approach from the traditional monte carlo approach to using a Parzens window with a Gaussian kernel function.

### Parzens Window:
This Density Estimation is an data interpolation techniques where if an instance of the random sample x is given,Parzen-windowing estimates the PDF( Probability Density Function) from where the x originated or derived. The continuous probability function follows these properties
P(a < x < b) =abp(x) dx   which is non-negative for all real x.
To understand this Parzens window more further, we looked into a simple example. Let;s say we have a region R with is a d-dimensional hypercube h, the volume will be h ^d. Then to estimate the density at point x, we center R at x, count the samples in R and input the values in this formula: p(x)=(k/n)/v. If we have a window function, it will be: o(x-xi)/h
To count the total number of sample points, we use the p(x) equation and incoroporate  it with the estimate of dentiy p_0(x)