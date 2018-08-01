In order to correctly model an orbit, many factors have to be considered. Spacecraft movement is very smooth and silky. Spacecrafts move in 6 degrees of freedom (DoFs). `[translation in x, y, and z; and rotation about each axis]` Even though this project is designed as a rough prototype, we still needed an robotic arm precise enough to successfully demo the concept of the vehicle, while staying time and cost efficient. 


Because of the restraints of our lab, we were also forced to consider other caveats in the design of our robotic arm.


## REQUIREMENTS
  

   ### Accuracy

The movement required to accurately model an orbit must be precise enough so that the movement is both smooth and repeatable. We initially considered this ["Kick-ass Robotic Arm,"](https://lifehacker.com/build-a-kickass-robot-arm-the-perfect-arduino-project-1700643747) however this certain robotic kit utilizes servo motors. Servo motors do not produce the movement we desire. [As you can see in this demo,](https://www.youtube.com/watch?v=B2fl8-L6xcA) servo motor movement is **very** imprecise. While the initial prototype does not need to be perfect, some precise movement is needed in order to completely demo the concept of the vehicle. Continuing our search led us to consider a stepper motor design. If you would like to learn more about stepper motors adafruit has created [a great article that can be found here.](https://cdn-learn.adafruit.com/downloads/pdf/all-about-stepper-motors.pdf) While certain qualities of stepper motors,such as speed, are not a main concern in this application, a larger step count motor will allow for the precision we desire in the simulation.


  ### Cost

Due to the small size of the lab, we did not have much funding at the beginning of this project. The robotic arm must have been under $1000. One challenge that we encountered was price range. Within this range, commercial arms closer to $1000 were not precise enough for the repeatable movement. By preforming a market survey only taking into account accuracy, our team found only high precision robotic arms available at costs multiple times beyond our budget on the commercial market. 


  ### Degrees of Freedom

 In a three dimensional space, an object can move with 6 DoFs. The robotic arm and ground platform together need to make up at least all 6 DoFs. If there are redundant DoFs `(both the ground platform and robotic arm can rotate about the z-axis)` you can design the kinematics to use one, the other, or a combination of both considering what action the vehicle is preforming. When coupled with any ground platform, at least 2 degrees are achieved; these are translations in the xy-plane. Early on, we settled on the [3WD Omni-Directional Nexus Robot](https://www.robotshop.com/en/3wd-compact-omni-directional-arduino-compatible-mobile-robot.html) which allows simultaneous movements in the xy-plane and rotation about the z-axis. Because of our choice of ground platform, we were now given the choice of several arms that have less than 6 DoFs, yet many robotic arms on the market do not only have the remaining DoFs that make up the total 6; no matter which robotic arm we chose, there we going to be redundant DoF on the body, unless we built a robotic arm specifically designed to couple with the ground platform we chose.


  ### Platform

Many of the robotic arms on the market support various platforms; these platforms include Arduino, ROS, and Raspberry PI, and each platform comes with its own advantages and disadvantages. 

Let's take a quick look at the these three platforms and the pros and cons.

   #### Arduino

  - Advantages

    - Easiest to learn
    
    - Largely supported

  - Disadvantages

    - Less complex than other platforms

   #### ROS

  - Advantages

    - Largely supported

    - Will support more advanced hardware as we begin to expand the project.

    - Many programs that can simulate kinematics support direct plugin with ROS.

  - Disadvantages

    - Harder to learn
 
   #### Raspberry PI

  - Advantages

    - Can interface with current GPS system in the lab

    - More functionality than microprocessors

  - Disadvantages

    - Less documentation relating to our project


## BUILD OR BUY?

When considering the restraints that we were forced to hold on the robotic arm, it seems advantageous to design our own robotic arm and build it from scratch. Building a robotic comes with many of its own challenges that further adds to the complexity of the project. While creating linkages and solving the inverse kinematics would not be the largest challenge, one caveat of this phase is our limited time. The initial design phase of the robot is described as a rapid prototyping phase. The time allotted to solving these new challenges would have interfered with the prototyping and testing the coupled vehicle.


## FINAL CHOICE

After considering many different options, our lab decided to follow the guide to building the AR2 robotic arm created by Chris Annin. The project files can be found [here.](https://github.com/Chris-Annin/AR2)