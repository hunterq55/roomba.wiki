# Preface
There are two main branches of design that our team thought about when designing this vehicle. A complete 6 degrees of freedom robotic arm, or a crane-gimbal design. This short article is to educate you on the reasons why we chose a 6 DOF arm, while describing the benefits for the gimbal design.

## 6 DOF Robotic Arm

We chose a 6 DOF robotic arm because of the maneuverability of the end effector, and because of the available resources of arm projects. The basic goal of this project is to use a robotic arm to produce high-precision and high-repeatability motion. This is not a new concept with many online free resources and academic papers already detailing how to control robotic arms. Using the [AR2 project by Chris Annin](https://github.com/Chris-Annin/AR2) allowed us to focus less on the design aspect of the project and more on the simulations and hardware experimentations. 

A demo of the simulated arm can be found [here.](https://vimeo.com/286994929)

A demo of the arm can be found [here.](https://www.youtube.com/watch?v=Tij_7Oy-lZU)

## Gimbal

An initial worry with the robotic arm was rotations about axes. If a body needs to be rotated completely about a specific axis, and it is not rotated about its centroid, then unwanted motion happens to the spacecraft. To combat this problem, we designed a gimbal cage system to allow for this rotation about the axes without the worry of needing to line up the robotic arm with the model spacecraft's centroid.

This design features a static crane mounted on the ground vehicle with a telescoping arm and a gimbal cage attached to the end of the arm. 

A quick mock design sketch can be found [here.](https://i.imgur.com/s6CeBYy.jpg)

The main limitation of this design is in the gimbal maneuverability. The main advantage to using this design would be the "infinite" spin ability of model spacecraft in the cage, yet designing a gimbal cage that has a full range of rotation about each axes is a difficult challenge that we could not find a suitable solution for.
